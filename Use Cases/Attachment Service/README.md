# Centralized Attachment Service

## High-Level System Design

  -----------------------------------------------------------------------
  Attribute                           Value
  ----------------------------------- -----------------------------------
  Document type                       Solution Architecture / High-Level
                                      Design

  Version                             1.1

  API runtime                         ASP.NET Core Minimal API, .NET 11

  Background processing               Azure Functions, .NET isolated
                                      worker

  Messaging                           Azure Service Bus

  Metadata store                      Azure Cosmos DB for NoSQL

  Object storage                      Azure Blob Storage initially; AWS
                                      S3 through an abstraction

  Observability                       OpenTelemetry

  Architecture                        Multi-tenant, event-driven
                                      microservice
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 1. Executive Summary

The Centralized Attachment Service is a shared platform capability for
managing file attachments across multiple microservices.

Instead of each microservice implementing its own upload, download,
storage, scanning, retention and lifecycle mechanisms, consuming
services use a common attachment API and store only attachment
references in their business records.

The service manages attachment metadata and lifecycle. File content is
stored in an object storage provider such as Azure Blob Storage or AWS
S3.

The default transfer model is direct-to-storage using short-lived,
object-specific signed URLs. The service also supports optional API-side
streaming for consumers that cannot access the storage endpoint
directly.

### 1.1 Business objectives

-   Centralize attachment registration, upload, download, scanning and
    lifecycle management.
-   Allow multiple microservices to reference the same attachment
    without uploading duplicate copies.
-   Reduce duplicated development, storage integration and operational
    effort.
-   Avoid routing large file payloads through the API by default.
-   Standardize malware scanning, file validation, retention and audit
    behavior.
-   Support multiple cloud storage providers without coupling business
    logic to a provider SDK.
-   Provide reliable asynchronous processing and lifecycle events.

### 1.2 Architectural principles

1.  **One attachment, multiple consumers:** A single attachment can be
    referenced by multiple microservices.
2.  **Tenant isolation:** Every attachment belongs to a tenant.
3.  **Subject-based grouping:** Attachments are grouped by a business
    subject, not by a user ID.
4.  **M2M communication:** Microservices communicate with the service
    using machine-to-machine identity.
5.  **Separate control and data planes:** The API manages metadata and
    permissions; object storage handles file bytes.
6.  **Direct transfer by default:** Uploads and downloads use
    short-lived signed URLs unless API streaming is specifically
    required.
7.  **Asynchronous processing:** Scanning, archive, restore and physical
    deletion are background operations.
8.  **Reliable events:** Metadata changes and outbox records are
    committed atomically.
9.  **Idempotent operations:** Retries must not create duplicate
    attachments or conflicting state transitions.
10. **Provider independence:** Business operations must not depend on
    Azure Blob or S3-specific types.

------------------------------------------------------------------------

## 2. Scope

### 2.1 In scope

-   Attachment registration and metadata management.
-   Upload-session creation and renewal.
-   Direct upload using SAS or presigned URLs.
-   Optional API-side upload streaming.
-   Upload completion and integrity verification.
-   Malware scanning and file validation.
-   Read-only download URL generation.
-   Optional API-side download streaming.
-   Attachment archiving, restoration, deletion and expiration.
-   Attachment lifecycle events.
-   Tenant and subject-based organization.
-   Cross-microservice attachment references.
-   OpenTelemetry distributed tracing, metrics and structured logging.

### 2.2 Out of scope

  -----------------------------------------------------------------------
  Capability                          Responsibility
  ----------------------------------- -----------------------------------
  User authentication                 Centralized Identity Provider

  M2M authentication                  Centralized Identity Provider

  Initial authentication and          API Gateway
  authorization

  Additional subject-level            IDP Policy Check API, when required
  authorization

  User management                     Identity Service

  Business ownership of an attachment Consuming microservice

  Business-specific retention policy  Platform/business policy
  definition                          configuration

  Physical file storage               Configured object storage provider
  -----------------------------------------------------------------------

The Attachment Service does not implement its own authentication server.
It must rely on verified identity context from the API Gateway or
validate the forwarded token according to the platform's trust model. It
must not trust `tenantId`, `subjectId` or `sourceService` solely because
a caller supplied those values in a request body.

The calling M2M client identity should be used to derive or validate
`sourceService`. Subject-level policy checks can use the authenticated
client/token subject and requested business subject.

------------------------------------------------------------------------

## 3. Core Domain Concepts

### 3.1 Tenant

A tenant is the customer or organizational boundary to which an
attachment belongs. Every attachment must have a `tenantId`. Attachments
must never be accessible across tenants.

### 3.2 Subject

A subject is the business entity with which an attachment is associated.
Examples include:

-   Employee
-   Invoice
-   Customer
-   Case
-   Purchase order
-   Application
-   Contract

A subject is not necessarily a user. Multiple attachments can be grouped
under the same subject.

For tenant-level attachments that do not belong to a specific business
entity, use a documented reserved subject identifier such as
`__tenant__`.

### 3.3 Source service

`sourceService` identifies the microservice that initially registered
the attachment. Examples include `employee-service`, `invoice-service`
and `document-service`.

Derive this value from trusted M2M client identity or a controlled
client-to-service mapping. Do not treat a caller-provided string as
trusted identity.

### 3.4 Attachment reference

The `attachmentId` is the stable identifier returned when an attachment
is registered. Consuming microservices persist this reference in their
own business records. The actual file and its metadata remain managed by
the Attachment Service.

An attachment can be shared by multiple authorized services. Sharing a
reference does not bypass tenant, subject or policy checks.

### 3.5 Upload session

An upload session represents one temporary opportunity to upload content
for an attachment. It has its own identifier, object key, expiration and
status.

An attachment can have multiple upload sessions over time, but only one
session is active at a time. Each new session receives a new, unique
object key. A signed URL is a temporary bearer credential; it is not the
attachment itself and must never be stored as permanent attachment
metadata.

------------------------------------------------------------------------

## 4. High-Level Architecture

The service has two logical planes:

-   **Control plane:** Attachment API, metadata, upload sessions,
    lifecycle state, signed URL generation and event publication.
-   **Data plane:** Direct file transfer between the consuming service
    and object storage. API-side streaming is an optional alternative.

