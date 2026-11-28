# Centralized Notification Service

## High-Level System Design

| Attribute | Value |
|---|---|
| Document type | Solution Architecture / High-Level Design |
| Version | 1.0 |
| API runtime | ASP.NET Core Minimal API, .NET 11 |
| Background processing | Azure Functions, .NET isolated worker |
| Messaging | Azure Service Bus |
| Metadata and notification store | Azure Cosmos DB for NoSQL |
| Observability | OpenTelemetry |
| Architecture | Multi-tenant, event-driven microservice |
| Default delivery mode | Pull from the Notification Service API |
| Optional delivery mode | Asynchronous HTTP callback to validated subscriber endpoints |

------------------------------------------------------------------------

## 1. Executive Summary

The Centralized Notification Service is a shared platform capability for
creating, storing and retrieving in-app/application notifications for
multiple applications and microservices. It is the central system of
record for those notification records.

The service owns notification records and delivery state. A notification
is persisted before it is made available to consumers. The default
consumption model is **pull**: an authorized consumer retrieves
notifications by tenant, notification ID, type or business correlation.
Pull is the baseline because notifications
are durable records and consumers can retrieve them when they are ready.

**Push** is an optional delivery mode based on an explicitly registered
subscription and a validated HTTPS callback endpoint. A notification
is addressed to a tenant and subject and matches that subject's
subscription for the notification type. Callback delivery is
asynchronous: the create request persists the notification and durable
delivery intent without waiting for the callback. Independent workers
send callbacks with bounded concurrency, apply backpressure and persist
every delivery outcome. The service can support a very large total
subscription population without scanning all subscriptions for each
targeted notification.

In this document, **push means HTTP callback delivery to a registered
subscriber endpoint**. It does not mean email, SMS or mobile push through
an external messaging provider. The API or service that calls the
Notification Service remains responsible for sending email and SMS
through its own channel/provider integrations. It may also create an
in-app notification in this centralized service for the same business
event; these are separate responsibilities and delivery paths.

Typical caller responsibilities are:

1. Decide which audience and channels apply to the business event.
2. Call this service to persist the in-app notification and, when
   desired, request delivery to matching registered subscriber
   endpoints.
3. Send any required email or SMS directly through the caller's own
   provider integration and own that channel's retries and status.

If a callback does not return an accepted success response (by default
HTTP `200` or `201`) within the configured timeout, the delivery is
retried a bounded number of times. After the retry budget is exhausted,
the delivery is persisted as dead-lettered and made visible for
operations and controlled replay. The notification and its delivery
history remain in the database; a broker DLQ is an additional transport
safety net, not the only record of failure.

The service relies on the platform identity provider/API Gateway for
caller authentication. Opaque access tokens are validated through the
standard OAuth 2.0 Token Introspection protocol (RFC 7662) at the trusted
authorization server, or by the platform gateway which performs that
validation. The Notification Service must not treat a token as valid
because it is merely present or syntactically plausible.

### 1.1 Business objectives

- Centralize notification creation, persistence, retrieval and delivery
  status.
- Provide a shared in-app notification store for applications, separate
  from caller-owned email and SMS delivery.
- Provide a durable pull API with tenant-scoped listing and retrieval.
- Support opt-in push subscriptions without coupling notification
  producers to subscriber availability.
- Scale subscription fan-out independently from the notification API.
- Retry transient callback failures and retain terminal failures for
  investigation and replay.
- Standardize endpoint verification, authorization, idempotency,
  observability and audit behavior.
- Support opaque access tokens using a standards-based validation flow.

### 1.2 Architectural principles

1. **Persist first:** Commit the notification and its outbox work
   atomically before reporting successful creation.
2. **Pull is the default:** Push is optional and must not be required for
   a notification to be available.
3. **Tenant isolation:** Every notification and subscription is scoped
   to a tenant; tenant identity comes from trusted identity context or
   is validated against it.
4. **Asynchronous delivery:** Creation APIs enqueue targeted work;
   background workers resolve the subject/type subscription and send
   callbacks.
5. **At-least-once delivery:** Duplicates are possible. Stable IDs,
   idempotent handlers and consumer deduplication are required.
6. **Bounded work:** Bound per-tenant throughput, callback concurrency,
   payload size and retry count.
7. **Validate callback destinations:** Verify ownership and protect
   against server-side request forgery (SSRF) before enabling a
   subscription.
8. **Separate token validation from token issuance:** The identity
   provider issues and introspects opaque tokens; this service consumes
   validated identity claims.
9. **Reliable state and messages:** Use a transactional outbox and
   persist delivery attempts/results so broker operations can be
   reconciled.
10. **Protect notification data:** Minimize payloads, enforce access
    policy and never log credentials or sensitive message contents.

------------------------------------------------------------------------

## 2. Scope

### 2.1 In scope

- In-app notification creation, storage, retrieval and expiration.
- Tenant-scoped pull APIs, filtering, pagination and acknowledgement.
- Optional subscriptions to notification types/events.
- Subscription endpoint verification and lifecycle management.
- Asynchronous subscription fan-out and push delivery.
- Bounded retries, delivery status, dead-letter records and replay.
- Idempotency for creation and state-changing operations.
- Opaque-token validation through OAuth 2.0 introspection at the
  configured trusted issuer or API Gateway.
- Rate limiting, tenant isolation, audit and OpenTelemetry.

### 2.2 Out of scope

| Capability | Responsibility |
|---|---|
| User authentication and token issuance | Centralized Identity Provider |
| Gateway authentication and initial authorization | API Gateway |
| Opaque token introspection | Trusted OAuth 2.0 authorization server |
| Business event ownership and business policy | Producing microservice |
| Sending email and SMS | Calling/producing API, using its own provider integration |
| Mobile push through a device/provider channel | Calling/producing API or a separate channel service |
| Subscriber callback implementation and availability | Subscriber |
| Guaranteed exactly-once delivery | Not achievable across independent services |
| User/device management | Identity or application-specific service |

The Notification Service does not implement an identity provider. It
must validate gateway-provided identity context according to the
platform trust model and must not trust a caller-supplied tenant,
origin or service identity without authorization checks.

------------------------------------------------------------------------

## 3. Core Domain Concepts

### 3.1 Tenant

A tenant is the organizational boundary owning a notification or
subscription. Tenant-scoped access is mandatory for every read and
write. A caller may act only for tenants permitted by its authenticated
client identity and policy.

### 3.2 Notification

A notification is a durable, immutable business message with a stable
envelope containing `notificationId`, `tenantId`, `origin`, `source`,
`subjectId`, `type`, `subject`, event and service timestamps, schema
version and a type-specific `payload`. The envelope fields are stable
across notification types; the payload shape is not. Each `type` can define its own versioned
payload schema, and the service may validate against that schema when
configured. There is no single fixed business payload shape.

`source` identifies the authenticated producing service and is derived
from trusted identity context. `origin` identifies the originating
application or business system and is validated against producer policy.
`subject` is a concise user-facing title/summary. Delivery state is
tracked separately because one notification may be retrieved by pull
consumers and delivered to many subscriptions.

The common envelope is intentionally small and stable:

