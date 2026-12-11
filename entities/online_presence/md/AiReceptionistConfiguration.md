## AiReceptionistConfiguration

AI Receptionist Configuration for a business: controls how the AI receptionist behaves across all channels (web widget, WhatsApp, etc.). Includes FAQ/guidance, lead capture settings, business hours, knowledge inclusion flags, and proactive action offers. Returned inside `data` (wrapped by standard Response) for authenticated CRUD/main APIs.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Configuration row UID. | string |  |
| business_uid | Owning business UID. | string |  |
| created_at | Row creation time (ISO 8601). | string |  |
| updated_at | Last update time (ISO 8601). | string |  |
| owner_uid | Staff UID of the last editor. | string |  |
| config | The AI chat configuration blob. Sparse — omitted keys use product defaults. | object |  |

### Config Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| business_hours | Business hours text; null uses calendar-derived defaults. | string |  |
| lead_basic_contact_fields | Contact info the AI receptionist must try to collect before creating a lead. Guidance only; the CRM still creates a lead whenever a name and at least one of phone/email are present. Null uses the default (e.g., "phone_or_email"). | string (enum: `phone_or_email`, `phone`, `email`, `both`) |  |
| lead_fields | Additional lead fields the AI receptionist should try to collect (optional, never blocking). | array of objects |  |
| include_contact_info | Whether to include business contact info in AI guidance context. | boolean |  |
| include_services | Whether to include business services in AI guidance context. | boolean |  |
| include_products | Whether to include business products in AI guidance context. | boolean |  |
| include_booking_policies | Whether to include booking policies in AI guidance context. | boolean |  |
| include_terms_of_service | Whether to include terms of service in AI guidance context. | boolean |  |
| guidance_urls | Extra URLs whose content is merged into AI guidance. | array of strings |  |
| ai_actions | AI proactive action behavior. Defines which actions the AI should proactively offer and when. | array of objects |  |
| receptionist_enabled | Whether the AI Receptionist is enabled. **false** turns the AI off for new conversations: website visitors can leave a message, messages from messaging apps go to the inbox, and calls go to voicemail. **true** or null runs the AI until the monthly AI chat quota is used up. Defaults to true. A business with no AiReceptionistConfiguration at all (GET returns 404) has the AI Receptionist off until a configuration is saved (e.g., true, false or null). | boolean |  |

## Example

JSON

```json
{
  "uid": "aicfg_7c2d4e91",
  "business_uid": "biz_2f8f7ab1",
  "created_at": "2026-05-28T10:30:00.000Z",
  "updated_at": "2026-05-28T11:12:45.000Z",
  "owner_uid": "staff_1182abc",
  "config": {
    "business_hours": "Mon-Fri 08:00-18:00, Sat 09:00-14:00",
    "lead_basic_contact_fields": "phone_or_email",
    "lead_fields": [
      {
        "label": "Address",
        "instructions": "Only ask if the customer is requesting a home visit."
      }
    ],
    "include_contact_info": true,
    "include_services": true,
    "include_products": false,
    "include_booking_policies": true,
    "include_terms_of_service": false,
    "guidance_urls": [
      "https://example.com/faq"
    ],
    "receptionist_enabled": true,
    "ai_actions": [
      {
        "action_uid": "action_book",
        "action_key": "schedule",
        "should_offer": true,
        "when_to_offer": "Offer when client asks about scheduling or availability."
      },
      {
        "action_uid": "action_call",
        "action_key": "contact",
        "should_offer": false,
        "when_to_offer": null
      }
    ]
  }
}
```