### 4.1 Main components

  -----------------------------------------------------------------------
  Component               Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Attachment API          ASP.NET Core Minimal    Metadata, upload
                          API                     sessions, signed URL
                                                  generation and
                                                  lifecycle APIs

  Metadata repository     Azure Cosmos DB for     Attachment,
                          NoSQL                   upload-session,
                                                  operation and outbox
                                                  documents

  Messaging               Azure Service Bus       Commands and
                                                  integration events

  Background processing   Azure Functions         Scanning, archive,
                          isolated worker         restore, delete and
                                                  reconciliation

  Object storage          Azure Blob Storage /    Actual file content
                          AWS S3

  Malware scanner         Pluggable scanning      Malware and content
                          engine                  validation

  Observability           OpenTelemetry           Distributed traces,
                                                  metrics and logs

  API Gateway             Existing platform       M2M authentication and
                          component               initial authorization

  IDP Policy API          Existing platform       Additional
                          component               subject-level policy
                                                  checks
  -----------------------------------------------------------------------

### 4.2 Provider selection

Azure Blob Storage is the initial implementation target. AWS S3 can be
added through another provider implementation.

A tenant or platform storage policy can select the provider for new
attachments. The selected provider and storage location must be
persisted with the attachment so that future operations continue to use
the correct provider even if the default configuration changes.

------------------------------------------------------------------------

## 5. Attachment and Upload-Session Lifecycles

Attachment lifecycle and upload-session lifecycle are separate state
machines. A signed URL can expire while the attachment remains valid and
awaiting upload.

### 5.1 Attachment lifecycle status

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  `AwaitingUpload`                    Metadata exists and content has not
                                      been accepted

  `UploadedPendingScan`               Upload is confirmed and awaiting
                                      scanning

  `Scanning`                          Malware/content scanning is in
                                      progress

  `Available`                         Scan passed and file can be
                                      downloaded

  `Rejected`                          Malicious or prohibited content
                                      detected

  `ScanFailed`                        Scanning could not complete

  `Archiving`                         Storage-tier transition is in
                                      progress

  `Archived`                          Content is in an offline archive
                                      tier

  `Restoring`                         Archived content is being restored

  `Deleting`                          Physical deletion is in progress

  `Deleted`                           Content has been deleted

  `Expired`                           Attachment upload window expired
                                      without a completed upload
  -----------------------------------------------------------------------

### 5.2 Upload-session status

  Status         Meaning
  -------------- ---------------------------------------
  `Pending`      Session can accept an upload
  `Completed`    Upload has been verified and accepted
  `Expired`      Session expiration time passed
  `Superseded`   A newer session replaced this session
  `Aborted`      Session was explicitly abandoned

The attachment status must not be changed to `Expired` merely because a
signed URL expired. The attachment upload window and the individual
signed URL lifetime are separate policy values.

### 5.3 Lifecycle rules

-   Only clean, available attachments can be downloaded.
-   A failed or unknown scan result must fail closed; the file remains
    unavailable.
-   Cool-tier content remains online, subject to provider behavior.
-   Archive-tier content requires restoration before download.
-   An attachment with an active or completed upload must not be
    overwritten through a new upload session.
-   Content replacement should create a new attachment or an explicitly
    versioned attachment revision, not silently replace an immutable
    object.

------------------------------------------------------------------------

## 6. Functional Requirements

### FR-01: Create attachment

The service must register attachment metadata, generate a stable
attachment ID, create an upload session and return a temporary upload
URL. It must not store file bytes in Cosmos DB or proxy the file during
this operation.

### FR-02: Direct upload

The consuming service uploads directly to object storage using the
returned URL. The object must be written to quarantine storage. The URL
must be restricted to one object and the minimum required operation, use
HTTPS and have a short expiry.

### FR-03: API-side streaming upload

The service may provide an API streaming endpoint for consumers that
cannot reach the storage endpoint or have a justified need for
API-mediated transfer.

The API must stream the request body to object storage without buffering
the entire file in memory. After storage confirms the upload, the API
verifies object properties and initiates scanning.

Direct-to-storage remains the default because API streaming consumes API
network bandwidth, compute and connection capacity.

### FR-04: Upload completion

For direct uploads, the consumer calls the completion endpoint. The
service inspects the object directly and verifies:

-   Object existence.
-   Actual content length.
-   Expected checksum, when supplied.
-   Upload-session identity and object key.
-   Object version or ETag where supported.

The service then changes the attachment state to `UploadedPendingScan`
and creates a scan command through the outbox.

For API-side streaming, the service can perform the completion
transition internally after the storage upload succeeds. A separate
completion request is not required for that mode.

### FR-05: Upload-session renewal

The service must allow the consumer to renew or replace an expired
upload session while the attachment remains eligible for upload.

The renewal operation must first inspect the current session and storage
object. It must not blindly issue a new URL if the original upload may
already have succeeded.

Expected behavior:

  -----------------------------------------------------------------------
  Situation                           Required behavior
  ----------------------------------- -----------------------------------
  No object exists and session is     Create a new session and new object
  pending/expired                     key; return a new URL

  Object exists and matches expected  Finalize the upload and queue
  upload                              scanning; do not create another
                                      session

  Multipart upload is incomplete      Resume if supported by the selected
                                      provider and implementation;
                                      otherwise abort/clean up and create
                                      a new session

  Upload is already completed or      Do not issue another upload URL;
  scanning has started                return current state or
                                      `409 Conflict`

  Attachment is available, rejected,  Reject renewal; require a new
  deleting, deleted or expired by     attachment or an explicitly
  policy                              supported revision workflow
  -----------------------------------------------------------------------

A new session must use a new object key. This prevents an old
still-valid URL from overwriting the new session's object. The previous
session becomes `Superseded`. Old objects and incomplete multipart
uploads must be cleaned up asynchronously.

### FR-06: Metadata retrieval

The service must return attachment metadata, lifecycle state, scan
result and storage tier without exposing credentials or sensitive
internal storage paths.

### FR-07: Read-only download URL

The default download API must return a JSON response containing a
short-lived, read-only URL. It must not return the file bytes and should
not redirect by default.

The generated URL must allow only the `GET` operation on the specific
object. It must not permit upload, overwrite, delete, list or access to
other objects.

The URL is generated only when the attachment is available and online.
The service must not persist the signed URL in Cosmos DB or write it to
logs, traces or events.

Issuing a URL is not proof that the file was actually downloaded. Record
`DownloadUrlIssued` separately from any provider-level successful
object-read audit event.