| Property | Requirement | Meaning |
|---|---|---|
| `notificationId` | Service-generated | Stable notification identifier |
| `tenantId` | Route-derived | Authorized tenant boundary |
| `subjectId` | Route-derived | User/application subject that owns this notification |
| `origin` | Required | Originating application/business system |
| `source` | Required, service-derived | Authenticated producing service |
| `type` | Required | Versioned notification type, such as `invoice.approved` |
| `subject` | Required | Concise display title/summary |
| `schemaVersion` | Required | Version of this type's `payload` schema |
| `eventTimestamp` | Required | UTC time the business event occurred |
| `createdAt` | Service-generated | UTC time the Notification Service persisted it |
| `payload` | Required | Type-specific JSON object; shape varies by type/version |
| `correlationId` | Optional | Producer/business correlation identifier |
| `expiresAt` | Optional | UTC expiry time under retention policy |

Keep new business-specific fields inside `payload`, rather than adding
ad hoc top-level properties. Add or change common envelope properties
only through a reviewed, backward-compatible contract change.

Do not place large files, credentials, access tokens or data that the
consumer is not authorized to see in a notification payload. Prefer a
minimal event and a reference to an authorized business API.

### 3.3 Notification audience

The notification is scoped to the `subjectId` in its route. Push
delivery selects the active subscription matching the
`tenantId` + `subjectId` + `type` tuple. The callback endpoint is the
delivery target; no separate `recipient` field is needed in the request
payload. This avoids broadcasting a user-specific notification to every
subscriber of the same type. Pull access is authorized against both the
tenant and subject in the route.

### 3.4 Subscription

A subscription is a tenant- and subject-scoped registration for one
notification `type`, one callback endpoint and its callback
authentication credential. The authenticated subject is taken from
trusted identity context and must match the `subjectId` in the route.
Each subscription has a stable `subscriptionId`, verification state,
lifecycle state, version and audit timestamps.

Enforce one active subscription per `tenantId` + `subjectId` + `type`.
Adding a second callback for the same tuple requires an explicit
multi-endpoint feature rather than silently duplicating delivery.

### 3.5 Delivery

A delivery is the service's attempt to deliver a particular
notification to a particular subscription. It has a stable
`deliveryId`, subscription version, state, attempt count, next attempt
time, response classification and terminal outcome.

### 3.6 Endpoint verification

Endpoint verification proves that a subscriber can receive a challenge
at the registered callback URL and return the expected one-time
challenge value. It is not an authentication mechanism for notification
API callers, and it does not replace authorization or ongoing endpoint
security.

### 3.7 Opaque access token

An opaque access token has no locally verifiable claims. The API
Gateway or Notification Service validates it by calling the trusted
issuer's OAuth 2.0 Token Introspection endpoint over TLS using
confidential client authentication. The introspection response's
`active` value and trusted claims determine whether and how the request
is authorized. Never decode an opaque token as if it were a JWT.

### 3.8 Channel responsibility boundary

The Notification Service stores and exposes in-app/application
notifications through pull APIs and, optionally, delivers them to
registered HTTPS subscriber endpoints. It does not send email or SMS,
manage email addresses or phone numbers for delivery, or integrate with
email/SMS provider APIs. The caller decides which channels are needed
and sends email/SMS itself. A caller may independently create a notification record here so an
authorized application consumer can retrieve it.

------------------------------------------------------------------------

## 4. High-Level Architecture

The service has two logical planes:

- **Control plane:** Notification API, subscription management,
  endpoint validation, metadata, authorization and delivery status.
- **Processing plane:** Outbox publishing, fan-out orchestration,
  push dispatch, retry scheduling, reconciliation and dead-letter
  operations.

### 4.1 Main components

| Component | Technology | Responsibility |
|---|---|---|
| Notification API | ASP.NET Core Minimal API | Create, retrieve, acknowledge notifications; manage subscriptions and delivery state |
| Metadata repository | Azure Cosmos DB for NoSQL | Notifications, subscriptions, idempotency, delivery records and outbox |
| Messaging | Azure Service Bus | Durable commands and fan-out/delivery work |
| Outbox publisher | Cosmos DB Change Feed / Azure Functions | Publish committed work to Service Bus |
| Subscription resolver | Azure Functions and queue-driven workers | Resolve the subject/type subscription and schedule delivery work |
| Push dispatcher | Azure Functions | Send callbacks, classify responses and persist outcomes |
| Retry scheduler | Service Bus scheduled messages / timer worker | Schedule bounded retries and terminalize exhausted deliveries |
| Identity provider | Existing platform component | Issue opaque tokens and expose RFC 7662 introspection |
| API Gateway | Existing platform component | Authenticate callers, apply policy/rate limits and propagate trusted identity |
| Observability | OpenTelemetry | Traces, metrics, structured logs and alerts |

### 4.2 Processing overview

```text
Calling / Producing API
  ├── email/SMS (when required) ──► Caller-owned providers
  │
  └── POST in-app notification
  ▼
Notification API ── transaction ──► Cosmos DB
                                      ├── notification record
                                      └── outbox record
                                            │ change feed
                                            ▼
                                      Service Bus command
                                            │
                                            ▼
                                   Subscription resolver
                                  (targeted, resumable work)
                                            │
                          ┌─────────────────┴─────────────────┐
                          ▼                                   ▼
                 Pull notification store              Push delivery queue
                                                              │
                                                              ▼
                                                   Push dispatcher workers
                                                              │ HTTPS
                                                              ▼
                                                   Validated subscriber URL
                                                              │
                        success ────────────────────────────────┤
                        failure ─► retry scheduler ────────────┤
                        exhausted ─► DB dead-letter + broker DLQ
```

Pull availability is independent of push completion. The notification
is queryable as soon as its creation transaction commits.
Email/SMS delivery is outside this processing flow and is not triggered
or managed by the Notification Service.

### 4.3 Targeted subscription resolution

Every notification create request is scoped to one `{tenantId,
subjectId}` and one `type`. Resolve the subscription using the
`tenantId` + `subjectId` + `type` key; do not enumerate all tenant
subscriptions. Persist the notification first, then enqueue one
deterministic delivery when a verified active subscription exists.

If no active subscription matches, keep the notification available to
the authorized pull API and record `NoMatchingSubscription` as its
callback-delivery outcome. Subscription lookup and callback delivery
remain asynchronous/replayable where needed, but normal targeted
delivery is a bounded operation. The system must still partition and
load-test for a large total subscription population and high rates of
per-subject notifications. Tenant-wide broadcasts are not part of this
API; add a separate explicitly authorized bulk-delivery contract if
required later.

------------------------------------------------------------------------

## 5. Notification, Subscription and Delivery Lifecycles

### 5.1 Notification lifecycle

| Status | Meaning |
|---|---|
| `Available` | Persisted and available to authorized pull consumers |
| `Expired` | Past retention policy and unavailable for normal retrieval |
| `Deleted` | Logically deleted according to policy; tombstone may remain |

Push processing is tracked separately and does not change notification
availability.

### 5.2 Subscription lifecycle

| Status | Meaning |
|---|---|
| `PendingVerification` | Created but callback ownership is not verified |
| `Active` | Verified and eligible for matching notifications |
| `Paused` | Temporarily excluded from new fan-out |
| `Disabled` | Explicitly disabled; no new deliveries |
| `VerificationExpired` | Verification challenge expired before completion |
| `CredentialInvalid` | Callback rejected the stored bearer token; rotate and reverify it |

Only an `Active` subscription can receive new push deliveries.

### 5.3 Delivery lifecycle

