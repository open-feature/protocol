# 9. Persist static-context evaluations in local storage by default

Date: 2026-03-06

## Status

Accepted

Amendment (2026-06-19): tie the cache key to the OFREP resource the evaluation was fetched from by including the provider's bound `domain`, the OFREP base URL, and the auth credential, in addition to the `targetingKey`, and expose a cache-key generator function so applications can customize the key. See [open-feature/spec#393](https://github.com/open-feature/spec/pull/393).

Amendment (2026-09-29): do not persist evaluations for contexts with no `targetingKey`, since the cache key would then carry no identity and the entry could be served to a different subject. Applications that want persistence for anonymous contexts opt in with a cache-key generator.

## Context

OFREP static-context providers evaluate all flags in one request and then serve evaluations from a local cache.
Current implementations in `js-sdk-contrib`, `kotlin-sdk-contrib`, and `ofrep-swift-client-provider` keep that cache in memory only.

Static-context providers are primarily web and mobile providers, where applications are often restarted or temporarily offline.
In those cases, the last successful bulk evaluation is lost and applications fall back to errors or code defaults instead of continuing with a usable last-known state.
This is also out of step with most vendor-provided web and mobile SDKs for the same class of provider, which persist flag state to local storage or on-device disk by default.

Vendor SDKs from LaunchDarkly, Statsig, DevCycle, and Eppo all load persisted evaluations immediately on startup so initial synchronous flag evaluations never return defaults, refresh from the network in parallel, and emit change events when fresh values arrive.
See [vendor mobile SDK caching research](https://gist.github.com/jonathannorris/4f2f63142b70719e3c6bfe8b226a0585) for a detailed comparison.

Persisting the last successful static-context evaluation and loading it on startup would extend the existing cache model across restarts and temporary connectivity loss without requiring protocol changes, while eliminating the flash-of-defaults problem that occurs when applications wait for a network response before evaluations return meaningful values.

## Decision

Static-context providers should persist their last successful bulk evaluation in local persistent storage by default, and make persisted values readable on startup, signalled with `PROVIDER_STALE`, while the network request is in flight.
Providers should expose a `cacheMode` option with two values: `network-first` (default), described below, and `disabled`, which turns persistence off.

The persisted entry should include:

- the bulk evaluation payload
- the associated `ETag`, if one was returned
- a `cacheKeyHash`, the hash of the key material returned by the provider's cache-key generator (see below). By default the generator derives it from the OFREP resource the evaluation was fetched from and the `targetingKey`: the OFREP base URL, the auth credential, the provider's bound `domain` (if any), and the `targetingKey`
- the time the entry was written, which can be used for diagnostics and optional implementation-specific staleness policies

The cache key is tied to the OFREP resource the evaluation was fetched from and the identity it was requested for, so it includes:

- the **OFREP base URL**, so a provider pointed at a different server does not serve another server's cached evaluations.
- the **auth credential**, so evaluations fetched under different credentials (projects, environments, or keys against the same URL) do not collide.
- the provider's bound **`domain`**, OpenFeature's intended unit of isolation between provider instances (the binding name passed to `setProvider`), supplied to `initialize` per [open-feature/spec#393](https://github.com/open-feature/spec/pull/393). A persisting OFREP provider should declare itself `domain-scoped` (also spec#393) so the API binds it to at most one `domain`, making the `domain` it keys on unambiguous. It is empty when a provider has no bound `domain`.
- the **`targetingKey`**, keying the entry to the user identity (see "Cache matching and fallback" below).

Providers should expose an optional cache-key generator function so applications and wrapping providers can customize the key.
The provider always hashes the value the generator returns; the generator only returns the key material to hash, never the final `cacheKeyHash`.
It receives the request inputs available before any response, so the key is always assemblable on a cold start: the OFREP base URL, the auth credential, the bound `domain`, the `targetingKey`, and the full static evaluation context.
The default generator maximizes isolation by using the OFREP base URL, auth credential, bound `domain`, and `targetingKey`.
Applications can narrow the key (e.g. drop the auth credential for rotating-token setups) or broaden it (e.g. add stable context fields): the default scopes as tightly as possible out of the box, and applications relax it where they do not need it.
The cache key also decides whether cached flags survive a context change: if the previous and new context have different keys, the provider clears its cached flags right away, so after a failed context change (`error`) only flags cached for the same key stay readable, and never on a `401` or `403`. See the [static-context provider guideline](../../guideline/static-context-provider.md#change-context).

```ts
// returns the key material to hash; the provider hashes the result into cacheKeyHash
type CacheKeyGenerator = (input: {
  url: string;                 // OFREP base URL
  auth?: string;               // auth credential, if any
  domain?: string;             // provider's bound domain, if any
  targetingKey?: string;       // from the static evaluation context
  context: EvaluationContext;  // full static context, for opt-in broadening
}) => string;
```

The default generator combines the OFREP base URL, auth credential, bound `domain`, and `targetingKey` into unambiguous key material.
How those fields are combined and hashed is an implementation detail, but the combination must be injective so distinct inputs cannot collide.

Example persisted value:

```json
{
  "version": 1,
  "cacheKeyHash": "<hash of url, auth, domain, targetingKey>",
  "etag": "\"abc123\"",
  "writtenAt": "2026-03-07T18:20:00Z",
  "data": {
    "flags": [
      {
        "key": "discount-banner",
        "value": true,
        "reason": "TARGETING_MATCH",
        "variant": "enabled"
      }
    ]
  }
}
```

The provider should continue to use its in-memory cache for normal flag evaluation.
Persistent local storage acts as the source used to bootstrap that in-memory cache on startup and update it on each successful refresh.

### Initialization

1. Attempt to load a matching persisted entry (matching `cacheKeyHash` and within its TTL).
2. If one exists, populate the in-memory cache from it and emit `PROVIDER_STALE`. Evaluations use `CACHED` as the reason.
3. Await the `/ofrep/v1/evaluate/flags` request, sending the persisted `ETag` (if any) with `If-None-Match`:
   - `200`: update the in-memory cache and the persisted entry; `initialize()` returns (`PROVIDER_READY`).
   - `304`: the persisted values are current; `initialize()` returns (`PROVIDER_READY`).
   - `401`, `403`: `initialize()` fails with `PROVIDER_FATAL`.
   - Any other error: `initialize()` fails (`PROVIDER_ERROR`). Persisted values stay readable, and the provider keeps retrying and emits `PROVIDER_READY` on success.

With `cacheMode: "disabled"`, steps 1 and 2 are skipped.

```mermaid
sequenceDiagram
    participant App as Application
    participant Provider as OFREP Provider
    participant Storage as Local Storage
    participant Server as OFREP Service

    App->>Provider: initialize(context)
    Provider->>Storage: load persisted evaluation
    opt Matching entry
        Storage-->>Provider: persisted entry
        Provider-->>App: PROVIDER_STALE (reason: CACHED)
    end
    Provider->>Server: POST /ofrep/v1/evaluate/flags (If-None-Match)
    alt 200 or 304
        Server-->>Provider: flags + ETag, or 304
        Provider->>Storage: persist entry (on 200)
        Provider-->>App: PROVIDER_READY
    else 401 or 403
        Provider-->>App: PROVIDER_ERROR (fatal)
    else Other error
        Provider-->>App: PROVIDER_ERROR (persisted values stay readable)
        Note over Provider: Retry, PROVIDER_READY on success
    end
```

**Normal polling cycle — ETag revalidation:**

```mermaid
sequenceDiagram
    participant App as Application
    participant Provider as OFREP Provider
    participant Storage as Local Storage
    participant Server as OFREP Service

    Provider->>Server: POST /ofrep/v1/evaluate/flags with If-None-Match
    alt Flags changed
        Server-->>Provider: 200 OK (new flags + ETag)
        Provider->>Provider: Update in-memory cache
        Provider->>Storage: Replace persisted entry
        Provider-->>App: PROVIDER_CONFIGURATION_CHANGED
    else Flags unchanged
        Server-->>Provider: 304 Not Modified
    end
```

### Readiness events

`PROVIDER_READY` always means values confirmed by the network, and application authors choose where to wait: on `PROVIDER_STALE` for cached values, or on `PROVIDER_READY` for confirmed ones.
Emitting `PROVIDER_READY` on persisted values would let code that trusts it act on values that may not match the current context (e.g. values evaluated before the user upgraded their plan).

> [!TIP]
> The choice belongs to the application, not the provider configuration, and can differ per workload or even per flag.
> An app that is often offline can render on `PROVIDER_STALE` instead of hanging on the network, while a flow that must not act on outdated values (e.g. a kill switch or a permission check) waits for `PROVIDER_READY`.

SDKs that subscribe to provider events before calling `initialize()` (such as the JS web SDK) move out of `NOT_READY` on that `PROVIDER_STALE`, so evaluations are not short-circuited to defaults.
Initialization still ends in `PROVIDER_READY` or `PROVIDER_ERROR`, as spec v0.9.0 requires; `PROVIDER_STALE` is only an intermediate state.

### Cache matching and fallback

Providers should only reuse a persisted evaluation when it matches the current static-context inputs.
This includes a matching `cacheKeyHash`, which by default is derived from the OFREP resource (base URL, auth credential, and bound `domain`) and the `targetingKey`, or from whatever key material the configured cache-key generator produces.

The cache key is intentionally derived from the OFREP resource and `targetingKey` rather than the full evaluation context.
Static-context evaluations on the server can depend on context properties beyond `targetingKey`, so cached values may not reflect the current full context.
However, hashing the full context is impractical for startup because many implementations set volatile context properties on initialization (e.g. `lastSessionTime`, `lastSeen`, `sessionId`) that would change the hash on every app restart, defeating the purpose of persistence.
The accepted tradeoff is that the cache is keyed by the OFREP resource and identity inputs (base URL, auth credential, bound `domain`, and `targetingKey`) rather than the full context: a change in any of them invalidates the cache, but changes to other context properties do not. Short-lived or rotating credentials can be dropped from the key via the cache-key generator to avoid frequent invalidation.
Those properties only affect evaluation when the server is reachable, at which point the provider refreshes anyway.

Response handling, including authorization errors, follows the [static-context provider guideline](../../guideline/static-context-provider.md).
Errors alone do not invalidate the persisted entry; the cache TTL governs when it stops being served.

### Missing targeting key

The `targetingKey` is optional, so a provider may be asked to evaluate a context without one. Providers must still evaluate normally and must not raise `TARGETING_KEY_MISSING`, but they should not persist the result.

Without a `targetingKey` the cache key carries no identity, so it reduces to the OFREP resource inputs (base URL, auth credential, and bound `domain`) and is identical for every context against that resource. Nothing invalidates the entry when the subject or the rest of the context changes. An application that signs a user out and continues anonymously, or that changes anonymous properties such as `country` or `plan`, would be served the previous evaluation even though the server would return different values.

Providers should therefore treat a context with no `targetingKey` as non-persistable, neither reading nor writing an entry, so startup for that context behaves as with `cacheMode: "disabled"`. A provider holding an entry from an earlier context that had a `targetingKey` should clear it when the `targetingKey` is removed.

Applications that want persistence for anonymous contexts should supply a cache-key generator. Configuring one asserts that the returned key material identifies the subject, for example a stable device or anonymous ID, and the provider persists using that key.

Entries are cleared based on the derived cache key, not the `targetingKey` alone. A generator that includes other context properties can change the key while the `targetingKey` is unchanged, leaving a stale entry behind.

### Refresh and revalidation

When connectivity returns or during normal polling, the provider should resume its normal refresh behavior.
If an `ETag` was stored with the persisted entry, the provider should use it with `If-None-Match` when revalidating the bulk evaluation.

### Configuration

Persistence is on by default (`cacheMode: "network-first"`). `cacheMode: "disabled"` turns it off when platform requirements or policy constraints forbid persisting evaluation data.

When applications configure more than one static-context provider against the same underlying storage (same browser origin, shared app container, etc.), the default cache key already separates instances that differ by OFREP base URL, auth credential, or bound `domain`. Instances that share all of those can supply a custom cache-key generator to namespace their persisted entries so they do not load or overwrite each other's bulk evaluations.

Providers may additionally allow replacing the storage backend when platform requirements or policy constraints require a specific storage mechanism.

## Consequences

### Positive

- Persisted values on startup eliminate the flash-of-defaults problem, where applications briefly show default values before evaluated values arrive, for applications that render on `PROVIDER_STALE`
- Static-context providers become resilient to offline application startup when a last-known evaluation exists
- Web and mobile applications preserve feature state across restarts instead of losing it with the in-memory cache
- Applications choose per workload whether to render on persisted values (`PROVIDER_STALE`) or wait for confirmed ones (`PROVIDER_READY`), without a provider-wide mode
- The decision aligns with the established pattern used by vendor SDKs (LaunchDarkly, Statsig, DevCycle, Eppo) and with the existing OFREP model where static-context providers evaluate remotely once and then read locally
- Reusing the stored `ETag` allows efficient revalidation when connectivity returns
- Provider implementations get a consistent default expectation for offline behavior across ecosystems

### Negative

- Providers become more complex because they must manage persistence, cache-key matching, and recovery flows
- Persisted evaluations may become stale, so applications can continue using outdated flag values while offline
- Applications that render on `PROVIDER_STALE` may briefly see outdated values, and should handle `PROVIDER_READY` and `PROVIDER_CONFIGURATION_CHANGED` events to pick up fresh ones
- Code that waits for `PROVIDER_READY` waits for a network round trip even when a persisted entry exists
- Persisting evaluation data on-device means flag values are stored in plaintext in platform-local storage, which may be accessible to other code running in the same origin (web) or on compromised devices (mobile)
- Mobile platforms do not share a single storage API, so providers may need platform-specific defaults behind a common abstraction
- Existing OFREP static-context providers (`js-sdk-contrib`, `kotlin-sdk-contrib`, `ofrep-swift-client-provider`) all block `initialize()` on a network request today. Adopting persisted startup requires lifecycle and event model changes in each implementation, particularly the Kotlin provider which currently emits `PROVIDER_READY` on poll updates instead of `PROVIDER_CONFIGURATION_CHANGED`

## Alternatives Considered

### Make persistence opt-in instead of the default

This reduces default behavior changes, but it produces inconsistent offline behavior across provider implementations and requires every application to rediscover and enable the same capability.
For static-context providers, especially web and mobile providers, persistence is expected behavior rather than an exceptional optimization.

### Fall back to cache only on network failure

In this approach, the provider always attempts the network request first and only falls back to cached evaluations when the request fails.
This is simpler to implement but introduces the flash-of-defaults problem on every normal startup: applications must wait for the network response before flag evaluations return meaningful values.
Every major vendor SDK (LaunchDarkly, Statsig, DevCycle, Eppo) makes persisted values readable on startup instead because it produces better UX for end users.

Applications that prefer this behavior wait for `PROVIDER_READY` instead of rendering on `PROVIDER_STALE`.

### Emit `PROVIDER_READY` on persisted values

Returning from `initialize()` on a cache hit makes values available at once, but `PROVIDER_READY` then no longer means the values match the current context, and code that trusts it acts on values that may belong to another context.
Offering this as a provider-wide option alongside the network-confirmed behavior was also rejected: it sets the choice once for every workload in the application, while leveraging distinct events lets each workload choose for itself.

## Implementation Notes

- "Local storage" means a local persistent key-value store appropriate for the runtime, such as browser `localStorage` on the web or an equivalent mobile storage mechanism
- Providers should version their persisted format so future schema changes can be handled safely
- Persisting providers should declare themselves `domain-scoped` (per [open-feature/spec#393](https://github.com/open-feature/spec/pull/393)) so the API binds each instance to at most one `domain`. This keeps the `domain` component of the cache key unambiguous and avoids a single shared instance writing entries for more than one `domain`
- Providers should avoid persisting raw `targetingKey` values when `cacheKeyHash` is sufficient for matching
- Providers should expose a `cacheMode` option with values `network-first` (default) and `disabled`; with `disabled`, startup emits no `PROVIDER_STALE` and `initialize()` awaits the network request
- Providers should expose an optional cache-key generator function so applications and wrapping providers can customize the key material (narrowing or broadening the default); the provider always hashes whatever the generator returns
- Providers should not read or write a persisted entry for a context with no `targetingKey` unless a cache-key generator is configured; startup for such contexts behaves as with `cacheMode: "disabled"`
- Provider READMEs should document that contexts with no `targetingKey` aren't persisted unless a cache-key generator is configured, so app authors building offline-capable apps aren't surprised
- Providers should clear or replace persisted entries when the derived cache key changes, such as on logout or user switch (a `targetingKey` change, including to or from absent) or when the provider is re-bound to a different `domain`. Compare the key material the generator produces, not the `targetingKey` alone
- On startup with a matching persisted entry, providers should emit `PROVIDER_STALE` before awaiting the network request, so evaluations return persisted values while it is in flight
- When fresh values replace persisted ones at startup, `PROVIDER_READY` signals it; later refreshes emit `PROVIDER_CONFIGURATION_CHANGED`
- If `onContextChanged()` is called while a background refresh is still in-flight, the provider should cancel or discard the in-flight request. The context-change evaluation supersedes it and should be the authoritative write to the persisted entry
- On a cold start with no persisted entry, `initialize()` awaits the network request as normal
- Applications can lower the provider's request timeout (e.g. `timeoutMs`) so `initialize()` fails quickly when the network is unavailable; persisted values stay readable
- SDK documentation should note that initial evaluations may return cached values (with `CACHED` reason) that are subsequently updated when fresh values arrive
- Providers should enforce a configurable TTL on persisted entries to ensure stale caches are eventually purged, particularly in cases where the provider can no longer refresh from the server (e.g. persistent auth errors). Since auth and config errors do not clear the persisted cache, the TTL is the mechanism that prevents indefinitely stale data. A persisted entry past its TTL must not be served to the application: the provider should treat it as a cache miss and fall through to the cache-miss path. DevCycle uses a 30-day default (`configCacheTTL`) as a reference.
- If a storage write fails (e.g. quota exceeded, permission denied), the provider should log the error and continue operating with the fresh values in memory. The previously persisted entry, if any, remains on disk for the next cold start.

## Open Questions

1. Should providers support caching evaluations for multiple targeting keys (like LaunchDarkly's `maxCachedContexts`), or only retain the most recent? Multi-context caching enables instant user switching on shared devices but increases storage usage.
   - **Answer:** Only the most recent. Providers keep one entry and drop it when the cache key changes.
2. Should the storage key include a namespace to prevent collisions when multiple OFREP providers share the same local storage origin?
   - **Answer:** Yes. Providers should support an optional `cacheKeyPrefix` configuration option. When provided, the cache key becomes `hash(cacheKeyPrefix + ":" + targetingKey)` instead of `hash(targetingKey)`. The prefix value is left to the application author (e.g., the OFREP base URL, a project or auth token, or any other distinguishing string). The default (no prefix) keeps the single-provider case simple. See the `cacheKeyPrefix` section in the Decision above.
   - **Amendment:** Collision avoidance no longer depends on an application-supplied prefix. The cache key now ties to the OFREP resource and identity by default (a hash of the OFREP base URL, auth credential, bound `domain`, and `targetingKey`), so providers pointing at different servers, using different credentials, or bound to different domains on the same storage partition do not collide without any application configuration. The bound `domain` relies on [open-feature/spec#393](https://github.com/open-feature/spec/pull/393) supplying it to the provider's `initialize` function. Applications that need to customize namespacing use the cache-key generator (see Open Question #4), which replaces the earlier `cacheKeyPrefix` option. See Open Question #3 for the resource-binding rationale.
3. Should the cache key also be tied to the OFREP resource the evaluation was fetched from, rather than relying on the application to supply a distinguishing `cacheKeyPrefix`?
   - **OFREP URL** Folding the OFREP base URL into the cache key (e.g. `hash(url + ":" + domain + ":" + targetingKey)`) ties cached results directly to the resource that produced them, so a provider reconfigured to point at a different server does not serve another server's cached evaluations, and same-origin instances pointing at different servers separate automatically without an explicitly configured prefix. The base URL is stable across restarts, so it does not reintroduce the volatile-input problem. This mirrors vendor SDKs that key their persisted cache by SDK key or environment (Statsig, Eppo, ConfigCat). The cost is that changing the configured URL silently invalidates the cache, which is usually the desired behavior.
   - **Auth header:** Including the auth credential would tie the cache even more tightly to the protected resource, but credentials are not always stable. OFREP supports rotating/short-lived tokens via `headersFactory`, and a rotating bearer token would change the hash on every rotation. This is the same reason the original ADR dropped `authToken` from the cache key (see the [protocol#64](https://github.com/open-feature/protocol/pull/64) discussion).
   - **Answer:** Include all three (OFREP base URL, auth credential, and bound `domain`) in the default cache key, following the principle of maximum isolation out of the box: the default scopes as tightly as possible, and applications relax it where they do not need it. The auth credential is included by default; setups with rotating or short-lived credentials can drop it via the cache-key generator (Open Question #4) rather than weakening the default for everyone.
4. Should the optional `cacheKeyPrefix` configuration option be removed entirely?
   - **Answer:** Yes, removed. `cacheKeyPrefix` is replaced by a more general cache-key generator function. The generator receives the request inputs (OFREP base URL, auth credential, bound `domain`, `targetingKey`, and the full static context) and returns the key material the provider hashes into `cacheKeyHash`. This subsumes prefixing (prepend a namespace string) and additionally lets applications narrow the key (e.g. drop the auth credential for rotating tokens) or broaden it (e.g. add stable context fields). The provider always controls hashing; the generator only returns the value to hash.
