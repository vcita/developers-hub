## Client Note

Represents a note belonging to a client matter. Notes can optionally be associated with other entities like documents, payments, or meetings through entity_uid and entity_type fields.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the note record | string |  |
| business_uid | Unique identifier of the business that owns this note | string |  |
| matter_uid | Unique identifier of the client matter this note belongs to | string | Yes |
| content | The HTML or text content of the note. May contain HTML markup for rich text formatting (e.g., "<div>some note here</div>"). Can be empty. At least one of title or content must be provided. | string |  |
| title | Title for the note. Provides a brief heading or subject line for the note content. At least one of title or content must be provided. | string |  |
| staff_uid | Unique identifier of the staff member who created this note | string |  |
| entity_uid | Unique identifier of the entity this note is associated with (e.g., document, payment, meeting). Null if the note is not linked to any specific entity. | string |  |
| entity_type | Type of entity this note is associated with. Possible values: document (note linked to a document), payment (note linked to a payment), meeting (note linked to a meeting). Null if the note is not linked to any specific entity. | string (enum: `document`, `payment`, `meeting`) |  |
| entity_title | Title of the associated entity. Provides the display name of the linked document, payment, or meeting without requiring an additional API call. Null if the note is not linked to any specific entity. | string |  |
| summary | AI-generated summary of the note content. Null if summary has not been generated yet (status: null, in_progress, skipped, or failed). Present and up-to-date when status is generated. | string |  |
| summary_status | Status of the AI summary generation process. Possible values: in_progress (summary is currently being generated, wait before retrying), generated (summary completed successfully and is up-to-date), skipped (summary generation was not performed - user requested skip, content too short, or AI rejected), failed (error during generation). Null indicates a legacy note created before this feature or a note that hasn't been evaluated for summary generation yet. | string (enum: `in_progress`, `generated`, `skipped`, `failed`) |  |
| capabilities | The requesting staff member's capabilities on this note, computed server-side. Output-only; clients should render UI (read-only state, hidden actions) from these flags rather than re-deriving permission rules. Extensible — additional action capabilities may be added over time without breaking existing clients. | object |  |
| created_at | The date and time when the note was created, in ISO 8601 format | string |  |
| updated_at | The date and time when the note was last updated, in ISO 8601 format | string |  |

### Capabilities Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| update | Whether the requesting staff member may edit this note. When false, an update request is rejected with HTTP 403. Derived from the note edit rules: note author, organization-wide activity access, marketing permissions, or staff on the related entity. | boolean |  |
| delete | Whether the requesting staff member may delete this note. When false, a delete request is rejected with HTTP 403. Uses the same rules as update. | boolean |  |

## Example

JSON

```json
{
  "uid": "197om8659kkgq6pm",
  "business_uid": "d290f1ee26c54",
  "matter_uid": "you37bj7mnbv372g",
  "content": "<div>some note here</div>",
  "title": "Follow-up discussion",
  "staff_uid": "ctxr1h6y69d46vaj",
  "entity_uid": "25p7fdsyg887ttn9",
  "entity_type": "meeting",
  "entity_title": "Quick one",
  "summary": "Brief discussion about scheduling matters",
  "summary_status": "generated",
  "capabilities": {
    "update": true,
    "delete": true
  },
  "created_at": "2026-04-01T07:00:23Z",
  "updated_at": "2026-04-01T07:00:23Z"
}
```