| Status | Meaning |
|---|---|
| `Pending` | Delivery work is persisted and awaiting dispatch |
| `InProgress` | A worker has claimed the delivery |
| `Succeeded` | Callback returned an accepted success response |
| `RetryScheduled` | Transient failure; another bounded attempt is scheduled |
| `DeadLettered` | Retry budget exhausted or permanent delivery failure |
| `Cancelled` | Delivery was cancelled by policy or operator |

### 5.4 Lifecycle rules

- Notification creation is successful only after notification and
  outbox/fan-out intent are durably committed.
- A notification remains pullable regardless of push endpoint failure.
- Unverified, paused or disabled subscriptions do not receive new
  deliveries.
- Subscription changes after the fan-out snapshot apply to subsequent
  notifications; an already-created delivery uses its recorded
  subscription version and configured cancellation policy.
- A successful callback is not proof that the subscriber processed the
  event exactly once. Include stable notification and delivery IDs for
  consumer deduplication.
- An expired or deleted notification must not be replayed unless an
  explicitly authorized retention/replay policy permits it.

------------------------------------------------------------------------

## 6. Functional Requirements

### FR-01: Create notification

Validate the stable envelope, tenant, notification type, retention,
caller authorization and payload size. When a type-specific schema is
configured, validate the payload against it. Create a stable ID and
persist the notification and outbox/fan-out intent atomically. Return
`202 Accepted`
for asynchronous processing or `201 Created` when the resource is
immediately available; choose one API contract and apply it consistently.
This operation creates the in-app/application notification record; it
does not send email or SMS. The calling API owns those channel decisions
and provider calls.

### FR-02: Pull notifications

Allow authorized consumers to retrieve notifications by notification
ID or tenant/subject path, with optional type/time/correlation filters.
Use bounded pagination with opaque continuation tokens. Enforce tenant,
subject and caller authorization on every page and point read.

### FR-03: Pull read-state tracking (optional)

Per-user read/acknowledgement state is not part of the base
subscription-based notification model. If a product requires it, add it
as a separate, optional feature keyed by the authenticated consumer and
notification ID; do not add a recipient field to the shared notification
envelope or mutate the shared notification for one consumer.

### FR-04: Create and manage subscriptions

Allow an authenticated subject to create one subscription per event
type, inspect, pause, resume, update and delete it. Derive the
`subjectId` from trusted identity context and require it to match the
route. Require an HTTPS callback URL and an opaque bearer credential for
the callback endpoint. Changes must be versioned and audited.

### FR-05: Verify callback endpoint

Before activation, send a short-lived, single-use verification
challenge to the callback endpoint. Activate only after the challenge
response matches. Verification must use the same SSRF-safe outbound
network controls as delivery. Do not send real notification payloads
while verification is pending.

### FR-06: Push notification

Match the active subscription by tenant, subject and event type; create
one durable delivery and send the callback with the subscription's
opaque bearer credential. Provide stable IDs and the versioned event
envelope. Never wait for the callback in the notification creation API.

### FR-07: Push success and retry

By default, treat only HTTP `200` and `201` as successful delivery, as
requested by the subscriber contract. A documented policy may allow
other explicitly configured 2xx responses such as `202`. Do not treat
redirects as success; do not follow redirects automatically.

For timeouts, connection failures, HTTP `408`, `429` or retryable `5xx`,
retry with bounded exponential backoff and jitter. Permanent client
errors are dead-lettered or disabled according to policy, without
repeated pointless retries. Persist every attempt and response category.
On `401` or `403`, do not retry an invalid bearer credential: set the
subscription to `CredentialInvalid` and require credential rotation and
endpoint reverification.

### FR-08: Dead-letter and replay

After the configured retry limit, persist `DeadLettered` state and
failure metadata in the database and retain the broker message in its
DLQ when applicable. Provide authorized monitoring and controlled
replay. Replay must preserve notification/delivery identity or create
an explicit replay generation, be idempotent, and respect current
subscription and retention policy.

### FR-09: Validate opaque access tokens

Authenticate API callers using gateway-validated identity or RFC 7662
introspection against a configured trusted issuer. Validate that the
token is active, intended for this API, not expired/revoked according to
issuer response, and authorized for the requested tenant/operation.
Cache introspection results only for a short, policy-approved period;
revocation and issuer outage behavior must be explicit. Fail closed for
protected operations when token validity cannot be established.

The notification service is not the token issuer. Do not invent a
homegrown opaque-token format or use subscription challenge tokens as
API bearer credentials.

### FR-10: Expiration and retention

Apply configurable tenant/business retention policies. Expire
notifications, deliveries, verification challenges and idempotency
records through asynchronous cleanup with audit/tombstone requirements
considered.

### FR-11: Audit and lifecycle events

Audit notification creation, pull access where required, acknowledgement,
subscription changes, verification, each terminal delivery outcome,
dead-letter replay and administrative actions. Never include full
secrets or unrestricted notification bodies in audit logs.

------------------------------------------------------------------------

## 7. Non-Functional Requirements

### 7.1 Scalability

- API instances are stateless and horizontally scalable.
- Fan-out and push dispatch scale independently from the API.
- Pagination and batch sizes are bounded.
- Apply tenant-level fairness and global backpressure.
- Index subscriptions by tenant and notification type/filter keys.
- Capacity-test queue partitions, database hot partitions and outbound
  connection limits.

### 7.2 Availability

Initial target: 99.9% monthly availability for metadata/control-plane
APIs, subject to deployment and dependency configuration. Pull
availability must not depend on callback endpoint availability.

### 7.3 Reliability

- Use transactional outbox for database-to-broker publication.
- Assume at-least-once message processing.
- Use deterministic IDs, idempotency keys and conditional writes.
- Bound retries and use exponential backoff with jitter.
- Persist terminal failures in the database and monitor broker DLQs.
- Reconcile pending work, stale leases, outbox lag and orphaned queue
  messages.

### 7.4 Security and privacy

- Require authenticated M2M or user identity and tenant authorization.
- Validate opaque tokens using a trusted RFC 7662 issuer or gateway.
- Use TLS for APIs, introspection and callback delivery.
- Enforce endpoint allowlists/network protections and SSRF controls.
- Minimize notification payloads and protect data at rest.
- Never log bearer tokens, introspection credentials or sensitive
  notification content.

### 7.5 Observability

Use W3C Trace Context and OpenTelemetry through the API, database,
outbox, Service Bus, orchestrator, delivery workers, token introspection
and callback request. Track queue age, fan-out progress, attempt
outcomes, DLQ volume and tenant throttling without high-cardinality
metric labels.

------------------------------------------------------------------------

## 8. API Specification

### 8.1 Conventions

Base URL:

```text
https://notification.example.com/v1
```

Use JSON with camelCase property names, UTC ISO-8601 timestamps,
standard HTTP status codes and RFC 9457 Problem Details. Use
`Idempotency-Key` for create and
state-changing operations. Use `ETag`/`If-Match` for concurrent
subscription updates where appropriate. Continuation tokens are opaque,
signed or server-side references; clients must not construct them.

Example resource pattern:

```text
/v1/{tenantId}/subjects/{subjectId}/notifications
/v1/{tenantId}/subjects/{subjectId}/subscriptions
```