### FR-08: API-side streaming download

An optional endpoint may stream the file through the Attachment API for
consumers that cannot access object storage directly. It must stream
from the provider to the HTTP response without buffering the entire
object in memory.

This is an exception path, not the default. It increases API bandwidth
and resource consumption.

### FR-09: File scanning

The service must validate file signatures, actual content type,
configured file size, allowed formats, malware and archive/decompression
risks.

Only a successful clean scan allows promotion to clean storage and
transition to `Available`. Malware or prohibited content must remain
quarantined or be deleted according to policy. A scanner outage or
indeterminate result must not make the file downloadable.

### FR-10: Archive and restore

The service must support asynchronous transitions to Cool or Archive
tiers and restoration from Archive. Storage tier and attachment
lifecycle status must be represented separately.

### FR-11: Delete and expire

Deletion is a logical state transition followed by asynchronous physical
deletion. Retain a tombstone for the configured audit period. Incomplete
upload sessions and abandoned objects must be expired and cleaned up.

### FR-12: Lifecycle events

The service publishes events for relevant lifecycle transitions,
including:

-   `AttachmentCreated`
-   `AttachmentUploadSessionCreated`
-   `AttachmentUploadSessionRenewed`
-   `AttachmentUploadCompleted`
-   `AttachmentScanStarted`
-   `AttachmentAvailable`
-   `AttachmentRejected`
-   `AttachmentScanFailed`
-   `AttachmentDownloadUrlIssued`
-   `AttachmentArchived`
-   `AttachmentRestoreRequested`
-   `AttachmentRestored`
-   `AttachmentDeleteRequested`
-   `AttachmentDeleted`
-   `AttachmentUploadExpired`

Events must not contain file bytes, signed URLs, access tokens or
unnecessary personal information.

------------------------------------------------------------------------

## 7. Non-Functional Requirements

### 7.1 Scalability

-   API instances must be stateless and horizontally scalable.
-   Background workers must scale independently from the API.
-   File transfer capacity must be provided primarily by object storage.
-   Cosmos DB throughput must be based on measured request and query
    patterns.
-   Service Bus must absorb temporary background-processing spikes.

### 7.2 Availability

Initial target: 99.9% monthly availability for the
metadata/control-plane API, subject to the selected hosting and
dependency configuration.

### 7.3 Reliability

-   Use a transactional outbox for database-to-message publication.
-   Assume at-least-once message delivery.
-   Make handlers idempotent.
-   Use bounded retries with exponential backoff and jitter.
-   Use dead-letter queues for poison messages.
-   Reconcile incomplete uploads and inconsistent storage state.
-   Use ETags or equivalent conditional writes for concurrent metadata
    updates.

### 7.4 Data integrity

Use SHA-256 for content integrity where practical. Verify the uploaded
object using provider-side properties and, where necessary, a trusted
checksum calculation. Do not treat client-supplied file size or checksum
as proof of successful storage.

### 7.5 Security

-   Use managed/workload identities for service-to-service dependency
    access.
-   Use short-lived, object-specific signed URLs.
-   Never persist signed URL credentials.
-   Keep new uploads in quarantine until clean.
-   Apply least-privilege permissions.
-   Enforce tenant and subject boundaries.
-   Avoid logging authorization headers, tokens, signed URLs and file
    content.

### 7.6 Maintainability

Business/application logic must depend on a storage abstraction, not
provider SDK types. Provider-specific behavior such as multipart upload,
tier changes, restoration and object versioning must be encapsulated
behind provider implementations.

### 7.7 Observability

Use W3C Trace Context and OpenTelemetry across HTTP, Cosmos DB, Service
Bus, Azure Functions, storage and scanning operations.

------------------------------------------------------------------------

## 8. API Specification

### 8.1 Conventions

Base URL:

``` text
https://attachment.example.com/v1
```

Resource pattern:

``` text
/{tenantId}/subjects/{subjectId}/attachments
```

The subject is included in the path to align resource addressing with
the hierarchical Cosmos partition key and avoid unnecessary
cross-partition lookups.

Use JSON request/response bodies, UTC ISO-8601 timestamps, standard HTTP
status codes and RFC 9457 Problem Details for errors.

Use `Idempotency-Key` for operations that create resources or initiate
state changes. Use ETags/conditional updates for concurrent state
changes where appropriate.

### 8.2 Create attachment

``` http
POST /v1/{tenantId}/subjects/{subjectId}/attachments
```

Request:

``` json
{
  "fileName": "employee-document.pdf",
  "contentType": "application/pdf",
  "sizeBytes": 204800,
  "checksum": {
    "algorithm": "SHA256",
    "value": "expected-checksum"
  },
  "category": "employee-document",
  "retentionPolicy": "standard"
}
```

The source service and authenticated actor must be derived from trusted
identity context.

Response: `201 Created`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "status": "AwaitingUpload",
  "fileName": "employee-document.pdf",
  "uploadSession": {
    "uploadSessionId": "UPLOAD-10001",
    "status": "Pending",
    "method": "PUT",
    "url": "https://storage-provider/temporary-upload-url",
    "expiresAt": "2026-11-21T14:30:00Z",
    "maxBytes": 104857600
  }
}
```

The maximum size shown is an example policy value. Enforce the limit
using provider-supported upload constraints where possible and verify
the actual object size after upload.

### 8.3 Renew or replace upload session

Use **PUT** because the caller is setting/replacing the current
upload-session resource for an existing attachment. Repeating the
request should be safe when the same idempotency key is used.

``` http
PUT /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/upload-session
Idempotency-Key: <unique-request-key>
```

Request:

``` json
{
  "expectedSessionId": "UPLOAD-10001"
}
```

The service must:

1.  Read attachment and current session state.
2.  Verify that the attachment is still eligible for upload.
3.  Inspect storage for the current session's object.
4.  If a complete matching object exists, finalize it and queue scanning
    instead of issuing a new URL.
5.  If no complete object exists, supersede the old session and create a
    new session with a new object key.
6.  Return a new short-lived upload URL.

Response when a new session is issued: `200 OK`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "AwaitingUpload",
  "uploadSession": {
    "uploadSessionId": "UPLOAD-10002",
    "status": "Pending",
    "method": "PUT",
    "url": "https://storage-provider/new-temporary-upload-url",
    "expiresAt": "2026-11-21T15:00:00Z"
  }
}
```

