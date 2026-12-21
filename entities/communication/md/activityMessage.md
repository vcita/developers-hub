## ActivityMessage

Represents an activity message associated with a business-client interaction. Activity messages are created automatically by the system for various activity types (e.g., meetings, invoices, payments) or manually via the invite activity type. Each message captures the communication context including direction, channels, and activity-specific metadata.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the activity message record. | string |  |
| business_uid | Unique identifier of the business associated with this activity message. | string |  |
| staff_uid | Unique identifier of the staff member associated with this activity message. | string |  |
| client_uid | Unique identifier of the client this activity message is associated with. | string | Yes |
| activity_type | The type of activity this message is associated with. Determines the category of the underlying business event (e.g., "meeting" for scheduled appointments, "invoice" for billing documents, "invite" for manual client invitations to schedule). | string (enum: `meeting`, `appointment_series`, `invoice`, `estimate`, `payment`, `payment_status`, `payment_card`, `card_request`, `scheduled_payments_rule`, `payout`, `announcement`, `invite`, `event`, `event_series`, `event_instance`, `waitlist`, `linked_booking`, `client_booking_package`, `product_order`, `review`, `document`, `voice_call`, `assignment`) | Yes |
| activity_action | The specific action or status related to the activity type (e.g., "scheduled" for a meeting that was booked, "created" for a newly generated invoice). For "invite" activity_type, supported actions are "schedule", "pay", "share_document", and "client_portal". Values vary depending on the activity_type. | string | Yes |
| direction | The direction of the activity message. Possible values: "pivot_to_client" — message sent from the business to the client; "client_to_pivot" — message sent from the client to the business; "to_pivot" — system notification delivered to the business side; "to_client" — system notification delivered to the client side. | string (enum: `pivot_to_client`, `client_to_pivot`, `to_pivot`, `to_client`) |  |
| channels | The communication channels through which the message was sent or should be sent. | array of strings | Yes |
| message_text | The textual content of the activity message. | object |  |
| cta_button_text | The text displayed on the call-to-action button in the email message (e.g., "Schedule now", "View Invoice", "View Appointment"). Automatically derived for system-generated activity messages. | string |  |
| link_url_params | URL parameters appended to the action button link in emails or the SMS link. Useful for tracking campaign attribution (e.g., UTM parameters). | object |  |
| meeting_data | Additional metadata about the associated meeting. Only present when activity_type is "meeting". | object |  |
| created_at | The date and time when the activity message was created, in ISO 8601 format. | string |  |
| updated_at | The date and time when the activity message was last updated, in ISO 8601 format. | string |  |

### Message Text Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| body | The main content of the message. For SMS messages, the maximum length is 550 characters. For email messages, the maximum length is 50,000 characters. | string |  |
| subject | A concise summary or title of the message content. For invite activity types, this is a user-provided subject. For other activity types, it is automatically derived from the activity (e.g., appointment title, invoice number). | string |  |

### Link Url Params Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| utm_source | Identifies the source of traffic (e.g., "website", "search_engine", "social_media"). | string |  |
| utm_campaign | Identifies the specific marketing campaign (e.g., "spring_sale", "product_launch"). | string |  |

### Meeting Data Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| service_uid | Unique identifier of the service associated with the meeting. | string |  |
| service_name | Display name of the service associated with the meeting (e.g., "Initial Consultation", "Follow-up Session"). | string |  |
| start_time | The scheduled start time of the meeting in ISO 8601 format (e.g., "2026-03-15T14:00:00Z"). | string |  |
| duration | Duration of the meeting in minutes (e.g., 30, 60). | integer |  |
| interaction_type | The type of interaction for the meeting (e.g., "in_person", "video", "phone"). | string |  |

## Example

JSON

```json
{
  "uid": "msg_a1b2c3d4e5f6",
  "business_uid": "d290f1ee26c54",
  "staff_uid": "5ya4gbwm2c3qoic8",
  "client_uid": "0c4ac9717ab26f56",
  "activity_type": "meeting",
  "activity_action": "scheduled",
  "direction": "business_to_client",
  "channels": [
    "email"
  ],
  "message_text": {
    "body": "Your appointment has been scheduled.",
    "subject": "Initial Consultation"
  },
  "cta_button_text": "View Appointment",
  "link_url_params": null,
  "meeting_data": {
    "service_uid": "svc_x7y8z9",
    "service_name": "Initial Consultation",
    "start_time": "2026-03-15T14:00:00Z",
    "duration": 60,
    "interaction_type": "video"
  },
  "created_at": "2026-03-10T09:00:00Z",
  "updated_at": "2026-03-10T09:00:00Z"
}
```