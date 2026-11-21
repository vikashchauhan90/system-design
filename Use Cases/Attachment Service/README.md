# Centralized Attachment Service
## High-Level System Design Document

**Document type:** Solution Architecture / High-Level Design
**Version:** 1.0
**Platform:** .NET 11, Azure Functions, Azure Service Bus, Azure Cosmos DB
**Architecture style:** Microservices, asynchronous messaging, cloud-agnostic object storage abstraction

---

# 1. Executive Summary

The Centralized Attachment Service is a shared platform service responsible for managing file attachments across multiple microservices.

Currently, individual microservices may implement their own attachment upload, download, storage, validation and scanning mechanisms. This leads to duplicated development, duplicated storage operations, inconsistent security practices and increased operational overhead.

The proposed solution introduces a centralized attachment management capability that provides a common mechanism for:

- Creating and registering attachments.
- Uploading and downloading files.
- Malware scanning and file validation.
- Managing attachment metadata.
- Archiving an attachments.
- Deleting an attachments.
- Publishing attachment lifecycle events.
- Sharing attachment references between multiple microservices.

The service will use a centralized metadata repository and cloud object storage abstraction. Actual files will be transferred directly between the consuming microservice and the configured cloud storage provider using temporary upload and download URLs.

This avoids transferring file content through the Attachment API and prevents every microservice from implementing its own storage integration.

## 1.1 Business Objectives

| Objective | Expected benefit |
|---|---|
| Centralized attachment management | Consistent attachment lifecycle across services |
| Shared attachment references | Avoid duplicate uploads between microservices |
| Direct cloud storage transfers | Reduce API bandwidth and compute consumption |
| Centralized scanning | Consistent malware and file validation |
| Common metadata repository | Avoid duplicated attachment metadata |
| Event-driven communication | Reduce synchronous dependencies |
| Cloud provider abstraction | Support Azure Blob Storage and AWS S3 |
| Centralized retention and archiving | Reduce storage costs |
| Standardized integration APIs | Reduce development and maintenance costs |

## 1.2 Architectural Principles

1. **One attachment, multiple consumers:** A single attachment can be referenced by multiple microservices.
2. **Tenant isolation:** Every attachment belongs to a tenant.
3. **Subject-based grouping:** Attachments are grouped by a business subject rather than a user account.
4. **M2M communication:** Microservices communicate with the service using machine-to-machine access.
5. **No file proxying:** File content does not pass through the Attachment API.
6. **Provider independence:** Business operations are independent of the underlying storage provider.
7. **Asynchronous processing:** Scanning, archiving, restoration and deletion are background operations.
8. **Event-driven integration:** Attachment lifecycle changes are published through messaging.
9. **Idempotent processing:** Retries must not create duplicate attachment records or cause inconsistent state transitions.

---

# 2. Scope

## 2.1 In Scope

The Attachment Service will provide:

- Attachment registration and metadata management.
- Temporary upload URL generation.
- Direct file upload into quarantine storage.
- Upload completion and integrity verification.
- File scanning and validation.
- Download URL generation.
- Attachment lifecycle management.
- Cloud storage tier management.
- Attachment deletion and expiration.
- Event publication for attachment operations.
- Tenant and subject-based attachment organization.
- Cross-microservice attachment references.
- OpenTelemetry-based observability.
- Reliable asynchronous processing.

## 2.2 Out of Scope

The following responsibilities belong to other platform components.

| Capability | Responsibility |
|---|---|
| User authentication | Centralized Identity Provider |
| M2M authentication | Centralized Identity Provider |
| Initial authorization | API Gateway |
| Additional authorization | IDP Policy Check API |
| User management | Identity Service |
| Business ownership of attachments | Consuming microservices |
| Business-specific retention policies | Consuming microservices / platform policy configuration |
| Actual file storage | Configured cloud object storage provider |

### Authorization integration

The Attachment Service will rely on the centralized API Gateway for authentication and authorization.

When additional subject-level policy validation is required, the service can integrate with the IDP Policy Check API using the authenticated M2M token subject and relevant business subject.

The service will not implement its own authentication or authorization server.

However, the service must only trust verified identity context from the gateway or validated token claims. Values such as `tenantId`, `subjectId` and `sourceService` must not be accepted as trusted identity information merely because a caller supplied them in the request body.

---

# 3. Core Domain Concepts

## 3.1 Tenant

A tenant represents the customer or organizational boundary to which an attachment belongs.

Every attachment must contain a `tenantId`.

An attachment cannot be accessed across different tenants.

## 3.2 Subject

A subject represents the business entity with which an attachment is associated.

Examples:

- Employee
- Invoice
- Customer
- Case
- Purchase Order
- Application
- Contract

A subject is not necessarily a user.

For example, multiple documents belonging to an employee can be grouped under the same employee subject.

## 3.3 Source

Source identifies the microservice that initially registered or created the attachment.

Examples:

- `employee-service`
- `invoice-service`
- `document-service`
- `course-library-api`

The source should be captured internally from the authenticated M2M client identity, rather than trusted from a user-supplied request field.

## 3.4 Attachment Reference

An attachment reference is the unique identifier returned when an attachment is registered.

Other microservices can persist this reference in their own business records without storing the actual file.

For example:

An Invoice Service can store an `attachmentId` against an invoice. A Document Service can subsequently access the same attachment using the reference, subject to authorization.

The actual file and its metadata remain managed by the Centralized Attachment Service.

---

# 4. High-Level System Architecture

## 4.1 Logical Architecture