`tenantId` and `subjectId` are path-scoped; the API verifies both against
trusted identity/policy context. A producer may create notifications for
another subject only when its M2M identity is explicitly authorized to
act on that subject.

### 8.2 Create notification

```http
POST /v1/{tenantId}/subjects/{subjectId}/notifications
Idempotency-Key: <unique-request-key>
```

Request:

```json
{
  "origin": "billing-portal",
  "source": "invoice-service",
  "type": "invoice.approved",
  "subject": "Invoice approved",
  "schemaVersion": 1,
  "correlationId": "CORRELATION-10001",
  "eventTimestamp": "2026-11-28T11:00:00Z",
  "payload": {
    "invoiceId": "INV-10001"
  },
  "expiresAt": "2026-12-01T00:00:00Z"
}
```

The tenant and subject come from the route, not the body. The service
derives the authoritative `source` from trusted M2M identity; if the
request includes `source`, it must match that identity. Validate
`origin` against producer policy, and validate payload size and the
type-specific schema when configured. `eventTimestamp` is the producer's
business-event time; `createdAt` is set by the service when persisted.
The service matches a subscription by tenant, subject and type. If none
exists, it still persists the notification for pull retrieval and
reports that no callback subscription matched.

Response: `202 Accepted`

```json
{
  "notificationId": "NOTIFICATION-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "origin": "billing-portal",
  "source": "invoice-service",
  "type": "invoice.approved",
  "subject": "Invoice approved",
  "schemaVersion": 1,
  "correlationId": "CORRELATION-10001",
  "eventTimestamp": "2026-11-28T11:00:00Z",
  "payload": {
    "invoiceId": "INV-10001"
  },
  "status": "Available",
  "createdAt": "2026-11-28T11:00:00Z",
  "expiresAt": "2026-12-01T00:00:00Z",
  "subscriptionDeliveryStatus": "Queued"
}
```

`subscriptionDeliveryStatus` describes asynchronous callback delivery
to the matching subject/type subscription; it does not delay or block
pull availability. It says nothing about email or SMS delivery, which
is owned by the caller. Use `Queued` when a matching active subscription
exists and `NoMatchingSubscription` otherwise. Repeating the request with the same
idempotency key and payload returns the original result. Reusing the key
with a different payload returns `409 Conflict`.

### 8.3 Get notification by ID

```http
GET /v1/{tenantId}/subjects/{subjectId}/notifications/{notificationId}
```

Response: `200 OK`

```json
{
  "notificationId": "NOTIFICATION-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "origin": "billing-portal",
  "source": "invoice-service",
  "type": "invoice.approved",
  "subject": "Invoice approved",
  "schemaVersion": 1,
  "correlationId": "CORRELATION-10001",
  "eventTimestamp": "2026-11-28T11:00:00Z",
  "payload": {
    "invoiceId": "INV-10001"
  },
  "status": "Available",
  "createdAt": "2026-11-28T11:00:00Z",
  "expiresAt": "2026-12-01T00:00:00Z"
}
```

Return `404` when absent or not visible to the caller, according to
platform anti-enumeration policy. Do not reveal cross-tenant existence.

### 8.4 List/pull notifications

```http
GET /v1/{tenantId}/subjects/{subjectId}/notifications?type=invoice.approved&after=2026-11-28T00:00:00Z&limit=50
```

Response: `200 OK`

```json
{
  "items": [
    {
      "notificationId": "NOTIFICATION-10001",
      "tenantId": "TENANT-0001",
      "subjectId": "USER-10001",
      "origin": "billing-portal",
      "source": "invoice-service",
      "type": "invoice.approved",
      "subject": "Invoice approved",
      "schemaVersion": 1,
      "correlationId": "CORRELATION-10001",
      "eventTimestamp": "2026-11-28T11:00:00Z",
      "payload": {
        "invoiceId": "INV-10001"
      },
      "createdAt": "2026-11-28T11:00:00Z",
      "expiresAt": "2026-12-01T00:00:00Z"
    }
  ],
  "nextPageToken": "opaque-continuation-token"
}
```

Support bounded `limit`, stable ordering (for example creation time
then notification ID), and filters that align with indexed access
patterns. Do not promise arbitrary cross-tenant search. A consumer that
needs reliable polling should use a cursor and overlap/deduplicate by
notification ID to tolerate concurrent writes.

### 8.5 Optional read-state extension

The base API does not expose a read-acknowledgement endpoint. If
per-consumer read state is later required, define a separate resource
keyed by authenticated subject ID and notification ID; it must not be
stored as a global notification status.

### 8.6 Create subscription

```http
POST /v1/{tenantId}/subjects/{subjectId}/subscriptions
Idempotency-Key: <unique-request-key>
```

Request:

```json
{
  "callbackUrl": "https://consumer.example.com/hooks/notifications",
  "type": "invoice.approved",
  "opaqueToken": "<opaque-bearer-token>"
}
```

Response: `202 Accepted`

```json
{
  "subscriptionId": "SUBSCRIPTION-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "type": "invoice.approved",
  "status": "PendingVerification",
  "verification": {
    "expiresAt": "2026-11-28T11:10:00Z"
  }
}
```

The service derives the subject identity from trusted authentication
context and requires it to match `{subjectId}`. The callback credential
is a bearer secret: accept it only over TLS, never return it in responses,
and never log it. Do not activate the subscription until the endpoint
and credential verification succeeds.

### 8.7 Verify subscription endpoint

The service sends a challenge request to the callback URL:

```http
POST <callbackUrl>
Content-Type: application/json
Authorization: Bearer <subscription-opaque-token>
X-Notification-Verification: <one-time-challenge>
```

```json
{
  "type": "notification.endpoint_verification",
  "subscriptionId": "SUBSCRIPTION-10001",
  "challenge": "one-time-random-value",
  "expiresAt": "2026-11-28T11:10:00Z"
}
```

The subscriber proves receipt through the documented verification
response or authenticated confirmation API. Challenge values must be
cryptographically random, single-use, short-lived, stored hashed where
practical, and excluded from logs. Expired challenges require a new
verification attempt.

Check the destination before every request, not only at registration:
reject loopback, link-local, private, multicast, reserved and metadata
service IP ranges; resolve and validate DNS safely; prevent DNS
rebinding; disallow redirects; restrict ports and schemes; and use
controlled egress. Where private subscriber endpoints are a requirement,
define an explicit allowlisted private-network integration rather than
weakening protections globally.

### 8.8 Get, update, pause or delete subscription

```http
GET    /v1/{tenantId}/subjects/{subjectId}/subscriptions/{subscriptionId}
PATCH  /v1/{tenantId}/subjects/{subjectId}/subscriptions/{subscriptionId}
POST   /v1/{tenantId}/subjects/{subjectId}/subscriptions/{subscriptionId}/pause
POST   /v1/{tenantId}/subjects/{subjectId}/subscriptions/{subscriptionId}/resume
DELETE /v1/{tenantId}/subjects/{subjectId}/subscriptions/{subscriptionId}
```

Updates to the callback URL or subscribed type require revalidation
where they change the delivery destination or ownership scope. A
subscription update must use conditional versioning to avoid lost
updates. Define whether already-queued deliveries are completed or
cancelled when a subscription is paused, changed or deleted.
Rotate the callback opaque token through an authorized update operation;
never expose the existing token in a read response.

### 8.9 Get delivery status

```http
GET /v1/{tenantId}/subjects/{subjectId}/deliveries/{deliveryId}
```

