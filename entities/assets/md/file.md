## File

Represents a file uploaded to the platform. Files go through an asynchronous processing pipeline including virus scanning, S3 storage, and thumbnail generation. Content deduplication via SHA-256 fingerprinting ensures efficient storage within each business.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the file record (e.g., "file_123"). | string | Yes |
| business_uid | Unique identifier of the business that owns this file (e.g., "biz_456"). | string | Yes |
| name | Original filename including extension (e.g., "document.pdf", "photo.jpg"). Maximum length is 255 characters. | string | Yes |
| content_type | MIME type of the uploaded file. One of the allowed types: image/jpeg, image/png, image/gif, image/webp, image/svg+xml, application/pdf, application/msword, application/vnd.openxmlformats-officedocument.wordprocessingml.document (.docx), application/vnd.ms-excel, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet (.xlsx), application/vnd.ms-powerpoint, application/vnd.openxmlformats-officedocument.presentationml.presentation (.pptx), text/plain, text/csv, video/mp4, video/webm, video/quicktime (.mov), audio/mpeg, audio/wav, application/zip (e.g., "application/pdf", "image/jpeg"). | string (enum: `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/svg+xml`, `application/pdf`, `application/msword`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `application/vnd.ms-excel`, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, `application/vnd.ms-powerpoint`, `application/vnd.openxmlformats-officedocument.presentationml.presentation`, `text/plain`, `text/csv`, `video/mp4`, `video/webm`, `video/quicktime`, `audio/mpeg`, `audio/wav`, `application/zip`) | Yes |
| size_bytes | File size in bytes. Maximum allowed size is 104857600 bytes (100MB). | integer | Yes |
| content_hash | SHA-256 fingerprint (64-character hexadecimal string) used for content deduplication within the same business. Files with identical content_hash skip redundant processing (e.g., "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"). | string |  |
| status | Current processing status of the file. **pending**: Upload received, virus scan queued. **scanning**: Virus scan in progress. **scanned**: Virus scan passed, awaiting S3 upload. **uploaded**: S3 upload complete, thumbnails generated if applicable. **infected**: Malware detected, file marked for deletion. **failed**: Processing error occurred (scan or upload failure). **linked**: File has active entity relations. **deleted**: Soft deleted. The file's S3 objects (original and thumbnails) are removed immediately; the record is retained as soft-deleted and excluded from all reads.<br /><br />A background job also purges files automatically: any file stuck in 'pending' or 'scanning' for more than 2 hours, and any 'uploaded' file with no active relation for more than 5 hours, are soft-deleted the same way. Link a file promptly after upload to keep it from being purged. | string (enum: `pending`, `scanning`, `scanned`, `uploaded`, `infected`, `failed`, `linked`, `deleted`) | Yes |
| metadata | Optional JSON object containing arbitrary key-value pairs for additional file metadata (e.g., {"source": "chat", "uploaded_by_name": "John Doe"}). | object |  |
| url | Pre-signed S3 URL for downloading the original file. Available when status is 'uploaded' or 'linked'. Null for pending/failed files (e.g., "https://s3.amazonaws.com/files-bucket/path/to/original?signature=..."). | string |  |
| thumbnail_url | Pre-signed S3 URL for the thumbnail scaled to 400px height, with width following the source's aspect ratio (never upscaled). Available for images and, as a poster frame, for videos, after successful processing. Null for other file types or pending uploads (e.g., "https://s3.amazonaws.com/files-bucket/path/to/thumb_400.jpg?signature=..."). | string |  |
| thumbnail_small_url | Pre-signed S3 URL for the thumbnail scaled to 150px height, with width following the source's aspect ratio (never upscaled). Available for images and, as a poster frame, for videos, after successful processing. Null for other file types or pending uploads (e.g., "https://s3.amazonaws.com/files-bucket/path/to/thumb_150.jpg?signature=..."). | string |  |
| created_by | Type of actor who created this file. **staff**: Uploaded by a staff member. **client**: Uploaded by a client. | string (enum: `staff`, `client`) | Yes |
| created_by_uid | Unique identifier of the staff member or client who uploaded this file (e.g., "staff_789", "client_456"). | string | Yes |
| created_at | Timestamp when the file record was created, in ISO 8601 format (e.g., "2026-01-27T10:30:00Z"). | string | Yes |
| updated_at | Timestamp when the file record was last updated, in ISO 8601 format (e.g., "2026-01-27T11:00:00Z"). | string | Yes |
| deleted_at | Timestamp when the file was soft deleted, in ISO 8601 format (e.g., "2026-01-27T12:00:00Z"). Null if not deleted. On deletion the file's S3 objects (including thumbnails) are removed immediately; the record is retained as soft-deleted. | string |  |

## Example

JSON

```json
{
  "uid": "file_123abc456def",
  "business_uid": "biz_789xyz",
  "name": "invoice_2026_Q1.pdf",
  "content_type": "application/pdf",
  "size_bytes": 2048576,
  "content_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "status": "uploaded",
  "metadata": {
    "source": "chat",
    "conversation_id": "conv_123"
  },
  "url": "https://s3.amazonaws.com/files-bucket/biz_789xyz/2026/01/27/file_123abc456def/original?signature=abc123...",
  "thumbnail_url": "https://s3.amazonaws.com/files-bucket/biz_789xyz/2026/01/27/file_123abc456def/thumb_400.jpg?signature=def456...",
  "thumbnail_small_url": "https://s3.amazonaws.com/files-bucket/biz_789xyz/2026/01/27/file_123abc456def/thumb_150.jpg?signature=ghi789...",
  "created_by": "staff",
  "created_by_uid": "staff_456xyz",
  "created_at": "2026-01-27T10:30:00Z",
  "updated_at": "2026-01-27T10:30:45Z",
  "deleted_at": null
}
```