```mermaid
flowchart TB
    subgraph MS["Consuming Microservices"]
        A["Employee Service"]
        B["Invoice Service"]
        C["Document Service"]
        D["Other Microservices"]
    end

    G["API Gateway / M2M Authentication"]
    API["Attachment Service API<br/>.NET 11 Minimal API"]

    subgraph PLATFORM["Centralized Attachment Platform"]
        API
        DB[("Azure Cosmos DB")]
        OUT["Transactional Outbox"]
        SB["Azure Service Bus"]
        FN["Azure Functions<br/>Background Processing"]
        SCAN["Malware Scanning Engine"]
        OTEL["OpenTelemetry"]
    end

    subgraph STORAGE["Object Storage Providers"]
        AZ["Azure Blob Storage"]
        AWS["AWS S3"]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    G --> API

    API <--> DB
    DB --> OUT
    OUT --> SB
    SB --> FN
    FN --> SCAN
    FN --> AZ
    FN --> AWS

    API --> AZ
    API --> AWS

    API --> OTEL
    FN --> OTEL
```

The storage providers are alternatives selected through configuration or tenant storage policy. An individual attachment is assigned to one provider and storage location when created.

## 4.2 Main Components

| Component | Technology | Responsibility |
|---|---|---|
| Attachment API | ASP.NET Core Minimal API | Attachment metadata and lifecycle APIs |
| Metadata repository | Azure Cosmos DB | Attachment metadata, states and outbox records |
| Messaging | Azure Service Bus | Commands and integration events |
| Background processing | Azure Functions | Scanning, archiving, restoring and deletion |
| Object storage | Azure Blob Storage / AWS S3 | Actual attachment content |
| Malware scanner | Pluggable scanning engine | Detect malicious or unsupported content |
| Observability | OpenTelemetry | Distributed tracing, metrics and logs |
| API Gateway | Existing platform component | M2M authentication and authorization |
| IDP Policy API | Existing platform component | Additional subject-level policy checks |

## 4.3 Control Plane and Data Plane

The architecture separates file management from file transfer.

**Control plane**

The Attachment API manages metadata, storage permissions, lifecycle state and events.

**Data plane**

The consuming microservice transfers the actual file directly to or from object storage.

This separation is the primary mechanism for reducing infrastructure overhead.

---

# 5. Attachment Lifecycle

## 5.1 Lifecycle States

Attachment lifecycle and storage tier should be maintained separately.

### Lifecycle status

| Status | Description |
|---|---|
| AwaitingUpload | Metadata created and upload URL issued |
| UploadedPendingScan | File uploaded and awaiting scanning |
| Scanning | Malware scanning is in progress |
| Available | File successfully scanned and available |
| Rejected | Malicious or prohibited file detected |
| ScanFailed | Scanning could not be completed |
| Deleting | Physical deletion is in progress |
| Deleted | Attachment deleted |
| Expired | Upload session expired without completion |

### Storage tier

| Tier | Description |
|---|---|
| Hot | Frequently accessed data |
| Cool | Infrequently accessed online data |
| Archive | Offline storage requiring restoration |

The storage tier must not be used as the attachment lifecycle status.

## 5.2 Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> AwaitingUpload
    AwaitingUpload --> UploadedPendingScan: Upload completed
    AwaitingUpload --> Expired: Upload expired

    UploadedPendingScan --> Scanning: Scan requested

    Scanning --> Available: Scan clean
    Scanning --> Rejected: Malware detected
    Scanning --> ScanFailed: Scan error

    ScanFailed --> Scanning: Retry scan

    Available --> Archiving: Archive requested
    Archiving --> Archived: Tier changed
    Archived --> Restoring: Restore requested
    Restoring --> Available: Restoration completed

    Available --> Deleting: Delete requested
    Archived --> Deleting: Delete requested
    Rejected --> Deleting: Delete requested
    Deleting --> Deleted: Object deleted