Response: `200 OK`

```json
{
  "deliveryId": "DELIVERY-10001",
  "notificationId": "NOTIFICATION-10001",
  "subscriptionId": "SUBSCRIPTION-10001",
  "status": "RetryScheduled",
  "attemptCount": 1,
  "nextAttemptAt": "2026-11-28T11:01:30Z",
  "lastFailureCategory": "HTTP_503"
}
```

Only authorized tenant operators or the owning subscriber may inspect
delivery details. Do not expose callback credentials or unrestricted
response bodies.

### 8.10 Administrative dead-letter replay

Dead-letter replay should be an authorized operational command, not a
public subscriber endpoint:

```http
POST /internal/v1/{tenantId}/subjects/{subjectId}/deliveries/{deliveryId}/replay
Idempotency-Key: <unique-request-key>
```

Record operator identity, reason, replay generation and outcome. Apply
rate limits and current authorization, retention and endpoint safety
checks before replay.

### 8.11 Token validation

Opaque-token validation is performed against the authorization server's
RFC 7662 endpoint, not by adding an ad hoc public token-validation
endpoint to the Notification API.

Example resource-server request to the trusted issuer:

```http
POST /oauth2/introspect
Authorization: Basic <notification-service-client-credentials>
Content-Type: application/x-www-form-urlencoded

token=<opaque-access-token>&token_type_hint=access_token
```

Example response:

```json
{
  "active": true,
  "scope": "notifications.read notifications.write",
  "client_id": "invoice-service",
  "sub": "service-principal-123",
  "aud": "notification-api",
  "exp": 1795863600,
  "iss": "https://identity.example.com"
}
```

The precise response claims are issuer-specific. Validate `active`,
issuer, audience/resource, expiry and required scopes/claims against
trusted configuration. Protect the introspection endpoint with TLS and
confidential client authentication.

There are two distinct credentials:

- The caller's API access token authenticates requests to the
  Notification Service. It is validated by the gateway or trusted
  issuer, and is never forwarded to a callback.
- `opaqueToken` on a subscription is a bearer credential for that
  subscription's callback endpoint. The Notification Service sends it
  only as `Authorization: Bearer ...` to the verified callback URL.
  The callback resource server validates it with its trusted issuer's
  RFC 7662 introspection endpoint and enforces the expected audience and
  scope. Do not decode it or call an arbitrary introspection URL supplied
  with the subscription.

Treat callback `401`/`403` as an invalid or expired subscription
credential: stop retries, mark the subscription `CredentialInvalid`,
and require an authorized token rotation/reverification. Never log or
return either credential.

------------------------------------------------------------------------

## 9. API Error Handling

Use RFC 9457 Problem Details.

```json
{
  "type": "https://example.com/problems/subscription-not-verified",
  "title": "Subscription endpoint is not verified",
  "status": 409,
  "code": "SUBSCRIPTION_NOT_ACTIVE",
  "detail": "Verify the callback endpoint before activating this subscription.",
  "traceId": "00-abc123-def456-01"
}
```

| HTTP status | Scenario |
|---|---|
| `400` | Invalid request or unsupported filter |
| `401` | Missing, invalid, expired or inactive token |
| `403` | Tenant, scope or policy authorization failure |
| `404` | Resource not found or not visible to caller |
| `409` | Idempotency conflict, unverified subscription or invalid state |
| `410` | Notification or verification challenge expired |
| `413` | Payload exceeds configured limit |
| `422` | Invalid notification type, payload schema or subscription configuration |
| `429` | Rate limit or tenant quota exceeded |
| `500` | Unexpected internal error |
| `503` | Temporary dependency failure |

Do not return successful notification creation if persistence/outbox
commit failed. If the broker is temporarily unavailable after the
database transaction, the outbox publisher must retry; the committed
notification remains pullable.

------------------------------------------------------------------------

## 10. Database Design

### 10.1 Database technology

Use Azure Cosmos DB for NoSQL for notification, subscription, delivery,
verification, idempotency and outbox metadata. Do not store tokens,
callback credentials or unnecessary copies of sensitive business data.

### 10.2 Partitioning and indexing

Partition and index notification/subscription lookups by tenant and
subject. Include notification type in the subscription key/index so a
targeted event resolves the subscription by
`tenantId` + `subjectId` + `type`. Add a shard only where measurements
show that a high-volume subject or tenant would create a hot partition.
Select the final Cosmos key after measuring read/write distribution,
transactional-batch requirements and partition limits.

Subscription lookup by notification type must be supported by a
deliberate index/lookup design. At high subscription counts, use
sharded type indexes or materialized lookup records and fan-out
continuation cursors; do not scan the full tenant collection for every
notification.

The notification/outbox records that must commit atomically must share
the same Cosmos logical partition. If they cannot, use a durable
saga/reconciliation strategy and document the consistency boundary.

### 10.3 Notification document

```json
{
  "id": "NOTIFICATION-10001",
  "docType": "notification",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "notificationId": "NOTIFICATION-10001",
  "origin": "billing-portal",
  "source": "invoice-service",
  "type": "invoice.approved",
  "subject": "Invoice approved",
  "schemaVersion": 1,
  "correlationId": "CORRELATION-10001",
  "eventTimestamp": "2026-11-28T11:00:00Z",
  "payload": {
    "invoiceId": "INV-10001"
  },
  "status": "Available",
  "createdAt": "2026-11-28T11:00:00Z",
  "expiresAt": "2026-12-01T00:00:00Z"
}
```

### 10.4 Subscription document

```json
{
  "id": "SUBSCRIPTION-10001",
  "docType": "subscription",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "subscriptionId": "SUBSCRIPTION-10001",
  "callbackUrl": "https://consumer.example.com/hooks/notifications",
  "type": "invoice.approved",
  "callbackCredentialRef": "CALLBACK-CREDENTIAL-10001",
  "status": "Active",
  "version": 3,
  "verifiedAt": "2026-11-28T10:50:00Z",
  "createdAt": "2026-11-28T10:45:00Z",
  "updatedAt": "2026-11-28T10:50:00Z"
}
```

The opaque bearer token is not stored in this document. Store callback
credentials separately using envelope encryption with a managed key,
and keep only a credential reference here. Never include plaintext
credentials in normal subscription reads, database change-feed payloads,
logs or traces.

### 10.5 Fan-out job document

```json
{
  "id": "DELIVERY-RESOLVE-NOTIFICATION-10001",
  "docType": "deliveryResolution",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "notificationId": "NOTIFICATION-10001",
  "type": "invoice.approved",
  "status": "InProgress",
  "createdAt": "2026-11-28T11:00:00Z",
  "updatedAt": "2026-11-28T11:00:05Z"
}
```

The resolver performs an exact subscription lookup and is idempotent.
This job does not enumerate every subscriber in the tenant.

### 10.6 Delivery document

```json
{
  "id": "DELIVERY-10001",
  "docType": "delivery",
  "tenantId": "TENANT-0001",
  "deliveryId": "DELIVERY-10001",
  "notificationId": "NOTIFICATION-10001",
  "subscriptionId": "SUBSCRIPTION-10001",
  "subscriptionVersion": 3,
  "status": "RetryScheduled",
  "attemptCount": 1,
  "nextAttemptAt": "2026-11-28T11:01:30Z",
  "lastAttemptAt": "2026-11-28T11:00:30Z",
  "lastHttpStatus": 503,
  "lastFailureCategory": "HTTP_503",
  "createdAt": "2026-11-28T11:00:05Z",
  "updatedAt": "2026-11-28T11:00:30Z"
}
```

