## ClientSettings

Client-level settings such as communication preferences and opt-outs.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| client_uid | The unique identifier (UID) of the client. | string | Yes |
| client_id | The numeric client ID (internal identifier). | integer,null |  |
| opt_out_transactional_sms | The opt out status of the client for transactional SMS messages. | boolean |  |
| preferred_language | The client's preferred language code (e.g., "en", "he", "es"). Can be null if not set. | string |  |
| effective_language | The effective language used for the client, taking into account business defaults if preferred_language is not set. | string |  |
| created_at | The date and time when the client settings were created, in ISO 8601 format. | string | Yes |
| updated_at | The date and time when the client settings were last updated, in ISO 8601 format. | string | Yes |

## Example

JSON

```json
{
  "client_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "client_id": 12345678,
  "opt_out_transactional_sms": true,
  "preferred_language": "en",
  "effective_language": "en",
  "created_at": "2021-07-20T14:00:00Z",
  "updated_at": "2021-07-20T14:00:00Z"
}
```