```

The storage-tier state should also be maintained independently to represent transitions such as Hot to Cool or Archive to Hot.

---

# 6. Functional Requirements

## FR-01: Attachment Creation

The service must allow a consuming microservice to register a new attachment.

The create operation must:

- Validate tenant and subject information.
- Generate a unique attachment identifier.
- Generate an internal object storage key.
- Store attachment metadata in Cosmos DB.
- Identify the calling microservice.
- Generate a temporary upload URL.
- Return the upload URL and its expiration time.

**Important:** The create operation must not upload file content or store the actual file.

## FR-02: Direct File Upload

The consuming microservice must upload the file directly to the configured storage provider.

The upload URL must:

- Be specific to a single object.
- Have a short validity period.
- Grant only the required upload permissions.
- Use HTTPS.
- Prevent access to unrelated objects.
- Avoid exposing container or bucket-wide permissions.

New uploads must initially be placed in quarantine storage.

## FR-03: Upload Completion

After uploading the file, the consuming microservice must call the completion endpoint.

The service must:

- Verify that the object exists.
- Verify its actual size.
- Validate its expected checksum when supplied.
- Capture the storage object version or ETag.
- Update attachment state.
- Publish a scan request.

The actual storage properties must be retrieved from the storage provider. Client-supplied file information must not be treated as proof that an upload completed successfully.

## FR-04: File Scanning

The service must support asynchronous file scanning.

Scanning must validate:

- Actual file type.
- File signature / magic bytes.
- Configured file size limits.
- Malware and suspicious content.
- Supported content types.
- Archive and decompression risks.

A file must not become downloadable until scanning has successfully completed.

Possible scan results:

- Clean
- Malicious
- Failed
- Unsupported
- Exceeded configured scan limits

The default behavior must be fail-closed. A file with an unknown or unsuccessful scan result must remain unavailable for download.

## FR-05: Attachment Metadata Retrieval

A microservice must be able to retrieve attachment metadata using its attachment reference.

Metadata may include:

- Attachment ID.
- Tenant ID.
- Subject ID.
- Original file name.
- Content type.
- File size.
- Source service.
- Creation date.
- Current lifecycle status.
- Scan result.
- Storage tier.
- Retention information.

## FR-06: File Download

The service must generate a temporary download URL when the attachment is available.

The consuming microservice will download the file directly from object storage.

Download must be denied when:

- The attachment does not exist.
- The attachment belongs to another tenant.
- The attachment has been deleted.
- The file is rejected or awaiting scanning.
- The attachment is archived and has not been restored.

## FR-07: Attachment Archiving

The service must support changing storage tiers.

Examples:

- Hot → Cool
- Hot → Archive
- Cool → Archive

The operation must execute asynchronously.

## FR-08: Attachment Restoration

When an archived attachment is requested, the service must support restoration to an online storage tier.

Restoration must update the lifecycle state and publish an event when the file becomes available again.

## FR-09: Attachment Deletion

The service must support logical deletion and asynchronous physical removal.

The metadata record should initially move to `Deleting`, and the object should be removed through a background process.

A deletion tombstone should be retained according to the configured audit and retention policy.

## FR-10: Attachment Events

The service must publish events for relevant lifecycle operations.

Examples:

- AttachmentCreated
- AttachmentUploadCompleted
- AttachmentScanCompleted
- AttachmentAvailable
- AttachmentRejected
- AttachmentDownloadUrlIssued
- AttachmentArchived
- AttachmentRestoreRequested
- AttachmentRestored
- AttachmentDeleteRequested
- AttachmentDeleted
- AttachmentUploadExpired

These events will be published through Azure Service Bus.

---

# 7. Non-Functional Requirements

## 7.1 Scalability

The service must support horizontal scaling.

- API instances should remain stateless.
- Background workers should scale independently.
- Storage throughput should not depend on API instance capacity.
- Cosmos DB should support partition-based horizontal scaling.
- Service Bus should absorb temporary processing spikes.

## 7.2 Availability

Proposed initial service availability objective: 99.9% monthly for the Attachment API, subject to hosting, storage and database deployment configuration.

Background operations must recover from temporary dependency failures without losing committed requests.

## 7.3 Reliability

- Use the transactional outbox pattern.
- Implement idempotent message handlers.
- Configure retries and dead-letter handling.
- Avoid distributed database/message-broker transactions.
- Use conditional updates for concurrent metadata changes.
- Reconcile incomplete uploads and abandoned operations.

## 7.4 Data Integrity

The service must maintain file integrity using checksums where supported.

SHA-256 is recommended for content integrity verification.

Each upload session must reference a single immutable object key. Once upload completion has been accepted, the original object must not be silently overwritten.

## 7.5 Security

- Use managed identities or equivalent workload identities.
- Never persist SAS or presigned URL credentials in Cosmos DB.
- Never log storage URLs containing access tokens.
- Keep uploaded files isolated in quarantine.
- Use least-privilege storage permissions.
- Enforce HTTPS and configured network restrictions.
- Avoid placing personal information in telemetry.

## 7.6 Maintainability

The business layer must not depend directly on Azure Blob Storage or AWS S3 SDKs.

A provider abstraction must isolate storage-specific implementations.

## 7.7 Observability

All API requests, database operations, message publishing and background processing must support distributed tracing using W3C Trace Context.

---

# 8. API Specification

## 8.1 API Conventions

Base URL:

`https://attachment.example.com/v1`

Recommended resource pattern:

`/{tenantId}/subjects/{subjectId}/attachments`

Including the subject ID in the resource path makes attachment lookup align with the proposed hierarchical Cosmos partition key and avoids unnecessary cross-partition attachment searches.

For tenant-level attachments that do not belong to a specific business subject, use a reserved subject identifier such as `__tenant__`.

All APIs should use:

- JSON request and response bodies.
- UTC timestamps in ISO 8601 format.
- Standard HTTP status codes.
- RFC 9457 Problem Details for errors.
- Idempotency keys for operations that create or initiate state changes.
- ETags for conditional metadata updates where appropriate.

## 8.2 Create Attachment

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments`

**Purpose**

Register a new attachment and return a temporary upload URL.

**Request**

```json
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

`sourceService` and the authenticated actor identity must be captured from trusted identity context, not accepted as trusted request values.

**Response: 201 Created**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "tenantId": "TENANT-0001",
  "subjectId": "EMPLOYEE-10001",
  "status": "AwaitingUpload",
  "fileName": "employee-document.pdf",
  "upload": {
    "method": "PUT",
    "url": "https://storage-provider/temporary-signed-url",
    "expiresAt": "2026-11-21T14:30:00Z",
    "maxBytes": 104857600,
    "completionRequired": true
  }
}
```

The example `maxBytes` represents a configurable upload policy, not a guarantee that every storage provider enforces this limit through its signed URL.

Actual size must be checked after upload.

**Implementation notes**

1. Generate the attachment ID.
2. Generate an opaque storage object key.
3. Create metadata in Cosmos DB.
4. Create an outbox event.
5. Generate the provider-specific upload authorization.
6. Return the upload instructions.

The upload URL must not be stored in Cosmos DB.

## 8.3 Complete Upload

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/complete`

**Purpose**

Confirm that the upload has been completed and request scanning.

**Request**

```json
{
  "uploadSessionId": "UPLOAD-10001",
  "checksum": {
    "algorithm": "SHA256",
    "value": "uploaded-file-checksum"
  }
}
```

**Response: 202 Accepted**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "UploadedPendingScan",
  "message": "Upload completed. File scanning has been queued."
}
```

The service must inspect the object directly before marking the upload complete.

Repeated completion requests must not create duplicate scanning operations.

## 8.4 Get Attachment Metadata

**Endpoint**

`GET /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}`

**Response: 200 OK**

```json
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

The API must not expose internal storage credentials or sensitive object storage paths.

## 8.5 Download Attachment

**Endpoint**

`GET /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/file`

**Purpose**

Provide temporary download access.

**Recommended response: 302 Found**

The API returns a temporary redirect to the provider-generated download URL.

Required response headers:

```http
Location: https://storage-provider/temporary-download-url
Cache-Control: no-store
Pragma: no-cache
```

