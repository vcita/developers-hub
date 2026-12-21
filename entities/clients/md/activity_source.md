## Activity Source

An ActivitySource tells where an activity came from, for example a client, an appointment or a payment. Any entity can reference an ActivitySource. One ActivitySource can be referenced by more than one activity.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the ActivitySource entity. | string | Yes |
| business_uid | The unique identifier of the business that owns the ActivitySource. | string | Yes |
| source_name | The name of the source the activity came from. A free string, not an enum: integrations, apps and businesses write their own values (e.g., "initiated_by_staff", "website", "client_portal", "automatic_messages", "campaign", "automation", "api", "call", "rwg_redirect", "AI Receptionist", "square", "unknown"). | string |  |
| source_channel | The channel inside the source, for example the widget or the medium. A free string, not an enum: integrations and businesses write their own values (e.g., "scheduler_widget", "contact_form", "client_portal_widget", "email", "sms", "csv_import", "manual_contact", "square", "Paid Search"). Most sources have no channel. | string |  |
| source_campaign | The campaign of the source, in the UTM sense: the label of what sent the link to the client. Its meaning depends on `source_name`: a message template, a campaign uid, or the business phone number (e.g., "message_request", "client_reminder", "scheduled_payments", "+15551234567"). Null for most sources. | string |  |
| source_url | The page where the activity started: the business website page with a widget, the client portal page, the online scheduling page, or the link of a message. An integration can write its own domain or a label that is not a URL. Longer values are cut to 255 characters. | string |  |
| utm_params | The marketing parameters of the visit that created the source: the five UTM parameters and the Google Ads click identifier (`gclid`). Stored only for businesses with the sales account feature. Null when the source has none. | object |  |
| created_at | When the ActivitySource was created. | string | Yes |
| updated_at | When the ActivitySource was last updated. | string | Yes |

### Utm Params Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| utm_source | The UTM source, for example `adwords`. | string |  |
| utm_medium | The UTM medium, for example `ppc`. | string |  |
| utm_campaign | The UTM campaign. | string |  |
| utm_term | The UTM term. | string |  |
| utm_content | The UTM content. | string |  |
| gclid | The Google Ads click identifier. | string |  |

## Example

JSON

```json
{
  "uid": "3rizqwm5l4ygffdu",
  "business_uid": "d3f8a1k9p2m7x4qz",
  "source_name": "automatic_messages",
  "source_channel": "email",
  "source_campaign": "client_reminder",
  "source_url": "https://www.example.com/book",
  "utm_params": null,
  "created_at": "2026-10-30T07:32:31Z",
  "updated_at": "2026-10-30T07:32:31Z"
}
```