If the object was already uploaded successfully, return the current
attachment state instead:

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "UploadedPendingScan",
  "message": "The existing upload was verified and scanning has been queued."
}
```

If upload has already completed or scanning is in progress, do not
generate a new upload URL. Return `409 Conflict` when the requested
operation cannot be applied.

Use a stable idempotency result for retries. If the client loses the
renewal response, retrying with the same key must not create a chain of
new sessions.

### 8.4 Complete direct upload

``` http
POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/complete
```

Request:

``` json
{
  "uploadSessionId": "UPLOAD-10002",
  "checksum": {
    "algorithm": "SHA256",
    "value": "uploaded-file-checksum"
  }
}
```

Response: `202 Accepted`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "UploadedPendingScan",
  "message": "Upload verified. File scanning has been queued."
}
```

Repeated completion requests must be idempotent. The service must
inspect storage and must not rely solely on the request body.

### 8.5 Get attachment metadata

``` http
GET /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}
```

Response: `200 OK`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "fileName": "employee-document.pdf",
  "contentType": "application/pdf",
  "sizeBytes": 204800,
  "sourceService": "employee-service",
  "status": "Available",
  "scanStatus": "Clean",
  "storageTier": "Hot",
  "createdAt": "2026-11-21T14:00:00Z"
}
```

Do not expose credentials or sensitive internal storage paths.

### 8.6 Get read-only download URL

``` http
GET /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/file
```

This endpoint returns a JSON response containing a short-lived,
**GET-only** URL. It does not return the file bytes and does not
redirect by default.

Response: `200 OK`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "fileName": "employee-document.pdf",
  "contentType": "application/pdf",
  "sizeBytes": 204800,
  "download": {
    "method": "GET",
    "url": "https://storage-provider/temporary-read-only-url",
    "expiresAt": "2026-11-21T15:05:00Z"
  }
}
```

The signed URL must grant only read access to the specific object. It
must not grant upload, overwrite, delete, list or access to other
objects.

Recommended initial URL validity: 2--5 minutes, configurable by policy.
The URL is a bearer credential and must not be logged, persisted or
published in events.

Conditions:

-   Only clean and `Available` files are downloadable.
-   Online Cool-tier files can be downloadable according to provider
    behavior.
-   Archived files must be restored before a download URL is issued.
-   Deleted, rejected, pending-scan and expired attachments cannot be
    downloaded.

### 8.7 Optional API-side streaming upload

``` http
PUT /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/content
Content-Type: application/pdf
Content-Length: 204800
```

The request body is the binary file stream.

The API streams directly to quarantine storage without buffering the
entire file. On successful storage completion, it verifies object
properties, updates metadata and queues scanning. This mode does not
require a separate completion request.

### 8.8 Optional API-side streaming download

``` http
GET /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/content
```

The API streams the object to the HTTP response. It must not buffer the
entire file. This is an optional exception path; the normal `/file`
endpoint returns a read-only signed URL in JSON.

### 8.9 Scan attachment

``` http
POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/scan
```

Response: `202 Accepted`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Scanning",
  "message": "Scanning request accepted."
}
```

Only authorized re-scan requests should be accepted. Prevent conflicting
scans for the same object version.

### 8.10 Archive attachment

``` http
POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/archive
```

Request:

``` json
{
  "targetTier": "Cool"
}
```

Supported target values depend on provider capability, initially `Cool`
and `Archive`.

Response: `202 Accepted`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "operationStatus": "InProgress",
  "currentTier": "Hot",
  "targetTier": "Cool"
}
```

### 8.11 Restore attachment

``` http
POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/restore
```

Response: `202 Accepted`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Restoring",
  "message": "Restoration has been queued."
}
```

### 8.12 Delete attachment

``` http
DELETE /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}
```

Response: `202 Accepted`

``` json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Deleting"
}
```

Physical deletion is asynchronous.

### 8.13 Events endpoint

Do not expose a public `POST /attachments/events` endpoint for consumers
to submit lifecycle events. Lifecycle events must be generated by the
Attachment Service from its own committed state transitions and
published through Service Bus. An audit-history read API can be
introduced separately if required.

------------------------------------------------------------------------

## 9. API Error Handling

Use RFC 9457 Problem Details.

Example:

``` json
{
  "type": "https://example.com/problems/attachment-not-available",
  "title": "Attachment is not available",
  "status": 409,
  "code": "ATTACHMENT_NOT_READY",
  "detail": "The attachment has not completed security scanning.",
  "traceId": "00-abc123-def456-01"
}
```

Recommended status codes:

  -----------------------------------------------------------------------
  HTTP status                         Scenario
  ----------------------------------- -----------------------------------
  400                                 Invalid request

  401                                 Authentication failure

  403                                 Authorization or policy failure

  404                                 Attachment not found

  409                                 Invalid lifecycle transition,
                                      completed upload or conflicting
                                      operation

  410                                 Upload session or resource expired
                                      according to policy

  413                                 File exceeds configured size

  415                                 Unsupported file type

  422                                 Invalid metadata or checksum

  429                                 Rate limit exceeded

  500                                 Unexpected internal error

  503                                 Temporary dependency failure
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Database Design

### 10.1 Database technology

Use Azure Cosmos DB for NoSQL for metadata. Store attachment metadata,
upload-session information, lifecycle state, operation state and outbox
records. Never store file bytes in Cosmos DB.

### 10.2 Partition key strategy

Recommended hierarchical partition key:

``` text
/tenantId
/subjectId
/attachmentId
```

Conceptually:

``` text
tenantId#subjectId#attachmentId
```

Example:

``` text
TENANT-0001
  └── EMPLOYEE-10001
        └── ATTACHMENT-10001
