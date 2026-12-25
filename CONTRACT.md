> **Status and compatibility:** This is the existing legacy host contract, not the approved target suite contract. The one-call suite interface described below is not implemented. Its legacy package names and host wiring have not been reconciled with the current IAM conceptual design or member contracts. See [RECONCILIATION.md](RECONCILIATION.md) and [RESOURCES.md](RESOURCES.md). Do not treat this document as proof of target readiness or operational compatibility.

# IAM Suite Host Contract

What a host needs to compose the IAM suite (Identity, Authentication, Authorisation, Profile and these adapters), and nothing else ([ADR-0012](https://github.com/nuxt4-layers/platform-architecture/blob/60ee7d51f4f7c186b6e710b4409d8f2a7719aad0/docs/decisions/ADR-0012-trivial-composition.md#6-a-one-page-host-contract) §6). The members' own contracts and this repository's documents stay the source: where this page disagrees with them or the code, this page is the bug. ADR-0012's single call returning `resolveCaller`, `decide` and `tasks` is not built yet, so today the host wires the adapters below itself.

## Install

```json
"@nuxt4-layers/identity": "github:nuxt4-layers/identity#v1.0.0",
"@nuxt4-layers/authentication": "github:nuxt4-layers/authentication#v1.0.0",
"@nuxt4-layers/authorisation": "github:nuxt4-layers/authorisation#v1.0.0",
"@nuxt4-layers/profile": "github:nuxt4-layers/profile#v1.1.0",
"@nuxt4-layers/iam-integration": "github:nuxt4-layers/iam-integration#v1.1.0"
```

`extends` all five in `nuxt.config.ts`; install with `--frozen-lockfile`. One Nitro plugin (members' functions are auto-imported; adapters come from `@nuxt4-layers/iam-integration/adapters`):

```ts
const subject = identitySubjectResolverFromAuthentication({ getAuthenticatedPrincipal })
const catalogue = [...IDENTITY_PERMISSIONS, ...PROFILE_PERMISSIONS]
provideAuthorisationPermissions(catalogue)
provideAuthorisationPolicy({ roles: rolesWithIdentityPermissions({ permissions: catalogue, roles: DEFAULT_AUTHORISATION_POLICY.roles }) })
provideIdentityDatabase({ dialect: 'postgres', pool: identityRuntimePool })
provideIdentityAccessDecision(identityAccessDecisionFromAuthorisation({ authorise }))
provideIdentityApprovalPolicy(identityApprovalPolicyFromAuthorisation({ riskOf, qualifies: authorisationQualifies, countQualifying: countAuthorisationQualifying }))
provideIdentityEventPublisher(identityEvents) // its publish runs the handlers under "Host passes"
provideIdentitySubjectResolver(subject)
provideIdentityPolicy({ platformGroupId: process.env.IDENTITY_PLATFORM_GROUP_ID ?? null })
provideAuthenticationDatabase({ dialect: 'postgres', pool })
provideAuthenticationMailer(mailer)
provideAuthenticationIdentity(authenticationIdentityFromIdentity({ provisioning: getIdentityProvisioning() }))
provideAuthenticationServiceGovernance(authenticationServiceGovernanceFromIdentity({ services: getIdentityServiceIdentities() }))
provideAuthenticationLegalHolds(legalHoldsFromMembers({ part: 'authentication', groupOrTenantHeld: identityLegalHoldCovers, personHeldParts: profileLegalHoldParts }))
provideAuthorisationDatabase({ dialect: 'postgres', pool })
provideAuthorisationDirectory(authorisationDirectoryFromIdentity({ directory: getIdentityDirectory() }))
provideAuthorisationGovernance(authorisationGovernanceFromIdentity({ governance: getIdentityAccessGovernance() }))
provideAuthorisationSubjectResolver({ resolve: getAuthenticatedPrincipal })
provideAuthorisationLegalHolds(legalHoldsFromMembers({ part: 'authorisation', groupOrTenantHeld: identityLegalHoldCovers, personHeldParts: profileLegalHoldParts }))
provideProfileDatabase({ dialect: 'postgres', pool: profileRuntimePool, migrationPool, runtimeRole: 'profile_runtime' })
provideProfileKeyWrapper(kmsKeyWrapper)
provideProfileDisclosureContext(getIdentityDisclosureContext())
provideProfileSubjectResolver(subject)
provideProfileAccessDecision(profileAccessDecisionFromAuthorisation({ authorise }))
provideProfileRequestCoordinator(profileRequestCoordinatorFromMembers({ exportIdentity: exportIdentityData, exportAuthentication: exportAuthenticationData, exportAuthorisation: exportAuthorisationData }))
provideProfileNotifier(notifier)
await migrateAuthenticationDatabase(); await migrateAuthorisationDatabase(); migrateProfileDatabase()
```

Run `migrateIdentityDatabase({ pool: migrationPool, runtimeRole })` at deployment, before the others.

## Settings

| Setting | Default | Does |
|---|---|---|
| `NUXT_IDENTITY_BASE_URL`, `NUXT_AUTHENTICATION_BASE_URL`, `NUXT_AUTHORISATION_BASE_URL`, `NUXT_PROFILE_BASE_URL` | None | The public `https` origin. State-changing requests from any other `Origin` are refused; unset refuses all |
| `NUXT_AUTHENTICATION_SECRET` | None | At least 32 random bytes from the secret manager; the first request fails without it |
| `NUXT_AUTHENTICATION_PROVIDERS_<ID>_CLIENT_ID`, `_CLIENT_SECRET` (`_TENANT_ID` for Microsoft, `_DISCOVERY_URL` and `_NAME` for `oidc`) | Off | Enables `google`, `microsoft`, `github`, `facebook` or `oidc`. Redirect URI: `<base URL>/api/authentication/federation/callback/<id>` |
| `NUXT_AUTHENTICATION_TRUST_PROXY` | `false` | `true` only behind a proxy that overwrites `X-Forwarded-For` |
| `IDENTITY_PLATFORM_GROUP_ID` (host's own, into `provideIdentityPolicy`) | None | The platform group whose owners are the operators. Without it, root groups, suspensions and break-glass reviews are refused |
| `NUXT_PUBLIC_IDENTITY_LOCALE`, `NUXT_PUBLIC_PROFILE_LOCALE`, `NUXT_PUBLIC_AUTHORISATION_LOCALE`; `authentication.locale` | `en-GB` | Locale of each member's screens and mail |
| `identity.routes.signIn`, `profile.routes.signIn` (`NUXT_PUBLIC_*_ROUTES_SIGN_IN`) | `/sign-in` | Where Identity's and Profile's pages send a signed-out person |
| `profile.routes.closeAccount` (`NUXT_PUBLIC_PROFILE_ROUTES_CLOSE_ACCOUNT`) | None | The page where a person closes their account: how they have their data deleted |
| `authentication.routes.*` | §Screens | Redirect and email-link targets; kept in step with moved pages |
| `provideAuthenticationPolicy`, `provideAuthorisationPolicy`, `provideIdentityPolicy`, `provideProfileRetention` | Secure defaults | Overrides within floors; loosening any default needs a documented risk treatment |

## Host passes

| Need | Shared shape (ADR-0012 §2) | Today |
|---|---|---|
| Database | A `pg` pool per member, each its own schema and role | Identity: a runtime role that owns nothing, no `BYPASSRLS`, and a separate migration pool. Profile: runtime and migration pools |
| Mail | `send({ to, template, data })` | Authentication's `send(AuthenticationMessage)` (`kind`, `to`, `locale`, `actionUrl`, `expiresAt`); Profile's `send({ channel, to, code, ... })`; invitations' `deliver` (`invitationSenderFromIdentity`); break-glass links and service-credential notices to operators and owners |
| Keys | Not a shared shape | Profile's key wrapper over a KMS, HSM or vault (`createLocalProfileKeyWrapper({ keys, current })` otherwise). No default key |
| Events | Each outbox, drained by `relay()` | `relayIdentityOutbox` → `createIdentityEventHandler({ revokeSessions, discardAccount, deleteAccount, assignRole, unassignRole, defaultRoles, erasePrincipal, applyProfileEvent, heldParts, recordRequestPart, breakGlass, disposeGroup, disposeTenant })`; `relayProfileOutbox` → `createProfileEventHandler` and `createDisposalConfirmationHandler`; `relayAuthorisationOutbox` → `createDisposalConfirmationHandler`; Authentication's event sink → `createAuthenticationEventHandler` and `createServiceCredentialNoticeHandler`. Forward all to audit |
| Scheduled work | `tasks: { name, every, run }[]` | `runIdentityMaintenance` and `runAuthorisationMaintenance` every few minutes; `runAuthenticationMaintenance`, `runProfileMaintenance` and `reconcileCredentialRecoveries` hourly; relays every minute. All idempotent |
| Clock | `now()`, system clock by default | The same `{ now(): Date }` to all four `provide*Clock`, or none. Never a movable clock outside tests |
| Caller, Access | `resolveCaller`, `decide` | Not offered yet. Other capabilities take `getAuthenticatedPrincipal(event)` and Authorisation's `authorise` |

## Client and server functions

| Member | Client (decides nothing) | Server functions screens and other capabilities call |
|---|---|---|
| Authentication | `useAuthentication()`: `principal`, `signIn`, `signUp`, `signInWithPasskey`, `reauthenticate`, `signOut`, MFA, passkeys, sessions; each `{ ok, data }` or `{ ok: false, code }` | `getAuthenticatedPrincipal(event)` → principal or null; `requireAuthenticatedPrincipal(event, requirement?)` (defaults to `aal2`) |
| Identity | `useIdentity()`: one function per `/api/identity/*` endpoint | `getIdentityQueries()`, `getIdentityGovernance()`, `getIdentityApprovals()`, `getIdentityJoining()`, `getIdentityLifecycle()`, each taking the `subject` and a `correlationId` |
| Authorisation | `useAuthorisation()`, with `share(input, justification)` for a domain capability's `grant.create` | `authorise({ subject, permission, resource })` → `{ allowed }` or a reason with a step-up requirement; `requireAuthorisation(input)`; `listAuthorisationVisibleGroups` |
| Profile | `useProfile()`, `useProfileNames()`, `forgetProfileNames()` | `lookupProfileDisplayNames({ viewerId, subjectIds, groupId?, purpose })`, up to 200, in order |
| Adapters | | `invitationSenderFromIdentity({ joining, deliver, acceptanceUrl }).send(...)` behind the host's invitation endpoint; `tenantExportFromMembers(...).exportTenant(...)` behind its export endpoint |

Errors are `{ code, messageKey, reason? }`: `unauthenticated` 401, `forbidden` 403, `insufficient-assurance` 403, `validation-failed` 400, `conflict` 409, `rate-limited` 429, `unavailable` 503. Authentication adds `invalid-credentials`, `reauthentication-required`, `account-restricted`, `origin-rejected`, `credential-limit-reached` and others in `AUTHENTICATION_ERROR_CODES`.

## Permissions

Add `IDENTITY_PERMISSIONS` and `PROFILE_PERMISSIONS` to Authorisation's catalogue, and name them in `owner` and `administrator` with `rolesWithIdentityPermissions`: wildcards never cover `high` or `critical`. Risk sets step-up: `high` needs `aal2`; `critical` needs `aal2`, phishing resistant, within 15 minutes.

| Risk | Permissions |
|---|---|
| low | `identity.groups:view`, `identity.memberships:view`, `identity.tenants:view`, `authorisation.roles:view` |
| medium | `identity.groups:create`, `identity.groups:rename`, `identity.invitations:manage`, `identity.join-requests:decide`, `identity.memberships:remove`, `:suspend`, `:schedule`; `authorisation.role-assignments:manage` (an assignment takes its role's risk) |
| high | `identity.root-groups:create`, `identity.groups:archive`, `identity.group-settings:manage`, `identity.service-identities:create`, `:manage`, `identity.identities:suspend`, `identity.break-glass-reviews:close`; `authorisation.grants:manage`, `authorisation.group-access:manage`; `profile.suspended-people:view` (names a group's suspended members to its administrators) |
| critical | `identity.groups:reparent`, `identity.group-approvals:manage`, `identity.group-owners:manage`, `identity.orphaned-groups:recover`, `identity.tenants:manage`; `authorisation.roles:manage` |

## Screens

Each member ships a presentation part, styled only with Theme Manager's vocabulary. Import `@nuxt4-layers/theme-manager/presentation.css`, then each member's `tailwind.css`. Move pages with `<member>: { pages: { paths } }`, keep only components with `pages: { enabled: false }`, or turn all off with `presentation: false`.

| Member | Pages (default paths) |
|---|---|
| Authentication | `/sign-in`, `/sign-up`, `/forgot-password`, `/reset-password`, `/mfa`, `/account/security`, `/break-glass/enrol` |
| Identity | `/account/groups`, `/groups/:groupId`, `/invitations/accept`, `/changes/:changeId` |
| Authorisation | `/groups/:groupId/access`, `/groups/:groupId/sharing`, `/tenants/:tenantId/roles`, `/access-changes/:changeId` |
| Profile | `/profile`, `/profile/people/:subjectId`, `/profile/departures`, `/profile/requests` |

Wording: each member's en-GB catalogue (`<member>.*` keys; errors `<member>.error.<code>`, rule reasons `identity.reason.*`, `profile.reason.*`), overridden per locale in `app.config.ts` under `<member>.messages`. Names: back `IdentityPersonName` and `AuthorisationPersonName` with components of those names that render `ProfilePersonName`, and `ProfileGroupName` with Identity's `formerGroupNames`. Without them, people show as opaque placeholders.

## Headless surface

A screen the host draws itself must still:

- take the signed-in person only from the server's subject resolver, never from a request body, and decide nothing: every action is decided again on the server;
- send administration, account and profile pages with `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `Referrer-Policy: no-referrer` and `Cache-Control: no-store`;
- carry an invitation or break-glass token in the URL fragment (`#token`), never the query; honour `redirect` only through `safeRedirectPath`;
- use `autocomplete` `email` or `username`, `current-password`, `new-password` and `one-time-code` on credential fields, and show `invalid-credentials` without saying whether an account exists;
- show an unknown, hidden or refused person, group or record alike, and name people only through Profile's lookup;
- send a change's `changeDigest` with its decision, and a profile edit with its `expectedVersion`, reloading on `conflict`;
- meet WCAG 2.2 AA in light and dark mode.

## You will hit this

- Every identifier of a person, group, tenant or membership is an opaque UUIDv7 issued by Identity; Authentication's `principalId`, Authorisation's principal and Profile's key are the identity identifier. Events and logs carry identifiers only.
- Apply Identity's migrations first. Tenants, first root groups and break-glass accounts are created only by operator functions with the migration pool, never over HTTP.
- A missing required port throws `<Member>CompositionError` at first use; nothing falls back. A failing port, database or clock answers `unavailable`.
- `forbidden` also means "does not exist"; `reason` comes only with `conflict` and `validation-failed`.
- Group names are safe names: confusable or unsafe ones are `validation-failed`, a confusable sibling `conflict`.
- Owners follow Identity: never assign or remove `owner` through Authorisation. Nobody grants themselves access or approves their own change (`self-grant`, `own-request`).
- `high` and `critical` changes need approvers, else an owner of the parent or root group, else a published delay. A change soon after a credential recovery is held.
- Pausing, closing an account, changing a contact detail and downloading data need a sign-in within 15 minutes.
- Service identities never request or approve access changes, and never get a `critical` permission.
- Creating an invitation is the host's endpoint: the address never reaches Identity.
- MFA is required by default; `requireAuthenticatedPrincipal` refuses `aal1` sessions unless asked for `aal1`.

## Proposed target contract extension — Booking reconciliation

| Status | Value |
|---|---|
| Target compatibility | Next compatible target, subject to owner acceptance; current documented interfaces unchanged |
| Implementation and verification | Extension not established as implemented, released or accepted |

The approved [IAM Integration design](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/compositions/iam-integration/compositions-record.md) requires a single composition returning shared ADR-0012 ports. The following names are proposed target types, not legacy exports. Existing host adapter paths above remain historical compatibility information; they do not satisfy the target shared boundary.

```ts
type Id = string
type Instant = string
type Scope = { installationId: Id; tenantId: Id; ownerGroupId: Id }
type Ref = { source: string; type: string; id: Id; scope: Scope; revision?: string }
type Assurance = { level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt?: Instant }
type Caller = {
  installationId: Id; tenantId: Id; subjectId: Id | null
  kind: 'anonymous' | 'person' | 'guest' | 'service'
  actingGroupId?: Id; delegation?: Ref; service?: Ref; purpose: string
  assurance: Assurance; correlationId?: string
  guestAuthority?: { reference: Ref; operations: readonly string[]; resource: Ref; validUntil: Instant }
}
type Resource = { tenantId: Id; ownerGroupId: Id; type: string; id: Id; purpose: string }
type AccessDecision = { allowed: boolean; reason?: string; decisionRef?: Ref; validUntil?: Instant }
interface SharedIAM<E> {
  resolveCaller(event: E): Promise<Caller | null>
  decide(caller: Caller, action: string, resource: Resource): Promise<AccessDecision>
}
```

The suite composition returns these ports, member tasks, readiness and shutdown. The host selects member public contracts, scoped pools and mail, and supplies trusted server request/workload context. It does not compose per consumer or supply a local role engine. Caller purpose and scope are resolved and checked against trusted context, not asserted by the client. Null means positively unauthenticated/no eligible context; a verified scoped anonymous visitor may have a caller with null subject and no guest authority. Provider failure rejects resolution (safe unavailable) rather than turning a protected request into anonymous. Guest requires a current purpose-, resource-, operation- and time-bound grant resolved through Authentication/Identity/Authorisation; no synthetic account or inference from a reservation. Person/service/guest require an opaque subject; service also requires its validated workload ref. Recheck revocation, standing, exact action/scope/delegation, source expiry and strongest member assurance on every protected decision. Deny on mismatch or outage; no cached allow for guest, mutation or privileged access. Explicit positive decision is valid only for the exact invocation and no later than its earliest source expiry. Critical operations require AAL2, phishing resistance, authentication within 15 minutes, plus applicable procedure. Decisions never confer domain eligibility, and cannot serialise sensitive source evidence. A Booking adapter maps the shared port without calling Authentication or Authorisation separately. Authentication's current version 2 target follows accepted ADR-0023: the named source supplies sequenced eligibility at challenge issue and records and retries withdrawal in the same source change; Authentication never calls the issuing source. Each source checks its own current eligibility on every guest operation; an Attendance claim cannot authorise Booking. A Booking guest may act only if Booking is the appropriately authorised issuing source and can establish current exact resource, purpose, operations, installation and group scope independently; otherwise guest mode refuses. The guest subject is the opaque guest-session identity, never a fabricated Identity principal. The shared IAM resolver validates the Authentication grant, not a reverse source callback; a positive IAM decision never substitutes Booking's source eligibility check. Require current Authorisation decision with matching source and permission (canonical resource:action); guest mode refuses safely where the source or accepted member compatibility is missing. Preserve Booking's stronger five-minute assurance requirement for its designated sensitive operations; the suite's generic 15-minute critical ceiling never weakens source policy. No new HTTP API. Independent conformance covers anonymous versus failure, cross-tenant denial, revoked guest, service restriction, step-up and missing member. Real providers and deployment acceptance are required before use.


# Target interface baseline (draft)

The following target requirements are transcribed from the approved IAM Integration conceptual design at the architecture revision recorded in RESOURCES.md. They describe the intended rebuild, not existing exports. This transcription is a preparation baseline: concrete type definitions, provider agreement and independent conformance criteria remain to be completed before this is a complete consumer contract. The legacy interface above remains migration evidence.

## 3. Public interfaces

<a id="idealised-public-inbound-contract"></a>
<a id="idealised-public-outbound-contract"></a>
<a id="idealised-public-inbound-interfaces"></a>
<a id="approved-conceptual-decisions-and-remaining-verification"></a>

Names below identify intended typed contracts, not current exports. Use common public information, command/result, error and resource definitions. All request-bound operations are asynchronous, except local declaration/validation where no I/O is needed. For HTTP start only allow eligible authenticated source-bound intents; installation activation, operator recovery and trust-bound provisioning use server-only composition paths. A server-only compose result provides no directly serialisable provider handles. A command result includes scoped operation/reference, accepted/committed/unknown certainty, current revision where known, and safe source result or error. A response timeout after possible acceptance is unknown, not failure without effect. Transport does not establish authority.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| composeSuite | Not Applicable — trusted startup | Host deployment authority | Compatible member ports, scoped resources, selected contributions, policies, Clock and conditional execution/persistence bindings for selected durable mode → readiness, resolveCaller, decide, tasks, lifecycle and optional presentation handles |
| resolveCaller | Not Applicable — trusted server | Trusted request boundary | Server request/verified service context → ADR-0012 caller shape, qualified provenance or unavailable; never a browser assertion |
| decide | Not Applicable — trusted server | Exact resource/action | Verified caller, action, resource → ADR-0012 allowed/reason; detailed decision metadata including step-up and expiry |
| getSuiteReadiness | GET /api/iam/status | iam-integration.status:view | Active scope → safe member/operation readiness |
| getOverview | GET /api/iam/overview | Authenticated self or iam-integration.overview:view | Scope → authorised navigation contributions, personal/source summary, coverage |
| startCoordinatedOperation | POST /api/iam/operations | iam-integration.operations:start or specifically eligible self; all underlying owner permissions | Named intent, expected revisions, purpose, request ID → durable acceptance or definitive refusal/unknown |
| prepareInvitationAudience | POST /api/iam/invitation-audiences | identity.invitations:manage on the group | groupId, requestId and exactly one of inviteeIdentityId or destination → audienceRef, expiresAt |
| listOperations | GET /api/iam/operations | iam-integration.operations:view or self | Scope, permitted kind/state/time filters, cursor, limit → scoped operation summaries and freshness |
| getOperationStatus | GET /api/iam/operations/:id | iam-integration.operations:view or self | Exact operation and scope → qualified operation view |
| getRevocationProgress | GET /api/iam/operations/:id/revocation | iam-integration.operations:view or self | Exact affected operation → per-owner restriction and confirmation status |
| requestReconciliation | POST /api/iam/operations/:id/reconcile | iam-integration.operations:reconcile | Expected revision, request ID, safe reason, applicable evidence → accepted/reconciled/held/unknown |
| cancelPendingOperation | POST /api/iam/operations/:id/cancel | iam-integration.operations:cancel or eligible self | Expected revision, request ID → cancellation or qualified outstanding obligations |
| getExportManifest | GET /api/iam/operations/:id/export | iam-integration.export:view or eligible self and each owner disclosure | Exact case, purpose → scoped manifest; owner controls expiring delivery |
| getMemberIntegrationHealth | GET /api/iam/system-health | iam-integration.health:view | Installation or explicitly authorised scope → safe diagnostics, dependency/contract checks, backlog |
| getReportingSource | Not Applicable — protected server contribution | iam-integration.reports:view | Scope, period, kind/state/owner filters, bounded page → authorised counts and qualified measure provenance |
| tasks / runTask | Not Applicable — registered trusted service | Scoped workload identity | Member-owned descriptor/registered reconciliation or observation task, occurrence ID and deadline → bounded stage or member result |
| shutdown | Not Applicable — trusted lifecycle | Host deployment authority | Deadline → drained or qualified outstanding execution |

**Invitation audience.** `prepareInvitationAudience` lets a presentation issue an invitation without keeping the destination.

```ts
type InvitationAudienceInput = { groupId: string, requestId: string /* 1–128 */ }
  & ({ inviteeIdentityId: string } | { destination: string /* one email address, at most 254 characters */ })
type InvitationAudience = { audienceRef: Ref /* Identity's Ref */, expiresAt: string /* UTC instant */ }
```

The caller is signed in, same-origin and holds current invitation authority on the group. The reference is opaque, bound to the group and inviter, and serves one invitation. Unused, it expires within 30 minutes. Once used, the destination is kept only until delivery hand-off, revocation or invitation expiry, then erased. The suite implements Identity's `invitationDelivery` for these references through Notifications. The same `requestId` and content returns the same reference; other content is `IAM_INTEGRATION_CONFLICT`. No response reveals whether a destination has an account. Refusals use the error definitions below.

No suite HTTP endpoints for sign-in, credential proof, raw access decisions, activation secrets, arbitrary member dispatch or directory mutations. Those routes are owned by their member; operator activation is a restricted host/server operation. Public self-service registration is Authentication-owned and invokes trusted provisioning; it is not anonymous access to the suite operations API. For direct and HTTP calls apply identical guarded owner procedures, no bypass through API Gateway or direct invocation. Server resolves trusted caller and actual scope; reject client-supplied authority. HTTP JSON uses canonical model representations, POST requires idempotency identity and expected revision for existing operations; GET never mutates or leaks existence. 200 confirmed query/result, 202 accepted incomplete with scoped status reference, 400 invalid, 401 absent authentication, 403 denied or insufficient assurance (indistinguishable absent/unauthorised target), 409 conflict, 429 capacity, 503 unavailable; RFC 9457 normalised problems include explicit outcome certainty. Use opaque cursor bound to actor, scope, filters, order and expiry; stable order observation/creation instant then ID, descending by default, optional ascending. Filter before pagination and totals; no cross-tenant bulk mutation. Native member export/import stays with owner; suite has no standalone data import or external SCIM/OIDC endpoint. Member federation and SCIM, if enabled, remain their owners' contracts.

### Error definitions

Use Error Normalisation and governing common error shape. Define a trusted source catalogue with source iam-integration, versioned revision, input codes equal to the uppercase constants below, stable public codes formed from iam-integration. plus the lower-case hyphenated suffix, and message keys exactly as below with the iam-integration. namespace. Categories respectively: INVALID_INPUT invalid; INVALID_COMPOSITION unavailable; UNAUTHENTICATED unauthenticated; DENIED forbidden; ASSURANCE_REQUIRED forbidden; PROCEDURE_REQUIRED forbidden; CONFLICT conflict; EXPIRED conflict; RESTRICTED forbidden; LIMIT throttled; UNAVAILABLE unavailable; OUTCOME_UNKNOWN unavailable; UNSUPPORTED invalid. Retry is conditional for conflict, expired, limit, unavailable and unknown (unknown requires reconciliation, not resubmission), no for other unchanged inputs. Source asserts actual outcome using the canonical outcome vocabulary; never derive it from category or HTTP status. Source member errors retain their source identity, safe category, disclosed message reference and certainty; never translate denial or unknown into allowed. The suite owns these stable codes; message reference iam-integration.error.<code>, no private details or free text. Unknown/malformed exceptions become IAM_INTEGRATION_UNAVAILABLE or IAM_INTEGRATION_OUTCOME_UNKNOWN according to whether effect was possible.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| IAM_INTEGRATION_INVALID_INPUT | Invalid shape, scope format or unsupported kind | No effect; correct input | error.INVALID_INPUT; safe field code |
| IAM_INTEGRATION_INVALID_COMPOSITION | Missing/incompatible required binding | Not ready; correct deployment | error.INVALID_COMPOSITION; operator only details |
| IAM_INTEGRATION_UNAUTHENTICATED | Verified absence of required authentication | No effect; sign in | error.UNAUTHENTICATED |
| IAM_INTEGRATION_DENIED | Scope, standing or permission refused, or concealed target | No effect; do not retry unchanged | error.DENIED; no existence |
| IAM_INTEGRATION_ASSURANCE_REQUIRED | Recency/assurance inadequate | No effect; step-up and repeat decision | error.ASSURANCE_REQUIRED; required level only |
| IAM_INTEGRATION_PROCEDURE_REQUIRED | Required qualifying procedure/evidence missing | Held; obtain independent completion | error.PROCEDURE_REQUIRED |
| IAM_INTEGRATION_CONFLICT | Revision, request fingerprint or competing intent | No new effect; refresh/reconcile | error.CONFLICT |
| IAM_INTEGRATION_EXPIRED | Stale authority, reservation, cursor or intent | Refused; obtain fresh eligible input | error.EXPIRED |
| IAM_INTEGRATION_RESTRICTED | Standing, revocation, legal or recovery restriction | Held/refused; source-authorised remedy | error.RESTRICTED |
| IAM_INTEGRATION_LIMIT | Bounded work or quota reached | No new admission; bounded retry | error.LIMIT; safe retry interval |
| IAM_INTEGRATION_UNAVAILABLE | Source/time/execution/evidence unavailable before effect | No new effect; retry when safe | error.UNAVAILABLE |
| IAM_INTEGRATION_OUTCOME_UNKNOWN | Response lost after possible effect or inconsistent evidence | Unknown; reconcile exact request, never blind retry | error.OUTCOME_UNKNOWN |
| IAM_INTEGRATION_UNSUPPORTED | Unsupported mode or operation | No effect; use owner contract | error.UNSUPPORTED |

### Events, accountability, reporting and diagnostics

Member owners publish committed lifecycle facts through their transactional outboxes; the suite aggregates tasks and routes only declared source events to idempotent member handlers. Consume verified principal/standing, membership/group/tenant, session/recovery/revocation, access-change, Profile rights/disposal, legal hold and procedure outcomes. Carry opaque identifiers, scope, source version/sequence, event ID, correlation/causation and effective instant; authenticate source and schema, deduplicate per source and consumer, detect gaps and reconcile current state before applying derived action. Do not replay superseded grants; transport acknowledgement is not source completion. Failed delivery remains pending with bounded retry and source-owned outbox. Suite technical stage events, if selected for distribution, are emitted from confirmed durable checkpoints using stable event ID and durable handoff; never impersonate member business events. Names: iam-integration.operation.accepted, .stage.changed, .reconciliation.required, .operation.completed, .operation.cancelled, .operation.unknown. Technical outcome and source facts are separate. No raw exports or credentials in payloads.

For attributable suite actions produce Audit evidence codes iam-integration.operation.requested, .operation.accepted, .operation.refused, .stage.applied, .stage.uncertain, .reconciliation.requested, .cancellation.requested, .operation.completed, .restricted.read, .export.manifest.accessed, .activation.coordinated, .emergency.coordinated. Include verified initiating actor/executing service, scope and exact opaque target, action, result/authority and source receipt references, correlation, policy/procedure reference and qualified instant. Record each mandatory admission/evidence before the protected effect where required; independently qualify receipt/custody; owner commits its own terminal facts and durable handoff. Evidence failure holds affected work, never weakens containment. No dependence on an Audit consumer route that calls the protected IAM operation back.

Logging events: iam-integration.composition.invalid (error), .provider.unavailable (warning), .authority.refused (info), .reservation.conflict (warning), .operation.uncertain (error), .reconciliation.overdue (warning), .capacity.rejected (warning), .recovery.completed (info), .shutdown.incomplete (warning), .delivery.failed (warning). Include only source/stage, safe scope reference where authorised, correlation, duration, retry classification, code and severity; exclude tokens, credentials, names, request/response bodies, stack or confidential identifiers from client responses and telemetry. Optional sink failure does not replace mandatory evidence or block unrelated calls; expose bounded diagnostic loss/health. Observability receives latency, timeout, refusal category, queue depth, overdue age, readiness, reservation conflicts and recovery metrics without high-cardinality personal identifiers.

Reporting uses authorised live source projections: count coordinated intents by kind, stage, scope and period; time from source restriction to confirmation, overdue/reconciled/unknown work, provider availability and rights-case coverage. Report source, observation window, missing owners and completeness, distinguish effective time from observed time; unknown is not zero. Suppress small cohorts where disclosure risks require, no tenant inventory for unauthorised viewers. Reporting owns report rendering and export; native status queries remain usable without it. No shared Search indexing of restricted IAM operational or personal data; public help discovery only via approved native contribution.

## 4. Roles, permissions and data protection

<a id="security-assurance-privacy-and-compliance"></a>
All access enforces IAM's separate installation/tenant/resource context and current member decisions. No platform administrator obtains personal-group or tenant business authority by role alone. Preserve self-sovereignty, no impersonation, founding/last-owner invariants, scoped delegation, independently valid grants and no self-grant or self-approval. Tenant and organisation hierarchies never confer access or legal authority by themselves. Cross-tenant operation requires explicit authority for every affected tenant/resource, qualified purpose, separately authorised disclosure and strong current assurance. Return indistinguishable denied/absent results; never list inaccessible tenant or group names. Security domains are separate contexts, not inherited privilege levels.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| iam-integration.overview:view | Administrative overview | Exact tenant/group or installation navigation scope | Scoped administrator; source field checks |
| iam-integration.status:view | Scoped readiness | Selected authorised suite scope | Scoped admin; safe status only |
| iam-integration.operations:start | Named coordinated intent | Exact target and owner scope | All underlying permissions, strongest assurance and applicable independent procedure |
| iam-integration.operations:view | List/status/revocation | Exact process and permitted scope | Current access to each disclosed stage |
| iam-integration.operations:reconcile | Reconcile existing intent | Exact process and owner stage | At least high; source authority and critical controls when applicable |
| iam-integration.operations:cancel | Cancel pending intent | Exact process and source authority | Current eligibility; same or stronger control where safety requires |
| iam-integration.export:view | Read manifest/delivery reference | Exact subject/case and owner scope | Fresh authentication, lawful purpose, each owner authorises delivery |
| iam-integration.health:view | System-health diagnostics | Explicit installation operational scope | Privileged Domain 2, phishing-resistant assurance; Domain 1 diagnostics separate |
| iam-integration.reports:view | Scoped reporting projection | Authorised report scope | Recheck export/disclosure separately |

Self-service is an exact actor-to-own-case relation evaluated by the source authorities, not a wildcard grant. Register permissions through Authorisation's public catalogue; organisations assign roles within governing constraints. Use strongest member requirement: high at least AAL2; critical AAL2, phishing-resistant and authentication within 15 minutes; privileged installation administration phishing-resistant. Account pause/closure, contact change and rights download preserve applicable fresh authentication requirements. Security-critical procedural conditions follow ADR-0018: obtain qualified independent approval where binding, do not invent a blanket approval requirement. Service identities cannot approve human changes or obtain critical grants. Emergency scope is narrow, time-bound, audited and reviewed under ADR-0007; no general impersonation.

Use trusted transport, scoped workload identities, validated origins, CSRF/session controls and no-store/no-framing for private HTTP views. Reject untrusted redirects, client tenant claims, replayed or altered evidence, cross-scope cursors and arbitrary callback/handler selection. Invite/recovery secrets stay with owner secure channels; no token in logs or URLs exposed to referrers. Apply scoped encryption/key management and separate runtime/migration credentials; no secret in execution history, analytics, browser configuration or diagnostic output. Preserve Profile purpose-based disclosure, legal holds, qualified consent and verified anonymisation; unlinking alone is not anonymisation. Protect aggregate counts and rights-case visibility. No copying or scraping member private schemas.

Apply platform ASVS 5.0 L2 and applicable L3, NIST SP 800-63-4 (63B-4/63C-4 for assertion/assurance), RFC 9700 for Authentication-owned OAuth security and RFC 9457 for HTTP problems. WCAG 2.2 AA and BCP 47 apply to presentation. UK GDPR and applicable installation jurisdiction's data protection obligations are qualified by Privacy/Legal Compliance; preserve data-subject rights, lawfully limited retention and accountable evidence. Refer to the governing Resources register; the suite does not certify legal compliance or reimplement federation protocols.

## 5. Dependencies and composition

<a id="full-cross-capability-interfaces-and-direction"></a>
<a id="approved-iam-suite-façade-and-presentation-decision--18-november-2026"></a>
Bind compatible public contracts with no private imports or reciprocal authority calls. The four member contracts are essential. Clock and Error Normalisation provide shared qualified time and errors. All selected conditional capabilities are mandatory for the operation that requires them; their absence is never permission. The integration does not require all cooperating artefacts to import the suite or one another. Source-owner calls and host-bound qualified inputs must retain their real dependency direction; do not conceal cycles behind callbacks.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Identity | Independent directory, standing, governance, provisioning, lifecycle and guarded command ports | Required | Current facts, receipts; refuse protected affected work |
| Authentication | Verified assertion, session status, recovery, revoke, credential lifecycle | Required | Preserve all assurance, refuse unknown or revoked context |
| Authorisation | Current resource decision, permission registration, grant/lifecycle and admission reservation | Required | Exact binding, detailed denial/step-up; never fallback |
| Profile | Purpose-scoped disclosure and rights disposition | Required | Withhold unavailable or refused attributes and mark case partial |
| Clock | Qualified current-time | Required | No trusted time means no fresh protected admission |
| Error Normalisation | normalise-error | Required | Safe source error projection; fallback safe unknown, no raw exception |
| Durable execution | Provider-neutral durable intent, checkpoint, worker, reconciliation and scoped query; reference Temporal Gateway execution-port, worker-lifecycle, operation-reconciliation | Required for multi-owner durable work; gateway selected provider | Host supplies scoped execution and any required generic persistence resources; suite supplies registered handlers and checkpoint management; refuse affected durable start if absent; independent owner-local restrictions continue |
| Configuration | Effective settings and provenance | Optional governed settings | Validated selected scope and revision; absent uses secure declared defaults, unknown required setting holds |
| Policy / Workflow / Privacy / Legal Compliance | Qualified applicability, procedure completion, disclosure/retention/hold facts | Conditional via independent owner/host-supplied evidence | Verify exact bound current result before protected effect; no reverse protected call or duplicate authority |
| Audit | Independent evidence intake/custody through trusted producer path | Conditional mandatory evidence | Refuse or hold affected effect when required custody cannot be established; no IAM→protected Audit query→IAM recursion |
| Logging / Observability | Diagnostic/signal intake | Optional | Bounded loss indicated, no security fallback |
| Message Queue / Scheduler | Committed source handoff and registered task occurrence | Optional selected transport/scheduling | Use equivalent documented durable relay/execution; never rely on schedule for revocation or expiry |
| Mailer / Notifications | Owner-authorised destination and delivery | Conditional | Delivery failure explicit; no direct provider authentication or duplicate contact storage |
| Reporting / Help / i18n | Authorised reporting source and native resource contributions | Optional consumer assembly | Native status and message/help contributions remain independent; no runtime circular requirement |
| Theme Manager | effective-theme | Required when presentation enabled | Use shared tokens; refuse incompatible presentation without disabling headless service |

Compose once, validate member versions, declared scopes, public resources, provider identities and selected modes, then register permission definitions, owner task descriptors and approved presentation/help/message declarations through public composition. No duplicate task names (scope owner plus stable name); reject incompatible or ambiguous registrations. Member-owned tasks keep their own handler/retry policy; suite reconciliation scan runs every 30 seconds for overdue restriction and every 5 minutes for other eligible pending work, batch max 100, no overlapping scope claim, resume checkpoint after missed occurrence. Stop new work on shutdown; release connections only after draining or qualified incomplete status. Readiness records per operation, not a false global healthy flag.

Infrastructure: host supplies separately scoped member persistence, migration and runtime roles, key services, mail and qualified time under each contract; suite does not provision or access other member tables. Durable coordination uses scoped provider connections and, where needed, a separately scoped general-purpose persistence resource for suite-owned technical records. The suite owns checkpoint adapters, migration, reconciliation and cleanup; no fixture or in-memory substitution for operational durable work. Use provider guarantees without duplicating records. Establish consistent recovery points or reconcile source receipts and technical checkpoints before resuming. Reference development is Docker Desktop application PostgreSQL 18 owner isolation (DB-01), Temporal H2 scoped mTLS/JWT (WF-01, WF-02, SEC-01), qualified UTC (UTC-01), synthetic SMTP only (ML-01; ML-LIVE-01 conditional for approved live mail). Installation owner coordinates APP-01–04, ingress/security and recovery gates as applicable. No deployment readiness from a catalogue; uncatalogued environments must supply accepted resource contracts. Do not join private infrastructure control networks.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| iam-integration.presentation | Boolean true | Installation; false headless | Host deployment, restart/recompose |
| iam-integration.pages.enabled | Boolean true | Installation; false permits embedding only | Host deployment |
| iam-integration.pages.basePath | Safe local route /iam | Installation; collision-free | Host, validated before activation |
| iam-integration.health.enabled | Boolean false | Installation; independent optional contribution | Host, authorised server routes required |
| iam-integration.decisionTimeoutMs | Integer 2000 | Installation 100–2000; may tighten | Authorised operator; new requests |
| iam-integration.maxActivePerTenant / maxActiveInstallation | Integers 100 / 1000 | Installation and narrower tenant quota; positive, tenant ≤ installation; owner-local containment exempt | Operator; new intake, no cancellation of existing work |
| iam-integration.terminalRetentionDays | Integer 90 | Installation, 1–90 absent separately qualified lawful requirement; holds override | Governed retention authority; eligibility checked at disposal |
| iam-integration.locale | BCP 47 en-GB | Host default, user locale via approved preference | User preference changes presentation only |

Member settings, role policy, secrets, keys and source retention are not suite-owned. Required binding references are host server-only resources, not mutable client settings. Validate scope precedence (installation cap then permitted narrower tenant choice), effective revision and floors before accepting change; invalid, missing critical binding or unavailable required policy blocks affected mode. Configuration may manage declared live settings, never weaken mandatory bounds. Authorised operators inspect effective values, source and validation; no secret display. Stable contracts evolve additively, with versioned process definitions, resource schemas, error and permission IDs. Reject incompatible required ports before enabling protected service. Preserve earlier accepted records and support compatible workers across deployment; no silent meaning changes or fallback to obsolete security.

## 6. Presentation, help and internationalisation

<a id="gui-and-application-host-presentation"></a>
IAMINT-04: ship two separate optional contributions: IAM Suite Dashboard for orientation and navigation, and privileged IAM System Health for integration operations. Host owns final routes/sidebar and branding; member screens remain authoritative. Default routes below relative to configured basePath. All presentation uses public operations and Theme Manager, not private member state. Personal/self-service and administration are visibly distinct. Start a coordinated process from its owner-provided eligible intent or contextual source link; the Operations view offers authorised named intent initiation and confirmation, never arbitrary owner commands. If an owner requires a dedicated editor or credential channel, route to that owner and resume from its source reference. The health view is never the default dashboard. Support headless and embedded modes without disabling underlying operations or member screens.

| Screen / default route | Purpose, presentation and interaction | Public operations / permissions | Help and messages |
|---|---|---|---|
| IAM Suite Dashboard /iam | Personal account links and separately scoped administration links to Identity people/groups/tenants, Authentication security, Authorisation roles/access, Profile personal information/rights and contextual Configuration. Show only entitled links and qualified source summaries. | getOverview; self or overview:view | iam-integration.overview; overview.* |
| Operations /iam/operations | Filter by authorised kind/state/period, stable paginated list with partial/unknown and source coverage; select exact case | listOperations, startCoordinatedOperation; operations:view/start or eligible own case | iam-integration.operations; operations.* |
| Operation detail /iam/operations/:id | Stage timeline, effective vs observed timestamps, per-owner disposition, source links, outstanding obligations, approved retry/cancel and export manifest; no raw exports | getOperationStatus, getRevocationProgress, getExportManifest, requestReconciliation, cancelPendingOperation; each exact permission | iam-integration.operation; operation.*, action.* |
| Reconciliation /iam/reconciliation | Delayed/uncertain work queue, severity, current restriction, qualified source receipt and explicit remedy; confirm exact scope and revision before retry | listOperations, requestReconciliation; operations:view/reconcile | iam-integration.reconciliation; reconciliation.* |
| IAM System Health /iam/system-health | Separately privileged provider readiness, dependency compatibility, contract revisions, safe diagnostic codes, overdue counts and source-linked evidence; no names/tokens/private infrastructure | getMemberIntegrationHealth, getSuiteReadiness; health:view/status:view | iam-integration.health; health.* |

Show loading, empty, partial, unknown, restricted, unavailable, conflict and success states distinctly, never an empty list for unknown coverage. Preserve filters on recoverable error; re-read current revision after conflict; show clear pending and irreversible-effect warnings, confirm destructive/privileged intent and trigger member-owned step-up where required. Server reauthorises every query and action; no client permission as authority. Support responsive keyboard navigation, visible focus, accessible labels and error summaries, live status announcements without colour alone, reduced motion and WCAG 2.2 AA in light/dark themes. Accessible table alternatives on narrow screens. Deep links validate actual scope; never disclose unauthorised targets.

Native help is owned by IAM Integration under ADR-0011, independently of runtime Help selection. Publish versioned native resources and public contribution envelope; no confidential operational details in public distributions. Topics and context: overview (authenticated orientation and source responsibilities), operations/operation (eligible requester/admin; lifecycle, certainty, scope, source links and receipts), reconciliation (privileged; safe retry and unknown outcomes), health (operators; readiness, escalation and provider recovery), rights (subject/authorised coordinator; export, hold and partial disposition), security (authorised audience; step-up, restrictions, no impersonation), integration (developers/operators; root contract, required bindings, headless and composition, failure modes, tasks, compatibility). Provide context links at every screen/action and safe error guidance; developer docs cover all public operations and member ownership. No copied member help.

Own namespace iam-integration with en-GB base catalogue and supported locale variants. Keys overview.*, operations.*, operation.*, reconciliation.*, health.*, action.*, state.*, error.* cover every label, help link, validation/error, confirmation, accessible announcement, state and outcome; error keys correspond exactly to §3 code suffixes. Parameters are bounded safe counts, status codes, opaque authorised references, duration and qualified instant; no raw exception, untrusted markup or personal data. Resolve locale from authorised preference/host negotiation, fallback en-GB; date/time/number formatting through locale-aware presentation and qualified Clock semantics, UTC interchange unchanged. Support right-to-left direction, safe interpolation, pluralisation and compatible override validation. Contribute native messages through the standard public resource declaration, not consumer copying. No translation of credentials, identifiers, policy evidence or source codes.



## Scope-capable caller and access-decision target (compatibility 1)

This additive suite provider facet supplies the approved caller-resolution and access-decision-port to Policy and other protected capabilities, including genuine installation and personal-group contexts. It does not replace the legacy or Booking-specific signatures. The implementation is to be built; no operational compatibility is implied.

~~~ts
// The named structures are Authorisation's published public contract types,
// not imported member implementation or redefined security semantics.
import type { CallerAssertion, DecisionInput, Decision, ResourceDescriptor,
  Scope, PermissionDefinition } from '@nuxt-layers/authorisation'
export interface ScopedIAM<E> {
  resolveScopedCaller(event:E):Promise<CallerAssertion|null>
  decideScoped(event:E,input:DecisionInput):Promise<Decision>
}
export type ScopedIAMResource = ResourceDescriptor
export type ScopedIAMScope = Scope
export type ScopedIAMPermission = PermissionDefinition
~~~

The suite composition supplies this scoped facet through its existing caller/access contribution. The request/workload event authenticates the invoking owner, and CallerAssertion identifies the acting subject; checking one never substitutes for checking the other. Resolve through the existing Authentication/Identity public contracts, validate standing and current context, then invoke the bound AuthorisationService.authorise with the exact DecisionInput. Null only for confirmed absence; unavailable rejects the read rather than becoming unauthenticated. Re-resolve and validate the assertion, server-owned purpose/correlation, independently qualified observation and true resource owner/revision before authorisation. No client-selected scope or projected caller assertion is authority. No public or guest authorisation is enabled by this facet for Policy; reject public, guest, break-glass unless expressly supported by the consuming contract, and non-allowed standing. Do not turn step-up or unavailable into allowed. The full decision retains evaluatedAt, validUntil, obligations, policy and source revisions; known refusal stays denied and unknown stays unavailable. Only a current allow bound to the exact invocation can be projected positively.

Installation scope uses Authorisation Scope {installationId,domain:2,kind:'installation'} for genuinely installation-owned resources, with separately issued Domain 2 authority. Tenant scope uses {installationId,domain:3,kind:'tenant',tenantId,groupId} using the actual tenant and owning group. Personal records belong to the permanent personal group, resolved through Identity; use its actual authorised partition and group, not the caller's currently selected tenant, creator identity or a made-up group. If unavailable or not representable under Authorisation's published scope, refuse rather than silently elevate to installation. Account, organisation, person, activity and resource identifiers are domain selectors, not IAM scope kinds. Resolve true resource ownership independently; verify sharing via explicit qualified grants and both authority contexts. Preserve the exact target group even for explicitly authorised cross-tenant access. No direct member calls by Policy, no new permission engine, no inferred tenant or parallel security registry. Register Policy permissions exactly as its contract declares, with declared risk/effect and public/guest eligibility false. Any required Authorisation obligations remain binding; if the source cannot satisfy them, refuse the operation.

Independent substitute acceptance: installation authority cannot read tenant policy data; personal-group sovereignty, cross-group denial, qualified explicit sharing, revoked membership, terminated service credential, stale/step-up/unknown decision, wrong resource and expiry. Validate the positive scope and full decision in the real composed suite before operational activation. No backward-incompatible changes to earlier interfaces.

## Files v2 — target trusted authority binding

This section is a bounded target integration facet, not acceptance of the legacy IAM suite wiring or replacement of member contracts. The source or common gateway performs public IAM member calls independently of Storage, with verified actor/session or workload standing and exact Authorisation DecisionInput (permission, resource descriptor, scope, purpose, correlation). It retains the canonical inputs, qualified Decision, member/source revisions, authenticatedAt, phishing-resistant assurance, evaluatedAt and validUntil, obligations and verified procedure/evidence references in scoped immutable provenance. Storage's AuthorityFact is a projection of this exact decision, not a transferable permission or new IAM decision API.

```ts
type StorageAuthorityVerifierV2 = Pick<import('@nuxt-layers/storage/contracts').AuthorityBinding,'verify'>
```

The IAM integration facet supplies this verifier in trusted server composition. Verify supplied opaque decision/assertion references resolve to protected provenance and match actor, resource owner/type/id, action/permission, installation/tenant/group, purpose, evaluation/expiry, all source revisions and obligations. Check current Identity standing, Authentication session/workload validity and Authorisation revocation/decision qualification using public member contracts before disclosure, effect or resumed work; allow only when exact outcome allow, allowed true, current and all obligations proven. Refused/step-up is denied, unavailable/stale/missing/unknown is unavailable. Guest/public are only explicitly permitted source actions; no public mutation or group inference. Privileged Storage procedures require recent phishing-resistant assurance (≤5 minutes) and independently qualified receipt. Verify service identity distinct from human and limited to owner task/scope. No source self-asserted booleans, no body credentials, no replay of prior actor for background work. This validation is not a discretionary Storage callback or new approval decision: source/gateway obtains current decisions and supplies facts; stale/superseded intent is fenced and must be requalified by source. IAM does not validate commercial allowances, content verdicts, disposal facts or bytes; other owner projections remain independent. Existing legacy APIs unchanged; target must pass independent conformance before activation.


## Scoped technical consumer target — Scheduler (additive version 1)

Keep the existing Booking shared IAM tenant/group facet unchanged. The suite's approved installation and application authority domains require a separate scoped projection for independently composed technical capabilities.

```ts
export type TechnicalScope = { installationId:string; kind:'installation' } |
  { installationId:string; kind:'tenant'; tenantId:string; ownerGroupId?:string }
export type TechnicalRef = { owner:string; type:string; id:string; scope:TechnicalScope; revision?:string }
export type TechnicalCaller = { scope:TechnicalScope; subjectId:string; principal:TechnicalRef;
  service?:TechnicalRef; purpose:string; assurance:Assurance; correlationId?:string }
export type TechnicalContext = { scope:TechnicalScope; actor:TechnicalRef; purpose:string;
  correlationId:string; deadline:string }
export type TechnicalResource = { scope:TechnicalScope; owner:string; type:string; id?:string; source?:TechnicalRef }
export interface ScopedTechnicalIAM<E> {
  resolveCaller(event:E):Promise<TechnicalCaller|null>
  resolveContext(context:TechnicalContext):Promise<TechnicalCaller|null>
  decide(caller:TechnicalCaller, action:string, resource:TechnicalResource):
    Promise<{allowed:boolean;reason:string;decisionRef?:TechnicalRef;validUntil?:string}>
}
```

The suite composition exposes this facet alongside the legacy Booking shape, not a separate identity provider. resolveContext verifies a bound workload/request context and current Authentication/Identity facts; a deserialised actor reference is not credentials. Installation authority is Domain 2 only, independently established; Domain 1 infrastructure credentials and tenant authority may not be projected into it. Tenant/group ownership is verified separately, no synthetic group or tenant; missing source, mismatch, expired authority, unavailable member or insufficient assurance denies. Require current decision provenance and exact action, purpose, resource, expected revision and validity before effects. Return structured denial or safe unavailable, never false anonymous admission. Scheduler projects the verified principal and assurance including recency and phishing resistance without weakening its own stricter controls; procedure and Audit are separate independent evidence. Do not grant permissions from task declaration or custody receipt. This target facet is not evidence of the implemented suite or member compatibility. Conformance checks include installation vs tenant, revoked workload, expired assurance, direct request forgery and cross-tenant access.

## Privacy scoped caller and access decision binding (target, additive)

Compatibility identifier **1** for this first Privacy-facing target binding (IAMIntegration caller-resolution and access-decision-port); this identifies the structural interface, not a release or a change to existing legacy consumers.

Additive target projection of caller-resolution and access-decision-port, bound once to the composed suite's member services. Existing tenant-only SharedIAM callers remain supported unchanged. Installation actor and resource have genuine installation ownership; never invent tenant/group values. For verified guests use source-issued current scoped eligibility, expiry and resource/action constraints under ADR-0023; no account creation required. A representative is a verified person acting under current specific delegation, not a new identity class. Workload callers use verified service authority, never fabricated human assurance. Resolve only trusted event/workload context. Positively unauthenticated returns null; IAM dependency loss rejects as unavailable (never null). Resolve proof reference, actor, scope, purpose, authentication time and phishing-resistant evidence from source authority; no plaintext proof. The Privacy register, not IAM, supplies controller selection. The decision requires exact scope, action and resource, current standing, member revocation, delegation and guest eligibility; Privacy applies its own operation-specific maximum ten-minute assurance for privileged work (stricter where required). Return a qualified decision with actual source identity/revision, observation and expiry, or an explicit refusal/unknown/unavailable. No positive result from a legacy member predicate alone, no role inference and no consent/rights eligibility from IAM.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing signatures and compatibility versions remain unchanged; no alternate production fallback.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export type PrivacyCaller = Omit<Authority,'controller'|'kind'> & {
    kind:'person'|'representative'|'guest'|'workload'; authenticatedAt?:Instant;
    phishingResistant?:boolean; delegation?:SourceRef; allowedOperations?:readonly string[];
    proofExpiresAt?:Instant; proofResource?:SourceRef }
  export interface PrivacyCallerFacet<C> {
    resolveCaller(c:C):Promise<PrivacyCaller|null>
    decide(c:PrivacyCaller, permission:string, target:SourceRef):Promise<ExternalResult<{allowed:boolean; assurance?:SourceRef}>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

## Content Security scoped authority facet (compatibility 1, additive target)

This is an owner-side server-only projection of ScopedTechnicalIAM and member published contracts. Preserve all existing facets. It does not implement Policy or Workflow approval decisions.

~~~ts
export namespace ContentSecurityAuthorityV1 {
 export type Id = string
 export type Scope = {installationId:Id;kind:'installation'} |
  {installationId:Id;kind:'tenant';tenantId:Id;organisationId?:Id;groupId?:Id;accountId?:Id}
 export type Ref = {owner:Id;type:string;id:Id;scope:Scope;revision?:string}
 export type Assurance = {level:'aal1'|'aal2'|null;phishingResistant:boolean;
   authenticatedAt?:string;phishingResistantAt?:string;expiresAt:string;evidence:Ref}
 export type Caller = {scope:Scope;principal:Ref;subjectId:Id|null;kind:'person'|'service'|'guest';
   service?:Ref;assurance:Assurance}
 export type Resource = {scope:Scope;owner:Id;type:string;id?:Id;revision?:Id;source?:Ref}
 export type Decision = {allowed:true;reason:string;reference:Ref;validUntil:string} |
   {allowed:false;reason:string;reference?:Ref;validUntil?:never}
 export interface Port<E> {
  resolveCaller(e:E):Promise<Caller|null>
  decide(caller:Caller,action:string,resource:Resource):Promise<Decision>
 }
}
~~~

Suite composition supplies this facet to Content Security, with trusted request/workload context, purpose and correlation bound on resolution (not browser input). Use Authentication AuthenticatedPrincipal (§4.15.1), verified actual Identity standing and resource scope, and Authorisation DecisionInput/Decision against exact resource/revision/purpose; decision reference identifies current qualified source revisions and verified obligation evidence, not a fabricated token. Level/null are preserved, service credential audience, exact source grant and delegated purpose independently established. Return null only for unauthenticated context; unavailable provider fails closed, no permission on ambiguity. High-risk Content Security human actions require current aal2, phishing-resistant true, both authenticatedAt and phishingResistantAt at most 10 minutes old (or stronger requirement), expiry and current decision strictly after effect, and approved source procedure separately. Service/guest never becomes a human session or gains that authority. No anonymous access. Policy and Workflow own requirement and outcome; the consuming owner independently validates exact operation/intent, source revision, mandatory routes, approvals, audit and validity. IAM does not expose a synthetic verifyProcedure or assume an approval from access. No operational claim for the legacy suite.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessAccessActor = { principal: ProcessSourceRef; kind: 'person' | 'service'; assurance: 'aal1' | 'aal2';
  phishingResistant: boolean; authenticatedAt: string; phishingResistantAt: string | null; session: string }
export type ProcessAccessDecision = { outcome: 'allow' | 'deny' | 'step-up' | 'unavailable'; allowed: boolean;
  obligations: readonly string[]; requiredAssurance?: { level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number } }
export interface ProcessIamFacet<E> {
  resolveProcessCaller(c: ProcessBindingCall<E>): Promise<ProcessQualification<ProcessAccessActor>>
  decideProcess(c: ProcessBindingCall<E>, input: { actor: ProcessAccessActor; permission: string; resource: ProcessSourceRef; facts: Readonly<Record<string,string|number|boolean|null>> }): Promise<ProcessQualification<ProcessAccessDecision>>
}
```

This is the suite's protected caller-resolution/access-decision contribution for Process. It resolves Authentication and Identity standing and calls the Authorisation ProcessAuthorisationFacet.decideProcess unchanged; the decision shape is identical to that owner. Independent incoming caller and workload verification, exact tenant anchor or personal group, actual Domain 2 installation versus Domain 3 use, current assurance and purpose; reject guest, public, break-glass, unsupported standing and ambiguity. No role, approval, access or tenant fabricated, preserve deny/step-up/unavailable and obligations. Does not claim full legacy suite reconciliation or replace ScopedIAM.

## Pricing caller and access decision binding (additive target)

Bind existing Authentication assertion, Identity service-standing verification and Authorisation v5 access-decision to Pricing's actual tenant/group resource. This is a projection of composed members, not a new independent identity service or a replacement for ScopedTechnicalIAM. Use the same null-capable current source assertion rules as Content Security, with Pricing's exact scope and permission definitions.

```ts
export namespace PricingIAMFacetV1 {
 type Scope = {installationId:string;tenantId:string;ownerGroupId:string}
type Ref = {owner:string;type:string;id:string;scope:Scope;revision?:string}
type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:string}
type Result<T> = {status:'verified';value:T;revision:string;observedAt:string;validUntil:string}|{status:'refused'|'unknown'|'unavailable';code:string}
 export type Assertion = {kind:'person'|'service';scope:Scope;actor:Ref;sessionId:string;
  authenticatedAt:string;expiresAt:string;assurance:{level:'aal1'|'aal2'|null;phishingResistant:boolean;
   phishingResistantAt:string|null};service?:{owningGroupId:string;tenantId:string;credentialId:string;audience:string};
  source:Ref;correlationId:string;purpose:string;deadline:string}
 export interface Port<E> {
  resolveCaller(event:E):Promise<Result<Assertion>>
  decide(caller:Assertion,input:{permission:string;resource:Ref;scope:Scope;purpose:string}):
   Promise<Result<{allowed:boolean;decision:Ref}>>
 }
}
```

Reject guest/public from protected Pricing calls; public price query has its own restricted path. Resolve the actual trusted request or workload credential, not a serialised Ref. Cross-check Authentication assertion and Identity service standing, map v2 Authentication service object and null assurance to v5 CallerAssertion with same credential/audience and actual selected tenant/group, bound revision/validity and correlation. AAL2 and recency/phishing-resistant floors are enforced for the human high/critical operations: no service receives AAL2, no fabricated session or delegated human proof. A service may perform only explicitly bound domain workload operations with independent scope grant; it cannot perform human approval/publication/correction or code issuance. An approval or Audit receipt does not provide permission. For authorised Configuration effective-setting reads use its additive qualified workload snapshot projection with matching actor, keys and owner; no service management. Refuse expired/revoked/unknown/insufficient or mis-scoped source and obligation. Existing member and suite surfaces remain unchanged; current manifest is not runtime evidence.