The API must not stream the file through the application.

For consumers that prefer an explicit response containing the URL, a separate download-link operation can be introduced. The signed URL must be protected and must not appear in logs or traces.

**Conditions**

- Only clean and available files are downloadable.
- Cool-tier files remain downloadable.
- Archived files require restoration first.
- Download authorization must be restricted to the requested object.

## 8.6 Scan Attachment

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/scan`

**Purpose**

Request an initial scan or an authorized re-scan.

**Response: 202 Accepted**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Scanning",
  "message": "Scanning request accepted."
}
```

The system must prevent conflicting scan operations for the same attachment.

## 8.7 Archive Attachment

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/archive`

**Request**

```json
{
  "targetTier": "Cool"
}
```

Supported values:

- `Cool`
- `Archive`

**Response: 202 Accepted**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "operationStatus": "InProgress",
  "currentTier": "Hot",
  "targetTier": "Cool"
}
```

## 8.8 Restore Attachment

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/restore`

**Response: 202 Accepted**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Restoring",
  "message": "Restoration has been queued."
}
```

The attachment metadata endpoint can be used to check restoration progress.

## 8.9 Delete Attachment

**Endpoint**

`DELETE /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}`

**Response: 202 Accepted**

```json
{
  "attachmentId": "ATTACHMENT-10001",
  "status": "Deleting"
}
```

Physical storage deletion will be performed asynchronously.

## 8.10 Upload URL Renewal

**Endpoint**

`POST /v1/{tenantId}/subjects/{subjectId}/attachments/{attachmentId}/upload-url`

This additional endpoint is recommended for long-running uploads or expired upload URLs.

It can issue another temporary URL for the same pending upload session, provided that the session has not been completed or expired.

## 8.11 Events Endpoint Decision

The originally proposed endpoint:

`POST /{tenantId}/attachments/events`

should be removed from the public attachment API.

Attachment lifecycle events must originate from the Attachment Service itself. A consumer should not be able to submit arbitrary events and make them appear as genuine attachment lifecycle changes.

The service will publish events to Azure Service Bus. Consumer subscriptions will be configured independently.

An optional read-only audit/event-history API can be added later if business requirements justify it.

---

# 9. API Error Handling

All errors should follow RFC 9457 Problem Details.

Example:

```json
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

| HTTP status | Scenario |
|---|---|
| 400 | Invalid request |
| 401 | Authentication failure from gateway |
| 403 | Authorization or policy failure |
| 404 | Attachment not found |
| 409 | Invalid lifecycle transition or archived file |
| 410 | Expired attachment resource or upload session |
| 413 | File exceeds configured size limit |
| 415 | Unsupported file type |
| 422 | Invalid attachment metadata |
| 429 | Rate limit exceeded |
| 500 | Unexpected internal error |
| 503 | Temporary dependency failure |

---

# 10. Database Design

## 10.1 Database Technology

Azure Cosmos DB for NoSQL will be used for attachment metadata.

The database will store:

- Attachment metadata.
- Current attachment state.
- Storage provider references.
- Scan results.
- Lifecycle information.
- Outbox event documents.

Actual file content must never be stored in Cosmos DB.

## 10.2 Partition Key Strategy

Recommended hierarchical partition key:

```text
/tenantId
/subjectId
/attachmentId
```

Logical equivalent:

```text
tenantId#subjectId#attachmentId
```

Example:

```text
TENANT-0001
    |
    EMPLOYEE-10001
        |
        ATTACHMENT-10001
```

This provides:

- Efficient point reads when all partition key values are known.
- Efficient prefix-scoped queries by tenant and subject.
- Better distribution of attachments across logical partitions.
- A natural partition boundary for attachment metadata and its outbox events.

It also allows attachment metadata and corresponding outbox records to participate in a Cosmos transactional batch because they share the same complete logical partition key.

A tenant-wide query remains broader than a full point read and should be used selectively.

## 10.3 Attachment Document

Example Cosmos DB document:

```json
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
    "sessionId": "UPLOAD-10001",
    "expiresAt": "2026-11-21T14:30:00Z",
    "completedAt": null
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

The actual physical partition key is defined through the hierarchical key paths, not a JSON property containing a concatenated key.

## 10.4 Outbox Document

Outbox records should be stored in the same Cosmos container as attachment metadata so the two records can be committed atomically.

Example:

```json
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

Outbox records should be immutable after creation and retained for a configurable diagnostic period.

The change-feed processor should only publish documents with `docType = outbox`.

## 10.5 Database Consistency

For every state transition:

1. Read the attachment metadata.
2. Validate the current lifecycle state.
3. Apply an optimistic concurrency check using Cosmos ETag.
4. Update the metadata.
5. Insert the corresponding outbox document.
6. Commit both documents using a transactional batch.

The batch must use the same complete logical partition key.

This prevents a successful metadata update from being committed without its associated event record.

---

# 11. Object Storage Architecture

## 11.1 Storage Abstraction

The service must not directly couple business operations to Azure Blob Storage.

Introduce an object storage abstraction.

Suggested interface responsibilities:

```csharp
public interface IObjectStorageProvider
{
    Task<UploadAuthorization> CreateUploadAuthorizationAsync(
        UploadRequest request,
        CancellationToken cancellationToken);

    Task<ObjectProperties> GetObjectPropertiesAsync(
        ObjectReference reference,
        CancellationToken cancellationToken);

    Task<Stream> OpenReadAsync(
        ObjectReference reference,
        CancellationToken cancellationToken);

    Task<DownloadAuthorization> CreateDownloadAuthorizationAsync(
        ObjectReference reference,
        CancellationToken cancellationToken);

    Task ChangeTierAsync(
        ObjectReference reference,
        StorageTier tier,
        CancellationToken cancellationToken);

    Task RestoreAsync(
        ObjectReference reference,
        CancellationToken cancellationToken);