```

This supports point reads when all partition-key components are known
and prefix-scoped queries by tenant and subject. Tenant-wide queries
remain broader and should be used selectively.

Attachment and outbox documents that must be atomically committed must
share the same complete logical partition key. Confirm the selected
Cosmos DB hierarchical partition-key capabilities, SDK version and
transactional-batch constraints during implementation.

### 10.3 Attachment document

Example:

``` json
{
  "id": "ATTACHMENT-10001",
  "docType": "attachment",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "attachmentId": "ATTACHMENT-10001",
  "sourceService": "employee-service",
  "fileName": "employee-document.pdf",
  "contentType": "application/pdf",
  "sizeBytes": 204800,
  "checksum": {
    "algorithm": "SHA256",
    "value": "checksum-value"
  },
  "storage": {
    "provider": "AzureBlob",
    "accountAlias": "primary",
    "container": "quarantine",
    "objectKey": "opaque-object-key",
    "objectVersion": null,
    "tier": "Hot"
  },
  "upload": {
    "currentSessionId": "UPLOAD-10002",
    "status": "Pending",
    "expiresAt": "2026-11-21T15:00:00Z"
  },
  "scan": {
    "status": "Pending",
    "engine": null,
    "scannedAt": null,
    "result": null
  },
  "status": "AwaitingUpload",
  "createdAt": "2026-11-21T14:00:00Z",
  "updatedAt": "2026-11-21T14:00:00Z",
  "createdBy": {
    "clientId": "employee-service",
    "actorSubjectId": null
  },
  "retentionPolicy": "standard",
  "deletedAt": null
}
```

The active session is shown inline for efficient attachment reads. If
upload-session audit history is required, store session documents
separately in the same logical partition, using a distinct `docType` and
unique ID. Do not store signed URLs.

### 10.4 Upload-session document

Example:

``` json
{
  "id": "UPLOAD-10002",
  "docType": "uploadSession",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "attachmentId": "ATTACHMENT-10001",
  "uploadSessionId": "UPLOAD-10002",
  "status": "Pending",
  "objectKey": "quarantine/opaque-object-key-10002",
  "createdAt": "2026-11-21T14:45:00Z",
  "expiresAt": "2026-11-21T15:00:00Z",
  "completedAt": null,
  "supersededBy": null
}
```

### 10.5 Outbox document

Outbox records should be stored in the same Cosmos container and logical
partition as the attachment state transition.

``` json
{
  "id": "OUTBOX-EVENT-10001",
  "docType": "outbox",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "attachmentId": "ATTACHMENT-10001",
  "eventId": "EVENT-10001",
  "eventType": "AttachmentCreated",
  "eventVersion": 1,
  "occurredAt": "2026-11-21T14:00:00Z",
  "payload": {
    "attachmentId": "ATTACHMENT-10001",
    "status": "AwaitingUpload"
  },
  "traceparent": "00-abc123-def456-01",
  "tracestate": null,
  "ttl": 604800
}
```

Outbox records should be immutable after creation and retained for a
configurable diagnostic period.

### 10.6 Database consistency

For each state transition:

1.  Read the attachment and relevant session.
2.  Validate the current state.
3.  Apply an optimistic concurrency check using Cosmos ETag.
4.  Update attachment/session documents.
5.  Insert the corresponding outbox record.
6.  Commit the changes using a transactional batch within the same
    logical partition.

This prevents a committed metadata transition from being separated from
its event record.

------------------------------------------------------------------------

## 11. Object Storage Architecture

### 11.1 Storage abstraction

Business logic must not directly depend on Azure Blob Storage or AWS S3
SDKs.

The provider abstraction should support:

-   Create upload authorization.
-   Inspect object properties and version.
-   Create read-only download authorization.
-   Open object stream for optional API streaming.
-   Promote/copy object from quarantine to clean storage.
-   Change storage tier.
-   Restore archived content.
-   Abort incomplete multipart upload where supported.
-   Delete object.
-   Verify checksum or integrity metadata.

Provider-specific implementations may expose additional capabilities for
multipart transfer, conditional writes and versioning.

### 11.2 Provider mapping

  Capability          Azure Blob Storage   AWS S3
  ------------------- -------------------- -------------------------
  Upload URL          SAS URL              Presigned URL
  Download URL        Read-only SAS        GET presigned URL
  Object properties   Blob properties      HeadObject
  Storage tier        Access tier          Storage class
  Delete              Delete Blob          Delete Object
  Archive             Archive tier         Glacier storage classes
  Restore             Rehydration          Restore Object

Do not assume that provider tiers have identical retrieval, latency,
pricing or restore semantics.

### 11.3 Quarantine and clean storage

Use separate containers or buckets:

``` text
Attachment Storage
├── quarantine
│   ├── New uploads
│   └── Files awaiting scan
└── clean
    ├── Successfully scanned files
    └── Downloadable attachments
```

Processing:

1.  Upload to quarantine.
2.  Verify object properties and upload session.
3.  Scan the file.
4.  Promote clean content to clean storage using provider-side copy
    where possible.
5.  Persist the final object reference and state.
6.  Delete the quarantine copy.

Rejected files must never be promoted to clean storage. Use immutable
object versions or unique keys so a file cannot be replaced between
scanning and download.

------------------------------------------------------------------------

## 12. Asynchronous Processing Architecture

### 12.1 Azure Service Bus topology

Use separate logical capabilities for internal commands and
consumer-facing events.

**Commands:**

-   `ScanAttachment`
-   `ArchiveAttachment`
-   `RestoreAttachment`
-   `DeleteAttachment`

**Events:**

-   `AttachmentAvailable`
-   `AttachmentRejected`
-   `AttachmentArchived`
-   `AttachmentRestored`
-   `AttachmentDeleted`

Suggested topology:

``` text
Azure Service Bus
├── attachment-commands
│   ├── scan processor
│   ├── archive processor
│   ├── restore processor
│   └── delete processor
└── attachment-events
    ├── employee-service subscription
    ├── invoice-service subscription
    └── document-service subscription
