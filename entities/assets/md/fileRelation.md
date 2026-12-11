## FileRelation

Represents a relationship between a file and a business entity (e.g., invoice, message, meeting). This allows files to be attached to various entities across the platform. When a file has at least one active relation, its status becomes 'linked' and it is protected from cleanup jobs.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the file-entity relation record (e.g., "rel_123abc"). | string | Yes |
| file_uid | Unique identifier of the file being linked (e.g., "file_456def"). Must reference an existing file with status 'scanned', 'uploaded', or 'linked'. | string | Yes |
| entity_type | Type of entity the file is attached to. **message**: Email message. **invoice**: Invoice document. **payment**: Payment record. **meeting**: Scheduled meeting/appointment. **estimate**: Estimate/quote document. | string (enum: `message`, `invoice`, `payment`, `meeting`, `estimate`) | Yes |
| entity_uid | Unique identifier of the entity the file is attached to (e.g., "inv_789xyz" for an invoice, "msg_123abc" for a message). | string | Yes |
| business_uid | Unique identifier of the business that owns both the file and the entity (e.g., "biz_456xyz"). Inherited from the file record. | string | Yes |
| client_uid | Unique identifier of the client associated with this relation, if applicable (e.g., "client_789abc"). Used for client-specific files like uploaded documents or images. Null for business-level files. | string |  |
| created_at | Timestamp when the relation was created, in ISO 8601 format (e.g., "2026-01-27T10:35:00Z"). | string | Yes |
| updated_at | Timestamp when the relation was last updated, in ISO 8601 format (e.g., "2026-01-27T10:35:30Z"). | string | Yes |
| deleted_at | Timestamp when the relation was soft deleted, in ISO 8601 format (e.g., "2026-01-27T12:00:00Z"). Null if the relation is still active. When all relations for a file are deleted, the file may become eligible for cleanup. | string |  |
| file | Details of the linked file, included when relations are fetched by entity. Omitted on relation creation. | object |  |

### File Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| name | Original filename including extension (e.g., "invoice_2026_Q1.pdf"). | string |  |
| status | Current processing status of the linked file. | string (enum: `pending`, `scanning`, `scanned`, `uploaded`, `infected`, `failed`, `linked`, `deleted`) |  |
| content_type | MIME type of the linked file (e.g., "application/pdf", "image/jpeg"). | string |  |
| size | File size in bytes (e.g., 2048576). | integer |  |
| url | Pre-signed S3 URL for downloading the original file. Null for pending/infected files. | string |  |
| thumbnail_url | Pre-signed S3 URL for the thumbnail scaled to 400px height, with width following the source's aspect ratio (never upscaled). Available for images and, as a poster frame, for videos, after successful processing. Null for other file types or pending uploads. | string |  |
| thumbnail_small_url | Pre-signed S3 URL for the thumbnail scaled to 150px height, with width following the source's aspect ratio (never upscaled). Available for images and, as a poster frame, for videos, after successful processing. Null for other file types or pending uploads. | string |  |
| metadata | Optional JSON object containing arbitrary key-value pairs for additional file metadata. | object |  |
| created_at | Timestamp when the file record was created, in ISO 8601 format. | string |  |
| updated_at | Timestamp when the file record was last updated, in ISO 8601 format. | string |  |

## Example

JSON

```json
{
  "uid": "rel_abc123def456",
  "file_uid": "file_789xyz",
  "entity_type": "invoice",
  "entity_uid": "inv_456abc",
  "business_uid": "biz_123xyz",
  "client_uid": "client_789def",
  "created_at": "2026-01-27T10:35:00Z",
  "updated_at": "2026-01-27T10:35:00Z",
  "deleted_at": null,
  "file": {
    "name": "invoice_2026_Q1.pdf",
    "status": "linked",
    "content_type": "application/pdf",
    "size": 2048576,
    "url": "https://s3.amazonaws.com/files-bucket/biz_123xyz/2026/01/27/file_789xyz/original?signature=abc123...",
    "thumbnail_url": "https://s3.amazonaws.com/files-bucket/biz_123xyz/2026/01/27/file_789xyz/thumb_400.jpg?signature=def456...",
    "thumbnail_small_url": "https://s3.amazonaws.com/files-bucket/biz_123xyz/2026/01/27/file_789xyz/thumb_150.jpg?signature=ghi789...",
    "metadata": {
      "source": "chat"
    },
    "created_at": "2026-01-27T10:30:00Z",
    "updated_at": "2026-01-27T10:30:45Z"
  }
}
```