    Task DeleteAsync(
        ObjectReference reference,
        CancellationToken cancellationToken);
}
```

This is a conceptual contract. Provider-specific implementations can introduce additional operations for multipart uploads and object promotion.

## 11.2 Provider Implementations

| Capability | Azure Blob Storage | AWS S3 |
|---|---|---|
| Upload URL | SAS URL | Presigned URL |
| Download URL | SAS URL | Presigned URL |
| Object metadata | Blob properties | S3 object metadata |
| Storage class | Access tier | Storage class |
| Deletion | Delete Blob | Delete Object |
| Archiving | Archive tier | Glacier storage classes |
| Restoration | Rehydration | Restore Object |

A tenant storage policy can determine which provider handles new attachments.

An attachment must retain its original provider and object reference even if the default provider changes later.

## 11.3 Quarantine and Clean Storage

Use separate logical containers or buckets:

```text
Attachment Storage
    |
    |-- quarantine
    |       |
    |       |-- Newly uploaded files
    |       |-- Files awaiting scanning
    |
    |-- clean
            |
            |-- Successfully scanned files
            |-- Downloadable attachments
```

Recommended processing:

1. Upload to quarantine.
2. Verify uploaded object.
3. Scan the file.
4. Promote clean files to clean storage.
5. Persist the final object reference and state.
6. Delete the quarantine copy.

Rejected files must never be promoted to clean storage.

For larger files, provider-side copy operations should be preferred over downloading and re-uploading through the Function.

---

# 12. Asynchronous Processing Architecture

## 12.1 Azure Service Bus

Use two logical messaging capabilities:

**Attachment Commands**

Used for internal background operations.

Examples:

- ScanAttachment
- ArchiveAttachment
- RestoreAttachment
- DeleteAttachment

**Attachment Events**

Used for publishing lifecycle events to consuming microservices.

Examples:

- AttachmentAvailable
- AttachmentRejected
- AttachmentArchived
- AttachmentDeleted

Suggested topology:

```text
Azure Service Bus
    |
    |-- attachment-commands
    |       |
    |       |-- scan subscription
    |       |-- archive subscription
    |       |-- restore subscription
    |       |-- delete subscription
    |
    |-- attachment-events
            |
            |-- employee-service subscription
            |-- invoice-service subscription
            |-- document-service subscription
```

Each consumer should have its own subscription so that one consumer's processing failure does not prevent other consumers from receiving events.

## 12.2 Transactional Outbox Pattern

A direct Cosmos DB write followed by a Service Bus publish introduces a consistency problem.

For example:

1. Cosmos DB successfully updates attachment metadata.
2. Service Bus becomes unavailable.
3. Event publication fails.
4. The attachment state changes, but downstream consumers never receive the event.

To avoid this, use the transactional outbox pattern.

```mermaid
sequenceDiagram
    participant API as Attachment API
    participant DB as Cosmos DB
    participant CF as Change Feed
    participant SB as Service Bus
    participant FN as Azure Function

    API->>DB: Transactional batch
    Note over DB: Update attachment + create outbox event
    DB-->>API: Commit successful

    API-->>API: Return accepted response

    DB->>CF: Detect outbox document
    CF->>SB: Publish message
    SB->>FN: Deliver message
    FN->>FN: Process command
```

The change-feed publisher must tolerate duplicate deliveries.

Use the outbox event ID as the Service Bus `MessageId`, enable duplicate detection where appropriate and implement consumer-side idempotency.

Duplicate detection is an additional protection, not a replacement for idempotent processing.

## 12.3 Message Envelope

Use a versioned integration-event contract, preferably based on CloudEvents conventions.

Example:

```json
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

The trace context should additionally be propagated through Service Bus application properties.

Messages must not contain:

- Actual file content.
- SAS URLs.
- Presigned URLs.
- Access tokens.
- Credentials.
- Unnecessary personal information.

## 12.4 Delivery Guarantees

Assume at-least-once message delivery.

Every consumer must:

- Handle duplicate events.
- Validate the event version.
- Track processed event IDs where required.
- Handle retries.
- Move repeatedly failing messages to the DLQ.
- Support controlled DLQ replay.

Do not assume exactly-once processing across Cosmos DB and Service Bus.

Use message sessions only when strict ordering of operations for the same attachment is required. Otherwise, state validation and ETag-based concurrency control should handle competing operations.

---

# 13. Azure Functions Design

## 13.1 Function Responsibilities

| Function | Trigger | Responsibility |
|---|---|---|
| Outbox Publisher | Cosmos DB Change Feed | Publish outbox records to Service Bus |
| Scan Processor | Service Bus | Execute attachment scanning |
| Archive Processor | Service Bus | Change storage tier |
| Restore Processor | Service Bus | Restore archived attachment |
| Delete Processor | Service Bus | Remove object and complete deletion |
| Upload Expiration Processor | Timer | Expire incomplete upload sessions |
| Storage Reconciliation Processor | Timer / Storage Events | Detect incomplete or inconsistent storage operations |

The Functions application should use the .NET isolated worker model.

## 13.2 Scan Processing

The recommended scan flow:

1. Receive a scan command.
2. Retrieve attachment metadata.
3. Validate attachment state and object reference.
4. Retrieve the file from quarantine storage.
5. Validate file signatures and actual content.
6. Execute malware scanning.
7. If clean, promote the object to clean storage.
8. Update Cosmos DB to `Available`.
9. Create the corresponding outbox event.
10. Complete the Service Bus message.

For malicious or unsupported files:

- Do not promote the object.
- Update the scan result.
- Retain or delete the quarantined file according to policy.
- Publish the appropriate event.

## 13.3 Do We Need Durable Functions?

**Recommendation: Do not use Durable Functions in the initial implementation.**

The current operations are independent asynchronous jobs:

- Scanning
- Archiving
- Restoring
- Deleting
- Upload expiration