Do not store complete callback response bodies unless explicitly
required, size-limited, redacted and covered by retention/privacy
policy.

### 10.7 Outbox document

```json
{
  "id": "OUTBOX-10001",
  "docType": "outbox",
  "tenantId": "TENANT-0001",
  "eventId": "EVENT-10001",
  "eventType": "NotificationCreated",
  "notificationId": "NOTIFICATION-10001",
  "occurredAt": "2026-11-28T11:00:00Z",
  "payload": {
    "notificationId": "NOTIFICATION-10001",
    "tenantId": "TENANT-0001",
    "type": "invoice.approved"
  },
  "traceparent": "00-abc123-def456-01",
  "ttl": 604800
}
```

### 10.8 Consistency and idempotency

For each state transition:

1. Read the current document/version.
2. Validate tenant, authorization and allowed state transition.
3. Use ETag/conditional writes.
4. Persist the state change and outbox record atomically where possible.
5. Make the publisher and consumers replay-safe.

Create deterministic delivery IDs from notification ID, subscription
ID and replay generation (or persist a unique mapping) so retries of a
fan-out page do not create duplicate deliveries.

------------------------------------------------------------------------

## 11. Push Delivery and Messaging Architecture

### 11.1 Azure Service Bus topology

Use separate logical queues for fan-out and callback delivery:

```text
Azure Service Bus
├── notification-commands
│   └── resolve-subscription
├── notification-deliveries
│   ├── push-dispatch
│   └── scheduled-retry
└── dead-letter queues
    ├── notification-commands/$DeadLetterQueue
    └── notification-deliveries/$DeadLetterQueue
```

Keep pull retrieval independent of these queues. Use queue sessions or
partition keys only when ordering is a documented requirement; otherwise
prefer parallel delivery and idempotent state transitions.

### 11.2 Transactional outbox

Do not write a notification to Cosmos DB and publish directly to Service
Bus as unrelated operations.

1. Write notification and outbox record in the same transaction.
2. Cosmos change feed detects the outbox record.
3. Publisher sends a message using the outbox event ID as `MessageId`.
4. Publisher tracks progress or safely tolerates duplicate publication.
5. Fan-out worker processes the command idempotently.

Service Bus duplicate detection is helpful but does not replace
consumer-side idempotency or database uniqueness.

### 11.3 Subscription-resolution work envelope

```json
{
  "messageId": "RESOLVE-NOTIFICATION-10001",
  "type": "ResolveSubscription",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "notificationId": "NOTIFICATION-10001",
  "notificationType": "invoice.approved",
  "traceparent": "00-abc123-def456-01"
}
```

Messages carry only routing identifiers, not notification payloads or
callback credentials. Workers retrieve authoritative records from the
database/credential store.

### 11.4 Notification callback envelope

```http
POST <validated-callback-url>
Content-Type: application/json
X-Notification-Delivery-Id: DELIVERY-10001
Authorization: Bearer <subscription-opaque-token>
```

```json
{
  "notificationId": "NOTIFICATION-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "USER-10001",
  "origin": "billing-portal",
  "source": "invoice-service",
  "type": "invoice.approved",
  "subject": "Invoice approved",
  "schemaVersion": 1,
  "correlationId": "CORRELATION-10001",
  "eventTimestamp": "2026-11-28T11:00:00Z",
  "createdAt": "2026-11-28T11:00:00Z",
  "payload": {
    "invoiceId": "INV-10001"
  },
  "delivery": {
    "deliveryId": "DELIVERY-10001",
    "attempt": 1
  }
}
```

The callback carries the same versioned notification envelope as the
pull API; `payload` is specific to the notification `type` and
`schemaVersion`. Delivery-attempt metadata is separate under `delivery`.
Include stable IDs for deduplication. Never include the API caller's
access token. The `Authorization` header contains only the opaque
credential registered for this subscription. Do not copy it into the
JSON envelope, logs, traces or delivery records.

### 11.5 Delivery response contract

Default accepted callback statuses: `200 OK` and `201 Created`.
Optionally configure `202 Accepted` when the subscriber contract
explicitly defines it as durable acceptance. Any other response,
including redirect responses, is not success by default.

Use a bounded request timeout and response-body limit. Do not follow
redirects, because the redirect target may bypass endpoint validation.
Classify errors without storing unrestricted response contents.

------------------------------------------------------------------------

## 12. Background Processing and Orchestration

### 12.1 Worker responsibilities

| Worker | Trigger | Responsibility |
|---|---|---|
| Outbox publisher | Cosmos DB Change Feed | Publish committed fan-out and lifecycle work |
| Fan-out coordinator | Service Bus | Initialize/restart paginated subscription enumeration |
| Fan-out page worker | Service Bus | Match a bounded page and create deterministic delivery records |
| Push dispatcher | Service Bus | Deliver callback and persist attempt outcome |
| Retry scheduler | Scheduled Service Bus / timer | Requeue eligible retries and dead-letter exhausted work |
| Verification worker | Service Bus | Send and evaluate endpoint verification challenge |
| Reconciliation worker | Timer | Repair stale leases, outbox lag and inconsistent delivery state |
| Retention worker | Timer | Expire notifications and purge eligible records |

Use .NET isolated Azure Functions for the initial Azure implementation.

### 12.2 Orchestration choice

Use queue-driven, durable, resumable fan-out jobs with small bounded
units of work. Durable Functions may be considered for long-lived
orchestration with durable cursors/timers, but do not model a million
subscriber fan-out as one orchestration with a million activities.
Persist progress in the database and process pages independently so
workers can restart and scale horizontally.

The producer API returns after durable acceptance; provide progress
through metrics or an authorized status endpoint when producers need
visibility into large fan-out completion.

### 12.3 Retry policy

Initial recommended policy: three total delivery attempts (one initial
attempt plus two retries), with exponential backoff and jitter, for
example approximately 30 seconds and 2 minutes. Make the attempt limit,
timeouts and delays configurable by delivery policy. Honor `Retry-After`
for `429` or `503` only within configured limits.

Retry:

- Connection/time-out failures.
- HTTP `408`, `429` and retryable `5xx`.
- Explicitly classified transient DNS/network failures.

Do not automatically retry:

- Successful accepted response codes.
- Most other `4xx` responses (for example invalid payload or forbidden),
  unless subscriber policy defines a transient meaning.
- Invalid or unsafe callback destinations.

After the maximum attempts, atomically mark the delivery
`DeadLettered`, record safe failure metadata and route the broker
message to its DLQ or complete it after durable database
dead-lettering. The database record is the operational source of truth.

### 12.4 Idempotency and concurrency

Use ETags/leases to prevent concurrent workers from claiming and
finalizing the same delivery incorrectly. Use deterministic delivery
IDs, message deduplication, bounded leases and idempotent attempt
recording. A worker crash after the subscriber processed a request but
before success was persisted can cause redelivery; subscribers must
deduplicate by delivery or notification ID.

------------------------------------------------------------------------

## 13. Performance, Latency, Throughput and Concurrency

These are initial test targets, not provider guarantees.

### 13.1 API latency targets

