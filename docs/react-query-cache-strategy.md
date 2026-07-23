# React Query cache strategy

This document describes the current query-key taxonomy and the intended invalidation rules for the GuildPass integrations frontend. The goal is to keep admin and member views fresh without broad refetch storms.

## Source of truth

Use the exports from `lib/query/` instead of inline array literals:

| Factory | Keys | Read surface |
| --- | --- | --- |
| `queryKeys.session.byAddress(address)` | `['session', address]` | Wallet-aware session and membership state. |
| `queryKeys.members.all` | `['members']` | Admin member list. |
| `queryKeys.policies.all` | `['policies']` | Policy editor and gated-resource policy lookup. |
| `queryKeys.policies.byResource(resourceId)` | `['policy', resourceId]` | Single-resource policy detail. |
| `queryKeys.resources.all` | `['resources']` | Dashboard resource list and resource lookup fallback. |
| `queryKeys.resources.detail(resourceId)` | `['resource', resourceId]` | Single resource detail. |
| `queryKeys.profile.byAddress(address)` | `['profile', address]` | Member profile and badges. |
| `queryKeys.walletVerification.byAddress(address)` | `['walletVerification', address]` | Wallet verification display. |
| `queryKeys.webhookEvents.all` | `['webhookEvents']` | Admin event log. |
| `queryKeys.analytics.summary` | `['analytics', 'summary']` | Admin analytics summary. |
| `accessKeys.decision(env, address, resourceId)` | `['access', env, 'decision', address, resourceId]` | Cached access decisions per wallet, chain/environment, and resource. |

## Mutation invalidation rules

| Mutation | Preferred cache action | Avoid |
| --- | --- | --- |
| Assign role to a member | Call `reconcileMemberRoleCache(queryClient, { address, role, action: 'assign' })`, then invalidate `queryKeys.session.byAddress(address)` and any affected `accessKeys.decisions(env, address)` prefix if the UI depends on role-gated access. | Blanket `queryClient.invalidateQueries()` across the whole app. |
| Remove role from a member | Same as assign, with `action: 'remove'`. | Patching future paginated member-list shapes with a flat-array reducer. |
| Update a policy | Invalidate `queryKeys.policies.all`, `queryKeys.policies.byResource(resourceId)`, and access decisions for the affected resource. If the policy changes resource metadata shown in lists, invalidate `queryKeys.resources.detail(resourceId)` too. | Invalidating unrelated profile, wallet verification, analytics, or webhook keys. |
| Update resource metadata | Invalidate `queryKeys.resources.all`, `queryKeys.resources.detail(resourceId)`, and access decisions for that resource if tier/role requirements changed. | Refetching member lists when only resource title/body changed. |
| Replay webhook event | Invalidate `queryKeys.webhookEvents.all`; only invalidate members/session if the replayed event changes membership state. | Treating every replay as a full app refresh. |
| SIWE refresh/logout | Refresh: update the auth/session storage and invalidate `queryKeys.session.byAddress(address)` only when roles or membership may change. Logout: remove sensitive session state and clear admin-only query surfaces. | Keeping admin mutations enabled against an expired token. |

## Access-decision cache notes

Access decisions are keyed by chain/environment, wallet address, and resource ID. This prevents a decision computed for one wallet or environment from being reused for another. When a policy, role, membership tier, or membership activity status changes, invalidate only decisions that could depend on that change.

For broad admin edits where the affected wallet set is unknown, prefer invalidating the `accessKeys.all` prefix over invalidating unrelated query families. That keeps the blast radius inside access decisions.

## Review checklist for new queries

1. Add a key factory under `lib/query/` before adding the `useQuery` call.
2. Use the factory in every component, hook, and test instead of duplicating literals.
3. Document which mutation invalidates the key.
4. Set `staleTime` and `gcTime` deliberately; use the access-decision constants for access checks.
5. Add a regression test when a mutation should avoid refetching unrelated keys.

## Review checklist for new mutations

1. Identify the smallest query family affected by the mutation.
2. Prefer an optimistic cache patch when the response shape is known and local.
3. Fall back to invalidation when the cache shape is missing, stale, or not structurally safe to patch.
4. Avoid prefix invalidation across unrelated domains.
5. Include a test or fake `QueryClient` assertion for the expected invalidation calls.