These operations can be implemented using normal Service Bus-triggered Azure Functions.

Durable Functions introduce additional orchestration state and operational complexity that are not presently justified.

Use Durable Functions later when requirements include:

- Multi-stage workflows with conditional branches.
- Long-running workflows waiting for external events.
- Complex orchestration with multiple dependent services.
- Compensation and recovery across multiple operations.
- Long-running business processes that require durable timers.

For the current design, Service Bus plus idempotent Functions and Cosmos DB state transitions are sufficient.

---

# 14. Archiving and Storage Lifecycle

## 14.1 Hot to Cool

Cool storage is appropriate for attachments that are accessed infrequently but must remain available for immediate access.

This transition should normally be handled through the storage provider API.

## 14.2 Hot to Archive

Archive storage is suitable for long-term retention where immediate access is not required.

Important: Azure Archive is an offline tier. An archived blob cannot be downloaded directly. It must first be rehydrated into an online tier.

Restoration can take several hours and may take up to approximately 15 hours under standard-priority rehydration for eligible blobs.

Therefore:

- Use Cool when files need to remain immediately accessible.
- Use Archive when delayed restoration is acceptable.
- Return an appropriate restoration-required response when an archived file is requested.

The AWS storage abstraction must map equivalent concepts carefully because S3 storage classes have different retrieval characteristics.

## 14.3 Automated Lifecycle Policies

Storage lifecycle management should be considered for predictable retention transitions.

For example:

```text
Hot
 |
 | After 30 days without qualifying access
 v
Cool
 |
 | After 180 days
 v
Archive
 |
 | After retention expiry
 v
Delete
```

These values are examples only. Actual retention periods must be configurable and should be agreed with business and compliance requirements.

---

# 15. Performance, Latency and Throughput

The file transfer operation is handled by object storage. Therefore, API performance and file-transfer performance must be measured independently.

The following values are proposed initial engineering targets, not guaranteed cloud-provider SLAs.

## 15.1 API Latency Targets

| Operation | Target P95 | Target P99 |
|---|---:|---:|
| Create attachment | 300 ms | 750 ms |
| Get metadata | 150 ms | 400 ms |
| Generate download authorization | 300 ms | 750 ms |
| Complete upload | 500 ms | 1,000 ms |
| Initiate scan | 300 ms | 750 ms |
| Initiate archive | 300 ms | 750 ms |
| Initiate restore | 300 ms | 750 ms |
| Initiate delete | 300 ms | 750 ms |

These measurements exclude the actual upload, download, archive rehydration and malware-scanning duration.

## 15.2 Async Processing Targets

| Operation | Proposed target |
|---|---|
| Outbox-to-Service-Bus publication | P95 under 5 seconds |
| Command pickup under normal load | P95 under 5 seconds |
| Scan completion | Establish size-based targets through benchmarking |
| Metadata update after completed scan | Within 5 seconds of scan completion |
| Tier transition | Provider-dependent; report actual completion |
| Archive restoration | Provider-dependent; report actual completion |

Scanning latency must be benchmarked against representative file sizes and types. A single latency target across all file sizes would be misleading.

## 15.3 Initial Capacity Planning

For the first production-capacity exercise, consider this planning envelope:

| Metric | Initial target |
|---|---:|
| Metadata API sustained throughput | 100 requests/second |
| Metadata API burst throughput | 300 requests/second |
| Concurrent upload/download sessions | 1,000 |
| Concurrent scan jobs | Configurable and resource-bounded |
| Background processing | Independent horizontal scaling |

These are initial test targets, not claims about verified platform capacity.

File-transfer throughput must be calculated separately based on:

- Average file size.
- Maximum file size.
- Concurrent transfers.
- Storage account limits.
- Storage region.
- Client network bandwidth.
- Provider performance and quotas.

## 15.4 Cosmos DB Throughput

Cosmos DB throughput should be established through representative load tests.

Recommended approach:

- Start with autoscale RU/s.
- Measure RU consumption for each API operation.
- Optimize indexing policies.
- Avoid unnecessary cross-partition queries.
- Monitor throttling responses.
- Review hot logical partitions.
- Scale RU/s according to actual workload.

Do not assign a fixed RU/s value without an expected document size, request rate and indexing strategy.

---

# 16. Concurrency and Idempotency

Concurrency is important because multiple microservices may reference or operate on the same attachment.

## 16.1 Optimistic Concurrency

Use Cosmos DB ETags and conditional updates.

Example:

Two consumers request archiving and deletion at the same time.

Only one valid state transition should succeed. The other operation must detect the state change and return an appropriate conflict response or be safely handled as an idempotent duplicate.

## 16.2 Idempotency

Recommended operations requiring idempotency:

- Create attachment.
- Complete upload.
- Request scan.
- Archive attachment.
- Restore attachment.
- Delete attachment.

Use the `Idempotency-Key` request header.

The service should persist the relationship between the idempotency key, request scope, result and resulting attachment or operation identifier.

Repeated requests with the same key and same request intent should return the original result.

## 16.3 Upload Concurrency

An attachment should have only one active upload session.

Use:

- Unique object keys.
- Short-lived upload authorization.
- Upload-session validation.
- Object version or ETag checks.
- Completion-state validation.

An upload session must not be allowed to overwrite a completed attachment.

## 16.4 Scan Concurrency

Only one active scan operation should be permitted per attachment version.

A repeated scan request should either return the existing scan operation or initiate a new authorized scan after the previous operation finishes.

## 16.5 Worker Concurrency

Service Bus worker concurrency must be configurable.

Scanning is comparatively CPU- and memory-intensive. Do not process unlimited messages per Function instance.

Use bounded parallel execution based on:

- Available CPU.
- Available memory.
- File size.
- Scanner capacity.
- Storage bandwidth.

Monitor queue length and oldest-message age to determine when additional workers are required.

---

# 17. Reliability and Failure Handling

