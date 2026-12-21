## OnlineProfile

Online profile configuration for a business. Contains settings for client-facing features like supported languages and privacy policy used by the Client Portal. This is a singleton resource - each business has at most one online profile.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the online profile record. | string |  |
| business_uid | Unique identifier of the business that owns this online profile. | string |  |
| supported_languages | List of ISO 639-1 language/locale codes supported by the business for client-facing content (e.g., ["en", "es", "en-GB"]). | array of strings |  |
| privacy_policy_url | External URL to the business's privacy policy page (e.g., "https://example.com/privacy"). Null if not configured. | string |  |
| created_at | The date and time when the online profile was created, in ISO 8601 format. | string |  |
| updated_at | The date and time when the online profile was last updated, in ISO 8601 format. | string |  |

## Example

JSON

```json
{
  "uid": "abc123",
  "business_uid": "d290f1ee26c54",
  "supported_languages": [
    "en",
    "es"
  ],
  "privacy_policy_url": "https://example.com/privacy",
  "created_at": "2026-01-12T10:30:00Z",
  "updated_at": "2026-01-12T10:30:00Z"
}
```