```

Each consuming microservice should have its own subscription so that one
consumer's failure does not block other consumers.

### 12.2 Transactional outbox

Do not update Cosmos DB and then publish directly to Service Bus as two
unrelated operations. A failure between the two can lose an event.

Use the transactional outbox:

1.  Update attachment/session metadata.
2.  Insert an outbox document in the same Cosmos transactional batch.
3.  A Cosmos DB change-feed processor detects the outbox record.
4.  The publisher sends the event to Service Bus.
5.  The publisher records publication progress or uses a replay-safe
    strategy.

The publisher must tolerate duplicate publication. Use the outbox event
ID as the Service Bus `MessageId` and enable broker duplicate detection
where appropriate. Consumer-side idempotency remains mandatory.

### 12.3 Event envelope

Use a versioned event envelope, preferably following CloudEvents
conventions.

``` json
{
  "specversion": "1.0",
  "id": "EVENT-10001",
  "source": "urn:platform:attachment-service",
  "type": "com.example.attachment.available.v1",
  "subject": "TENANT-0001/EMPLOYEE-10001/ATTACHMENT-10001",
  "time": "2026-11-21T14:10:00Z",
  "datacontenttype": "application/json",
  "data": {
    "tenantId": "TENANT-0001",
    "subjectId": "EMPLOYEE-10001",
    "attachmentId": "ATTACHMENT-10001",
    "status": "Available"
  }
}
```

Propagate `traceparent` and `tracestate` in Service Bus application
properties. Never include signed URLs, access tokens or file content.

### 12.4 Delivery guarantees

Assume at-least-once delivery. Every consumer must:

-   Handle duplicate messages.
-   Validate event version.
-   Track processed event IDs where needed.
-   Retry transient failures.
-   Move repeatedly failing messages to DLQ.
-   Support controlled DLQ replay.

Do not claim exactly-once processing across Cosmos DB and Service Bus.
Use sessions only where strict per-attachment ordering is necessary;
otherwise use state validation and ETag concurrency.

------------------------------------------------------------------------

## 13. Azure Functions Design

### 13.1 Function responsibilities

  -----------------------------------------------------------------------
  Function                Trigger                 Responsibility
  ----------------------- ----------------------- -----------------------
  Outbox publisher        Cosmos DB Change Feed   Publish outbox records
                                                  to Service Bus

  Scan processor          Service Bus             Scan and validate
                                                  uploaded content

  Archive processor       Service Bus             Change storage tier

  Restore processor       Service Bus             Restore archived
                                                  content

  Delete processor        Service Bus             Delete object and
                                                  complete deletion

  Upload expiration       Timer                   Expire upload sessions
  processor                                       and incomplete uploads

  Storage reconciliation  Timer / provider events Detect and repair
  processor                                       incomplete or
                                                  inconsistent operations
  -----------------------------------------------------------------------

Use the .NET isolated worker model.

### 13.2 Scan processing

1.  Receive scan command.
2.  Retrieve attachment and session metadata.
3.  Validate state and object version.
4.  Read the object from quarantine storage.
5.  Validate file signature and actual content.
6.  Execute malware scanning.
7.  If clean, promote the object to clean storage.
8.  Update Cosmos DB to `Available` and create an outbox event
    atomically.
9.  Complete the Service Bus message.

For malicious or unsupported files, do not promote the object. Record
the result, retain or delete the quarantine object according to policy,
and publish the appropriate event.

### 13.3 Durable Functions decision

Durable Functions are **not required for the initial implementation**.
The current operations are independent queue-driven jobs and can be
implemented using ordinary Service Bus-triggered Azure Functions.

Consider Durable Functions later if requirements introduce long-running
orchestrations with conditional branches, external-event waits, durable
timers, complex compensation or multi-service coordination.

Service Bus, idempotent Functions, Cosmos state transitions and
reconciliation are sufficient for the initial design.

------------------------------------------------------------------------

## 14. Archiving and Storage Lifecycle

### 14.1 Hot and Cool

Cool storage is suitable for infrequently accessed files that still need
online access. Provider access charges and retrieval characteristics
must be considered.

### 14.2 Archive

Archive is suitable for long-term retention where immediate access is
not required. Azure Blob Archive is offline and must be rehydrated to an
online tier before download. AWS Glacier classes have their own restore
semantics. The service must expose a `Restoring` state and must not
issue a download URL until the provider confirms the object is readable.

### 14.3 Example lifecycle policy

``` text
Hot
  └── after configured inactivity/age → Cool
        └── after configured retention interval → Archive
              └── after retention expiry → Delete