## 17.1 Retry Strategy

Use retry policies for transient errors such as:

- Temporary Cosmos DB failures.
- Service Bus connectivity issues.
- Storage throttling.
- Temporary scanner unavailability.
- Network timeouts.

Use exponential backoff with jitter.

Do not retry permanent failures such as invalid file type or a confirmed malware detection.

## 17.2 Dead-Letter Queue

Messages that exceed their retry limit should be moved to the appropriate DLQ.

The DLQ process should capture:

- Message ID.
- Event type.
- Attachment ID.
- Tenant ID.
- Failure category.
- Error details.
- Retry count.
- Original trace context.

Provide monitoring and controlled reprocessing.

## 17.3 Incomplete Upload Reconciliation

The system must handle cases where:

- Metadata was created but the file was never uploaded.
- The file was uploaded but completion was never called.
- Upload authorization expired.
- Storage upload succeeded but the completion request timed out.

A scheduled reconciliation process should identify these conditions.

Incomplete uploads should expire based on a configurable policy.

## 17.4 Storage and Database Inconsistency

Because Cosmos DB and object storage do not share a distributed transaction, the system must tolerate partial failures.

For example, scanning may promote a file successfully, but the Cosmos DB state update may fail.

Use immutable object versions, idempotent promotion and deletion operations, and periodic reconciliation to repair inconsistent states.

---

# 18. Security and Logging Compliance

## 18.1 Signed URL Security

Upload and download URLs are temporary bearer credentials.

Recommended initial expiration policies:

| URL type | Suggested validity |
|---|---|
| Upload | 10–15 minutes |
| Download | 2–5 minutes |

Final values must account for file size and expected network conditions.

For Azure, prefer User Delegation SAS signed using Microsoft Entra credentials and managed identity.

For AWS, use presigned S3 requests using the service's workload identity.

Use single-object permissions and minimum required operations.

## 18.2 Data Logging Classification

Never log:

- SAS tokens.
- Presigned URLs.
- Authorization headers.
- Access tokens.
- File content.
- Storage credentials.
- Unnecessary personal information.

Treat tenant identifiers, subject identifiers, attachment identifiers and file hashes according to the organization's data classification policy.

Use structured logging and avoid placing high-cardinality identifiers in metric dimensions.

## 18.3 Audit Logging

Important attachment operations should have an auditable record:

- Attachment created.
- Upload completed.
- Download URL issued.
- Scan completed.
- Archive requested.
- Restore requested.
- Attachment deleted.

Distinguish between `DownloadUrlIssued` and an actual successful download. Issuing a URL does not prove that the file was downloaded.

Actual storage read activity can be observed separately through provider-level data-plane logs.

---

# 19. OpenTelemetry and Distributed Tracing

Observability must cover the entire request lifecycle.

## 19.1 Trace Propagation

Use W3C Trace Context.

Important headers:

```http
traceparent
tracestate
```

Propagation must work across:

1. Calling microservice.
2. API Gateway.
3. Attachment API.
4. Cosmos DB operations.
5. Cosmos change-feed publisher.
6. Azure Service Bus.
7. Azure Functions.
8. Object storage operations.
9. Scanning engine.

For asynchronous messages, preserve the originating trace context in Service Bus application properties and create the appropriate consumer spans.

## 19.2 Activity Sources

Suggested activity sources:

```text
Platform.Attachment.Api
Platform.Attachment.Application
Platform.Attachment.Infrastructure
Platform.Attachment.Worker
Platform.Attachment.Scanner
```

## 19.3 Metrics

Recommended metrics:

| Metric | Purpose |
|---|---|
| attachment_api_request_duration | API latency |
| attachment_created_total | Attachment creation volume |
| attachment_upload_completed_total | Upload completion volume |
| attachment_download_url_issued_total | Download authorization volume |
| attachment_file_size_bytes | File-size distribution |
| attachment_scan_duration | Scanning performance |
| attachment_scan_failed_total | Scan errors |
| attachment_scan_malicious_total | Malware detection |
| attachment_archive_duration | Archiving performance |
| attachment_restore_duration | Restoration performance |
| attachment_queue_depth | Pending background operations |
| attachment_oldest_message_age | Queue processing delay |
| attachment_outbox_lag | Event publication delay |
| attachment_dlq_messages | Failed background messages |
| attachment_cosmos_ru_consumed | Database consumption |

## 19.4 Structured Logs

Every log entry should provide relevant information such as:

- Timestamp.
- Severity.
- Service name.
- Environment.
- Operation.
- Trace ID.
- Span ID.
- Correlation ID.
- Attachment operation outcome.
- Error category.
- Dependency name.

Keep sensitive values out of logs.

Retention, access control, data masking and export must follow the organization's logging and compliance requirements.

---

# 20. Deployment and Infrastructure Considerations

## 20.1 Application Hosting

**Attachment API**

Use a stateless ASP.NET Core Minimal API deployment. Azure Container Apps or Azure App Service can host the API, depending on the organization's existing platform conventions.

**Background Processing**

Use Azure Functions on the .NET isolated worker model.

.NET 11 is supported by Azure Functions 4.x isolated workers. For Linux deployments targeting .NET 10 or later, use an appropriate supported hosting plan such as Flex Consumption rather than the legacy Linux Consumption plan.

## 20.2 Infrastructure Components

Recommended initial Azure infrastructure:

```text
Resource Group
    |
    |-- Attachment API
    |
    |-- Azure Functions App
    |
    |-- Azure Cosmos DB
    |       |
    |       |-- Attachments Container
    |       |-- Change Feed Lease Container
    |
    |-- Azure Service Bus
    |       |
    |       |-- Attachment Commands
    |       |-- Attachment Events
    |       |-- Dead Letter Queues
    |
    |-- Azure Blob Storage
    |       |
    |       |-- Quarantine Container
    |       |-- Clean Container
    |
    |-- Key Vault
    |
    |-- OpenTelemetry Exporter / Observability Backend
```