| Operation | P95 target | P99 target |
|---|---:|---:|
| Create notification | 300 ms | 750 ms |
| Get notification | 150 ms | 400 ms |
| List notifications | 300 ms | 750 ms |
| Create/update subscription | 400 ms | 900 ms |
| Read delivery status | 200 ms | 500 ms |

Targets exclude asynchronous fan-out and callback completion.

### 13.2 Processing targets

| Operation | Initial target |
|---|---|
| Outbox-to-broker publication | P95 under 5 seconds |
| Start fan-out after acceptance | P95 under 10 seconds |
| Push dispatch under normal load | P95 under 30 seconds after delivery work is queued |
| One million matching subscriptions | Capacity and completion objective to be set by load testing |
| Retry schedule accuracy | Within configured delay tolerance |

One-million-subscriber delivery is a throughput/capacity objective, not
a synchronous latency guarantee. Establish target completion time,
callback rate and resource envelope through representative tests.

### 13.3 Initial capacity planning

Load test with realistic tenant skew, subscription counts, callback
latency/error distributions and notification payload sizes. Measure:

- Notifications and subscriptions created per second.
- Fan-out pages and delivery records written per second.
- Outbound callback concurrency and connections per host.
- Queue depth, oldest-message age and retry amplification.
- Database RU/s, hot partitions, throttling and index cost.
- Per-tenant fairness and noisy-neighbor impact.

Do not set a fixed RU/s, queue partition count or callback concurrency
without measurement.

### 13.4 Backpressure and fairness

Bound concurrent callbacks globally and per destination host. Apply
tenant quotas, rate limits and queue scheduling so one tenant or
unresponsive subscriber cannot consume all worker capacity. Pause or
defer fan-out when queue age or downstream failure rates exceed
configured thresholds. Never create unbounded in-memory work.

------------------------------------------------------------------------

## 14. Reliability and Failure Handling

### 14.1 Dead-letter records

Persist at minimum:

- Delivery ID, notification ID, tenant ID and subscription ID.
- Failure category, final HTTP status if available and attempt count.
- First/last attempt timestamps and next-attempt/terminal timestamps.
- Trace/correlation ID and subscription version.
- Safe, bounded diagnostic detail.

Do not store tokens, callback secrets, full sensitive payloads or
unbounded response bodies. Alert on DLQ volume, age and tenant
distribution. Provide controlled replay with authorization and audit.

### 14.2 Failure scenarios

| Failure | Required behavior |
|---|---|
| Database write fails | Return failure; do not report notification accepted |
| Broker unavailable after commit | Outbox retries; notification remains pullable |
| Fan-out worker crashes | Resume from persisted cursor; deterministic IDs prevent duplicates |
| Callback times out | Persist attempt and schedule bounded retry |
| Callback returns non-accepted status | Classify and retry or dead-letter by policy |
| Subscriber is slow/unavailable | Apply per-host limits and queue backpressure |
| Token introspection unavailable | Fail closed for protected requests; return dependency error where appropriate |
| Subscription changes during fan-out | Apply recorded snapshot/version semantics |
| Worker crashes after callback success | Possible redelivery; subscriber deduplicates stable ID |
| Retry budget exhausted | Persist DB dead-letter and maintain broker DLQ visibility |

### 14.3 Reconciliation

A scheduled process must identify and repair:

- Outbox records not published within the expected lag.
- Fan-out jobs with stale leases or cursors.
- Delivery records stuck in `InProgress`.
- Queue messages with no corresponding delivery record.
- Pending/retry records whose scheduled messages were lost or expired.
- Database dead-letter records not reflected in operational monitoring.

------------------------------------------------------------------------

## 15. Security and Compliance

### 15.1 Opaque token validation flow

1. A trusted identity provider issues an opaque access token to the
   caller.
2. The API Gateway or Notification API submits the token to the
   issuer's RFC 7662 introspection endpoint over TLS.
3. The introspection client authenticates as a confidential service
   using managed credentials or another approved mechanism.
4. The service requires `active: true` and validates issuer,
   audience/resource, expiry, scope and tenant/subject authorization.
5. The service uses the verified identity context for authorization and
   audit; it never exposes the bearer token downstream.

If the API Gateway is the validation point, the backend must accept
identity headers only from the trusted gateway over authenticated
private connectivity and must prevent direct untrusted access. Do not
accept caller-supplied identity headers.

Cache introspection only within a short configured TTL and account for
token revocation. Protect introspection credentials, limit cache keys
and never log tokens. Decide explicitly whether issuer outage denies all
protected access (recommended fail-closed behavior) or permits a
strictly bounded cached result.

### 15.2 Callback endpoint safety

Push callbacks create outbound requests and therefore require SSRF
protections:

- HTTPS only; validate certificate and hostname.
- Deny loopback, private, link-local, multicast, reserved and cloud
  metadata addresses by default.
- Resolve and validate DNS at registration and delivery; defend against
  DNS rebinding and resolution changes.
- Restrict ports, response size, request duration and redirect behavior.
- Do not follow redirects.
- Use controlled egress/network policies and destination allowlists
  where available.
- Revalidate destination safety before sending every request.
- Prevent callback URLs from containing credentials or fragments.

### 15.3 Data protection and logging

Never log:

- Authorization headers or opaque access tokens.
- Introspection client secrets or callback signing secrets.
- Full notification content when it may contain personal or sensitive
  data.
- Unbounded callback response bodies.

Encrypt data in transit and at rest. Apply retention, access control,
redaction and audit policies. Avoid tenant/user IDs as metric labels;
use protected logs/traces only when operationally necessary.

------------------------------------------------------------------------

## 16. OpenTelemetry and Distributed Tracing

### 16.1 Trace propagation

Propagate W3C `traceparent`/`tracestate` through producer API, database
outbox, Service Bus, fan-out, delivery attempts and token introspection.
Use a trace link from asynchronous worker spans to the originating
request where appropriate. Do not forward trace baggage containing
sensitive data to subscriber callbacks.

### 16.2 Activity sources

```text
Platform.Notification.Api
Platform.Notification.Application
Platform.Notification.Infrastructure
Platform.Notification.Fanout
Platform.Notification.Delivery
```

### 16.3 Metrics

| Metric | Purpose |
|---|---|
| `notification_api_request_duration` | API latency |
| `notification_created_total` | Creation volume |
| `notification_pull_total` | Pull volume |
| `notification_subscription_active` | Active subscription count |
| `notification_fanout_jobs` | Fan-out workload |
| `notification_fanout_subscriptions_total` | Matched/submitted count |
| `notification_fanout_duration` | Fan-out completion time |
| `notification_delivery_attempts_total` | Callback attempt volume |
| `notification_delivery_success_total` | Successful delivery volume |
| `notification_delivery_failure_total` | Failure categories |
| `notification_queue_depth` | Pending work |
| `notification_oldest_message_age` | Processing delay |
| `notification_outbox_lag` | Outbox publication delay |
| `notification_dlq_messages` | Dead-letter volume |
| `notification_token_introspection_duration` | Issuer validation latency |
| `notification_token_introspection_failure_total` | Issuer errors |

Do not use tenant, subscription or notification IDs as metric
dimensions because of cardinality. Use appropriately protected
structured logs and traces.

------------------------------------------------------------------------

## 17. Deployment and Infrastructure

### 17.1 Hosting