```

The time intervals are policy examples, not fixed requirements.
Configure them according to business, legal and compliance needs. Avoid
automatically archiving files that have active business workflows or
legal holds.

------------------------------------------------------------------------

## 15. Performance, Latency, Throughput and Concurrency

The following are initial engineering targets for load testing, not
provider guarantees or measured capacity.

### 15.1 API latency targets

  Operation                 P95 target   P99 target
  ----------------------- ------------ ------------
  Create attachment             300 ms       750 ms
  Get metadata                  150 ms       400 ms
  Generate download URL         300 ms       750 ms
  Renew upload session          400 ms       900 ms
  Complete upload               500 ms     1,000 ms
  Initiate scan                 300 ms       750 ms
  Initiate archive              300 ms       750 ms
  Initiate restore              300 ms       750 ms
  Initiate delete               300 ms       750 ms

Targets exclude actual file transfer, scanning and archive rehydration
duration.

### 15.2 Asynchronous processing targets

  -----------------------------------------------------------------------
  Operation                           Initial target
  ----------------------------------- -----------------------------------
  Outbox-to-Service-Bus publication   P95 under 5 seconds

  Command pickup under normal load    P95 under 5 seconds

  Metadata update after scan          Within 5 seconds of scan completion
  completes

  Scan duration                       Establish size/type-based targets
                                      by benchmark

  Tier transition                     Provider-dependent; report actual
                                      completion

  Archive restoration                 Provider-dependent; report actual
                                      completion
  -----------------------------------------------------------------------

### 15.3 Initial capacity planning envelope

  Metric                                                Initial test target
  ------------------------------------- -----------------------------------
  Metadata API sustained throughput                     100 requests/second
  Metadata API burst throughput                         300 requests/second
  Concurrent upload/download sessions                                 1,000
  Concurrent scan jobs                    Configurable and resource-bounded

These values are workload test targets, not guaranteed production
capacity.

File transfer throughput must be calculated separately using average/max
file size, concurrent transfers, storage account quotas, region, client
bandwidth and provider limits.

### 15.4 Cosmos DB throughput

Start with autoscale throughput where appropriate and measure RU
consumption for each API operation. Optimize indexing, avoid unnecessary
cross-partition queries, monitor throttling and hot logical partitions,
and size throughput using representative load tests. Do not choose a
fixed RU/s value without workload and document-size measurements.

### 15.5 Concurrency and idempotency

Use Cosmos ETags and conditional updates for state transitions. For
example, concurrent archive and delete requests must not both win if
their resulting states conflict.

Use `Idempotency-Key` for create, renew session, complete upload, scan,
archive, restore and delete operations. Persist request scope, request
hash and original result so retries return the original outcome. Reusing
a key with a different request payload should return a conflict.

Allow only one active upload session per attachment. Use a unique object
key for every session. Permit only one active scan per object version.
Bound worker parallelism based on CPU, memory, scanner capacity, file
size and storage bandwidth.

------------------------------------------------------------------------

## 16. Reliability and Failure Handling

### 16.1 Retry policy

Use exponential backoff with jitter for transient Cosmos DB, Service
Bus, storage and scanner errors. Do not retry permanent failures such as
invalid file type or confirmed malware.

### 16.2 Dead-letter queue

Capture message ID, event type, attachment ID, tenant ID, failure
category, safe error details, retry count and trace context. Provide
monitoring and controlled reprocessing. Do not include signed URLs,
tokens or file content.

### 16.3 Incomplete upload reconciliation

Handle cases where:

-   Metadata was created but upload never started.
-   Upload succeeded but completion was never called.
-   Signed URL expired.
-   Upload authorization was reused or the client lost the response.
-   Multipart upload was abandoned.
-   Storage succeeded but the Cosmos state update failed.

A scheduled process must compare upload-session metadata with provider
object state, finalize verified uploads where safe, expire stale
sessions and clean orphaned objects.

### 16.4 Storage/database inconsistency

Cosmos DB and object storage do not share a distributed transaction. Use
unique object keys, immutable object versions, idempotent copy/delete
operations and periodic reconciliation to repair partial failures.

------------------------------------------------------------------------

## 17. Security and Logging Compliance

### 17.1 Signed URL policy

Suggested initial validity:

  URL type   Suggested validity
  ---------- --------------------
  Upload     10--15 minutes
  Download   2--5 minutes

Values must be configurable. Upload duration, file size and client
network conditions may require a longer upload URL lifetime or a
multipart/resumable upload strategy.

For Azure, prefer User Delegation SAS signed using Microsoft Entra
credentials and managed identity. For AWS, use presigned requests
created with the service workload identity.

Signed URLs are bearer credentials. Never persist them in Cosmos DB,
publish them to Service Bus, include them in logs or traces, or expose
them in error messages.

### 17.2 Identity and authorization

Use gateway-authenticated M2M identity. Validate tenant and subject
scope. Invoke the IDP Policy Check API when additional policy validation
is required. Separate service identity from an optional acting
user/subject identity.

### 17.3 Logging classification

Never log:

-   SAS or presigned URLs.
-   Authorization headers or access tokens.
-   Storage credentials.
-   File content.
-   Unnecessary personal information.

Treat tenant IDs, subject IDs, attachment IDs and file hashes according
to the organization's data classification policy. Use structured logs
and avoid high-cardinality identifiers as metric dimensions.

### 17.4 Audit

Audit attachment creation, upload completion, scan result, URL issuance,
archive, restore and deletion. Distinguish `DownloadUrlIssued` from an
actual successful download. Provider data-plane logs can be used to
observe actual object reads where required.

------------------------------------------------------------------------

## 18. OpenTelemetry and Distributed Tracing

### 18.1 Trace propagation

Use W3C Trace Context:

``` http
traceparent
tracestate
```

Propagate context across:

1.  Consuming microservice.
2.  API Gateway.
3.  Attachment API.
4.  Cosmos DB operations.
5.  Cosmos change-feed publisher.
6.  Azure Service Bus.
7.  Azure Functions.
8.  Object storage.
9.  Malware scanner.

For asynchronous work, preserve the originating trace context in Service
Bus application properties and create consumer spans linked to the
originating context as appropriate.

### 18.2 Activity sources

``` text
Platform.Attachment.Api
Platform.Attachment.Application
Platform.Attachment.Infrastructure
Platform.Attachment.Worker
Platform.Attachment.Scanner
```

### 18.3 Metrics

  Metric                                      Purpose
  ------------------------------------------- --------------------------
  `attachment_api_request_duration`           API latency
  `attachment_created_total`                  Creation volume
  `attachment_upload_completed_total`         Upload completion volume
  `attachment_upload_session_renewed_total`   Renewal volume
  `attachment_download_url_issued_total`      URL issuance volume
  `attachment_file_size_bytes`                File-size distribution
  `attachment_scan_duration`                  Scanning performance
  `attachment_scan_failed_total`              Scan errors
  `attachment_scan_malicious_total`           Malware detection
  `attachment_archive_duration`               Archive performance
  `attachment_restore_duration`               Restoration performance
  `attachment_queue_depth`                    Pending background work
  `attachment_oldest_message_age`             Queue delay
  `attachment_outbox_lag`                     Event publication delay
  `attachment_dlq_messages`                   Failed messages
  `attachment_cosmos_ru_consumed`             Database consumption

Do not use tenant ID, subject ID or attachment ID as metric labels
because of cardinality. Put those identifiers in appropriately protected
traces/logs instead.

### 18.4 Structured logs

Include timestamp, severity, service, environment, operation, trace ID,
span ID, correlation ID, outcome, dependency and safe error category.
Apply retention, masking and access control according to compliance
requirements.

------------------------------------------------------------------------

## 19. Deployment and Infrastructure

### 19.1 Hosting

**Attachment API:** Stateless ASP.NET Core Minimal API hosted on Azure
Container Apps or Azure App Service, according to platform standards.

**Background processing:** Azure Functions using the .NET isolated
worker model.

Confirm the selected Azure Functions runtime, hosting plan, operating
system and .NET 11 support at deployment time. Keep the API and worker
deployment independently scalable.

### 19.2 Initial Azure infrastructure

``` text
Resource Group
├── Attachment API
├── Azure Functions App
├── Azure Cosmos DB
│   ├── Attachments container
│   └── Change-feed lease container
├── Azure Service Bus
│   ├── Attachment commands
│   ├── Attachment events
│   └── Dead-letter queues
├── Azure Blob Storage
│   ├── Quarantine container
│   └── Clean container
├── Key Vault
└── OpenTelemetry exporter / observability backend
```

AWS S3 can be introduced through an additional storage provider
implementation without changing attachment domain behavior.

### 19.3 Identity and networking

Use managed identity for Azure dependencies and workload identity or
equivalent short-lived credentials for external cloud access. Use Key
Vault only for secrets that cannot be eliminated through workload
identity. Separate API and worker identities and grant least privilege.

Prefer private connectivity to platform dependencies where supported.
Direct uploads/downloads also require the consuming service or client to
reach the selected object-storage endpoint.

------------------------------------------------------------------------

## 20. Cost Optimization

1.  **Avoid duplicate uploads:** Microservices store references to a
    shared attachment.
2.  **Direct transfer:** Avoid API compute and bandwidth for normal file
    transfers.
3.  **Centralized scanning:** Share scanner integration and operational
    processes.
4.  **Storage lifecycle:** Move content to Cool or Archive according to
    policy.
5.  **Independent workers:** Scale background processing based on queue
    demand.
6.  **Metadata-only database:** Keep file bytes out of Cosmos DB.
7.  **API streaming by exception:** Use it only where network or
    integration constraints justify the additional API cost.

The cost model must include centralized storage, scanning, cross-service
data transfer, retrieval charges, Service Bus, Cosmos DB and operational
ownership. The Attachment Service is a shared critical platform
dependency and must be provisioned and monitored accordingly.

------------------------------------------------------------------------

## 21. Key Architectural Decisions

  -----------------------------------------------------------------------
  Decision                Recommendation          Reason
  ----------------------- ----------------------- -----------------------
  API                     .NET 11 Minimal API     Lightweight control
                                                  plane

  Worker                  .NET isolated Azure     Independent background
                          Functions               scaling

  Durable Functions       Not initially           Current jobs are
                                                  independent
                                                  queue-driven operations

  Messaging               Azure Service Bus       Reliable asynchronous
                                                  commands and fan-out

  Event consistency       Cosmos transactional    Prevent lost events
                          outbox                  after committed state
                                                  changes

  Metadata                Cosmos DB for NoSQL     Scalable metadata
                                                  repository

  Partition key           Tenant → Subject →      Efficient point reads
                          Attachment              and subject-scoped
                                                  access

  Default upload          Direct SAS/presigned    Avoid API payload
                          URL                     proxying

  Optional upload         API streaming           Support consumers
                                                  without direct storage
                                                  connectivity

  Default download        JSON containing         Read-only, direct
                          GET-only signed URL     object download

  Optional download       API streaming           Exception path for
                                                  restricted consumers

  URL renewal             PUT upload-session      Replace current pending
                          resource                session safely

  Renewal reconciliation  Inspect storage before  Avoid duplicate uploads
                          issuing new URL

  Object key              New unique key per      Prevent stale URL
                          upload session          overwrite

  Scanning                Pluggable scanner       Centralized,
                                                  replaceable integration

  Availability            Only after clean scan   Prevent unsafe
                                                  downloads

  Archive                 Asynchronous tier       Cost optimization
                          operation

  Concurrency             ETag and idempotency    Safe retries and
                                                  concurrent transitions

  Observability           OpenTelemetry           End-to-end traces and
                                                  metrics
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 22. Implementation Phases

### Phase 1: Core attachment management

-   Minimal API.
-   Cosmos DB metadata repository.
-   Tenant/subject resource model.
-   Azure Blob provider.
-   Upload-session creation and renewal.
-   SAS generation.
-   Direct upload and upload completion.
-   JSON read-only download URL.
-   Optional API streaming proof of concept.
-   Basic deletion.
-   OpenTelemetry.

### Phase 2: Scanning and events

-   Quarantine and clean storage.
-   Scanner abstraction.
-   Azure Functions scan processor.
-   Service Bus commands and events.
-   Transactional outbox.
-   Idempotent handlers.
-   DLQ monitoring and replay.

### Phase 3: Storage lifecycle

-   Cool-tier migration.
-   Archive operations.
-   Restore and status tracking.
-   Upload expiration.
-   Automated cleanup and reconciliation.
-   Retention and tombstone policies.

### Phase 4: Production hardening

-   Load and concurrency testing.
-   Tenant quotas and rate limits.
-   Disaster recovery.
-   Audit and compliance controls.
-   Monitoring dashboards and alerting.
-   Security testing, including signed URL leakage and stale-session
    behavior.

### Phase 5: Additional cloud provider

-   AWS S3 provider.
-   Presigned upload and GET download URLs.
-   S3 storage-class mapping and restore.
-   Multipart upload handling.
-   Cross-provider monitoring and operational testing.

------------------------------------------------------------------------

## 23. Outstanding Design Decisions

  -----------------------------------------------------------------------
  Topic                               Proposed direction
  ----------------------------------- -----------------------------------
  Initial maximum file size           Configurable; set after scanner and
                                      storage benchmarks

  Supported formats                   Platform/tenant configurable
                                      allowlist

  Upload URL expiry                   10--15 minutes initially

  Download URL expiry                 2--5 minutes initially

  Attachment upload window            Separate configurable policy from
                                      signed URL expiry

  Upload renewal                      PUT current upload-session resource

  Renewal behavior                    Inspect object before issuing a new
                                      session

  New upload session object key       Always unique

  Incomplete multipart upload         Resume if supported; otherwise
                                      abort and restart

  Scan failure                        Keep unavailable; retry or
                                      quarantine

  Malware detection                   Reject and retain/delete according
                                      to policy

  Incomplete upload                   Expire session and clean abandoned
                                      object

  Archive retention                   Configurable

  Deleted metadata                    Tombstone for defined audit period

  Attachment sharing                  Multiple authorized services
                                      reference the same attachment ID

  Storage provider selection          Tenant-level or platform-level
                                      policy

  Download audit                      URL issuance distinct from actual
                                      object read

  Content replacement                 New attachment or explicit
                                      versioned revision

  Cross-cloud migration               Separate controlled workflow
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 24. Final Architecture Recommendation

Implement the Centralized Attachment Service as a platform-level
microservice with a stateless HTTP control plane and event-driven
background processing.

Cosmos DB owns attachment metadata, upload-session state and outbox
records. Object storage owns file content. Azure Service Bus distributes
commands and lifecycle events. Azure Functions perform scanning and
storage operations. A provider abstraction keeps the domain independent
of Azure Blob Storage and AWS S3.

The default upload path is direct-to-storage. The default download
endpoint returns a JSON response containing a short-lived, GET-only
signed URL; it does not return the file bytes. API-side streaming is
supported as an optional integration mode.

When an upload URL expires, the consumer uses `PUT` on the
upload-session resource. The service first checks whether the previous
upload actually succeeded. If a matching object exists, it finalizes the
upload and starts scanning. If no complete object exists, it supersedes
the old session and issues a new URL with a new object key. This avoids
duplicate uploads and protects against stale signed URLs.

For the initial release, use Azure Blob Storage, Cosmos DB, Service Bus
and ordinary Azure Functions. Do not introduce Durable Functions or
multi-cloud deployment until actual requirements justify their
operational complexity.