The AWS provider can be introduced using an additional storage implementation without changing the attachment domain model.

## 20.3 Identity and Secrets

Use:

- Managed Identity for Azure dependencies.
- Workload identity or equivalent short-lived credentials for external cloud access.
- Key Vault for secrets that cannot be eliminated through workload identity.
- Separate identities for API and background processors.
- Least-privilege role assignments.

## 20.4 Network

Where supported by the consuming services, prefer private network connectivity to platform dependencies.

For direct object uploads and downloads, network connectivity must also permit the consuming service to reach the selected storage endpoint.

Cross-cloud deployments may require explicit private connectivity or carefully restricted HTTPS access.

---

# 21. Cost Optimization

The proposed service should reduce costs through the following mechanisms:

**1. No repeated file uploads**

Microservices persist an attachment reference instead of storing duplicate files.

**2. Direct storage transfer**

The API does not pay the compute and bandwidth cost of proxying every upload and download.

**3. Shared scanning**

Scanning logic and infrastructure are managed centrally.

**4. Storage lifecycle**

Frequently accessed files remain in Hot storage, while older files move to Cool or Archive based on policy.

**5. Asynchronous workers**

Background processing scales according to queue demand rather than maintaining unnecessarily large API instances.

**6. Metadata optimization**

Cosmos DB stores metadata only, avoiding expensive file-content storage and retrieval.

The business benefit must also be compared against the operational cost of centralized storage, scanning and cross-service access. The Attachment Service becomes a shared critical platform dependency and must be provisioned accordingly.

---

# 22. Key Architectural Decisions

| Decision | Recommendation | Reason |
|---|---|---|
| API technology | .NET 11 Minimal API | Lightweight control-plane API |
| Background processing | .NET 11 Azure Functions isolated worker | Independently scalable processing |
| Durable Functions | Not required initially | Current operations are independent queue-driven jobs |
| Messaging | Azure Service Bus | Reliable asynchronous processing and fan-out |
| Event consistency | Cosmos transactional outbox | Avoid lost integration events |
| Metadata | Cosmos DB | Scalable metadata repository |
| Partitioning | Tenant → Subject → Attachment | Efficient lookup and distribution |
| File storage | Azure Blob / AWS S3 abstraction | Provider independence |
| Upload mechanism | SAS / Presigned URL | Direct client-to-storage transfer |
| Scan strategy | Pluggable scanner | Centralized, replaceable scanning |
| File availability | Only after successful scan | Prevent unsafe downloads |
| Archive | Asynchronous storage-tier operation | Cost optimization |
| Concurrency | ETag + idempotency | Safe concurrent operations |
| Observability | OpenTelemetry | End-to-end tracing and metrics |

---

# 23. Implementation Phases

## Phase 1: Core Attachment Management

Implement:

- Minimal API.
- Cosmos DB metadata repository.
- Tenant and subject-based resource model.
- Azure Blob Storage provider.
- SAS generation.
- Direct upload and download.
- Upload completion.
- Basic deletion.
- OpenTelemetry.

## Phase 2: Scanning and Event Processing

Implement:

- Quarantine and clean storage.
- Malware scanner abstraction.
- Azure Functions scan processor.
- Azure Service Bus commands and events.
- Transactional outbox.
- Idempotent message handling.
- DLQ monitoring.

## Phase 3: Storage Lifecycle

Implement:

- Cool-tier migration.
- Archive operations.
- Restoration.
- Upload expiration.
- Automated cleanup.
- Storage reconciliation.

## Phase 4: Production Hardening

Implement:

- Load testing.
- Tenant quotas and rate limits.
- Advanced concurrency controls.
- Disaster recovery.
- Retention and audit controls.
- Monitoring dashboards.
- Operational alerting.

## Phase 5: Additional Cloud Providers

Introduce:

- AWS S3 provider.
- Presigned upload and download URLs.
- S3 lifecycle policies.
- AWS storage-class mapping.
- Cross-provider operational monitoring.

---

# 24. Outstanding Design Decisions

The following decisions should be finalized during detailed design and implementation.

| Topic | Proposed direction |
|---|---|
| Initial maximum file size | Configurable; establish a limit based on scanner capability |
| Supported formats | Tenant/platform configurable allowlist |
| Default upload URL expiry | 10–15 minutes |
| Default download URL expiry | 2–5 minutes |
| Default upload completion window | Configurable per upload policy |
| Scan failure | Keep file unavailable; retry or quarantine |
| Malware detection | Keep file quarantined and mark rejected |
| Unfinished upload | Expire and clean up |
| Archive retention | Configurable policy |
| Deleted metadata | Retain tombstone for defined audit period |
| Attachment sharing | Multiple microservices reference the same attachment ID |
| Storage provider selection | Tenant-level or platform-level storage policy |
| Download audit | Record authorization issuance separately from actual storage reads |
| Cross-cloud migration | Separate migration workflow, not automatic during normal access |

---

# 25. Final Architecture Recommendation

The Centralized Attachment Service should be implemented as a platform-level microservice with a thin HTTP control plane and an event-driven background-processing layer.

Its most important design characteristic is that **attachment metadata and actual file content must have separate responsibilities**.

Cosmos DB manages metadata and lifecycle state. Object storage manages file content. Azure Service Bus distributes commands and events. Azure Functions perform asynchronous operations. The storage abstraction keeps the domain independent of Azure Blob Storage or AWS S3.

This architecture provides a common attachment capability for all consuming microservices, avoids unnecessary file duplication, centralizes scanning and lifecycle policies, and creates a foundation for future cloud-provider expansion.

The initial implementation should prioritize Azure Blob Storage, Cosmos DB, Service Bus and ordinary Azure Functions. Durable Functions and multi-cloud deployment can be introduced when actual business requirements justify their additional complexity.