**Notification API:** Stateless ASP.NET Core Minimal API hosted on Azure
Container Apps or Azure App Service according to platform standards.

**Background processing:** Azure Functions using the .NET isolated
worker model, independently scaled by queue depth and processing
latency.

### 17.2 Initial Azure infrastructure

```text
Resource Group
├── Notification API
├── Azure Functions App
├── Azure Cosmos DB
│   ├── Notification/subscription/delivery containers
│   └── Change-feed lease container
├── Azure Service Bus
│   ├── Fan-out commands
│   ├── Push delivery queue
│   └── Dead-letter queues
├── Key Vault / managed identity
├── API Gateway
├── Identity Provider (RFC 7662 introspection)
└── OpenTelemetry exporter / observability backend
```

Use separate workload identities for API, outbox publisher and delivery
workers. Grant least-privilege access. Restrict outbound network access
from push workers to approved public destinations or explicitly
configured private destinations.

------------------------------------------------------------------------

## 18. Cost Optimization

1. Keep the default pull path simple and avoid callback work when it is
   not requested.
2. Use asynchronous fan-out with bounded batches and autoscaling.
3. Apply retention and TTL policies appropriate to audit requirements.
4. Keep notification payloads small and avoid duplicate copies in queue
   messages.
5. Batch database writes where transaction/consistency requirements
   permit.
6. Limit retry amplification and circuit-break persistently failing
   endpoints.
7. Measure Cosmos indexing, RU consumption, Service Bus operations and
   outbound network costs at realistic fan-out scale.

------------------------------------------------------------------------

## 19. Key Architectural Decisions

| Decision | Recommendation | Reason |
|---|---|---|
| Default consumption | Pull API | Durable, independently retrievable notifications |
| Optional consumption | Validated HTTPS subscriber callback | Near-real-time application delivery without coupling producer |
| Email/SMS | Caller-owned provider integration | Keeps channel/provider responsibilities with the calling API |
| Fan-out | Asynchronous, paged and resumable | Supports very large subscriber counts |
| Persistence | Cosmos DB for NoSQL | Scalable notification/subscription metadata |
| Messaging | Azure Service Bus | Durable commands, scheduled retries and DLQs |
| Event consistency | Transactional outbox | Avoid losing work after committed DB write |
| Delivery guarantee | At least once | Realistic across independent systems |
| Callback success | `200`/`201` by default; optional policy for `202` | Explicit contract and acceptance semantics |
| Retry | Three total attempts initially, bounded backoff/jitter | Transient recovery without unbounded load |
| Dead-letter | Database delivery record plus broker DLQ | Durable status and operational recovery |
| Endpoint ownership | One-time challenge before activation | Prevent sending to unverified endpoints |
| Endpoint security | SSRF-safe egress and revalidation | Protect service and platform network |
| Opaque tokens | OAuth 2.0 RFC 7662 introspection | Standard validation for non-self-describing tokens |
| Token issuer | Existing identity provider | Notification Service is not an authorization server |
| Orchestration | Durable page/chunk jobs | Restartability and controlled large-scale fan-out |
| Observability | OpenTelemetry | Trace and monitor end-to-end processing |

------------------------------------------------------------------------

## 20. Implementation Phases

### Phase 1: Durable pull notifications

- Notification API and tenant authorization.
- Cosmos DB notification repository and idempotency.
- Create, point-read and paginated list endpoints.
- Retention and basic audit.
- API Gateway identity integration and opaque-token validation
  responsibility confirmed.
- OpenTelemetry.

### Phase 2: Subscription management and verification

- Subscription create/update/pause/delete APIs.
- HTTPS callback verification challenge.
- SSRF-safe outbound networking.
- Subscription indexing and versioning.
- Callback authentication contract, if required.

### Phase 3: Push fan-out and delivery

- Transactional outbox and Service Bus topology.
- Resumable paginated fan-out orchestration.
- Deterministic delivery IDs and idempotent workers.
- Push dispatcher, status tracking and bounded retries.
- Database dead-letter records and broker DLQ monitoring/replay.

### Phase 4: Scale and production hardening

- Representative large-fan-out load and failure testing.
- Queue backpressure, tenant fairness and rate limits.
- Stuck-work reconciliation and DLQ operations.
- Disaster recovery, retention and privacy review.
- Token issuer outage/revocation tests.
- Callback SSRF, DNS rebinding and redirect security testing.

------------------------------------------------------------------------

## 21. Outstanding Design Decisions

| Topic | Proposed direction |
|---|---|
| Pull read-state tracking | Out of scope initially; add separately by authenticated consumer if required |
| Notification retention | Configurable by tenant/business policy and compliance |
| Payload size/schema | Strict size cap and versioned type schemas |
| Push response success | `200`/`201`; allow `202` only by explicit subscriber contract |
| Retry attempts | Three total initially; tune using measured behavior |
| Retry delays | Exponential backoff with jitter and bounded `Retry-After` |
| Verification completion protocol | Response challenge or authenticated confirmation endpoint |
| Callback authentication | Signing secret or mTLS if required; never caller's API token |
| Subscription change during fan-out | Snapshot/version semantics plus cancellation policy |
| Delivery ordering | No global ordering; define per-subscription/type needs separately |
| Large fan-out completion SLO | Set from expected volume and callback capacity tests |
| Partition/index strategy | Validate with tenant skew and million-subscription test |
| Token introspection owner | Prefer API Gateway; otherwise trusted issuer via RFC 7662 |
| Introspection cache TTL | Short, issuer/revocation-aware policy |
| Issuer outage behavior | Fail closed for protected operations |
| Private callback destinations | Explicit allowlist and private-network design only |

------------------------------------------------------------------------

## 22. Final Architecture Recommendation

Implement the Centralized Notification Service as a platform
microservice with a stateless API, durable in-app notification storage
and independently scalable background processing. It is the central
store and retrieval service for application notifications, not a
general-purpose email or SMS sender.

Persist every notification before returning success. Make pull APIs the
default retrieval mechanism, with tenant-authorized point reads and
bounded cursor pagination. Push is opt-in and based on verified,
versioned subscriptions. A notification's pull availability must never
depend on callback success.

For subscribed endpoint delivery, use an outbox to enqueue fan-out and
process matching subscriptions in bounded, restartable pages. Do not
synchronously fan out from the request or create an unbounded workflow for a million or
more subscribers. Use deterministic delivery IDs, bounded concurrency,
tenant fairness, explicit response contracts, and a bounded retry
policy. Treat `200` and `201` as success by default; after retries are
exhausted, persist the delivery as dead-lettered in the database and
maintain broker DLQ visibility for controlled operations and replay.

The caller/producing API remains responsible for email and SMS: it
decides whether those channels are needed and sends them through its own
provider integrations. It can separately create the in-app notification
here so all applications use one durable notification store.

Validate subscriber endpoints before activation and protect all
outbound requests against SSRF, redirects and DNS changes. Validate
opaque API access tokens through the platform gateway or the trusted
authorization server's RFC 7662 introspection endpoint. The Notification
Service must not issue tokens or invent a token-validation protocol.

For the initial implementation, use ASP.NET Core, Cosmos DB, Azure
Service Bus, Azure Functions and OpenTelemetry. Establish the
partition/index plan, large-fan-out completion objective, notification
retention and token-introspection ownership through load tests and
platform policy before production rollout.
