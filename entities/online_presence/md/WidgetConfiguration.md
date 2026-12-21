## WidgetConfiguration

The Web AI Widget configuration for a business — controls the embedded chat widget's appearance, welcome message, quick-reply buttons, and client-portal actions. Sparse: any field you omit falls back to the product default. Returned directly under `data` (wrapped by the standard response envelope) by the widget configuration APIs.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Configuration row UID. | string |  |
| business_uid | Owning business UID. | string |  |
| created_at | Row creation time (ISO 8601). | string |  |
| updated_at | Last update time (ISO 8601). | string |  |
| owner_uid | Staff UID of the last editor (widget editor saves). | string |  |
| widget_title | Header title shown in the widget. | string |  |
| welcome_message | Opening message when chat starts. | string |  |
| brand_color | Brand/theme color (hex). | string |  |
| text_color | Text color (hex). | string |  |
| logo_url | Logo image URL. | string |  |
| actions | Structured portal actions; order = array order. | array of objects |  |
| auto_popup_enabled | Whether the widget auto-opens. | boolean |  |
| auto_popup_delay | Delay before auto-popup (seconds, 0–3600). | number |  |
| welcome_buttons | Quick-reply buttons shown under the welcome message in the Web AI Widget. | array of objects |  |
| button_text | Engage / launcher button label. | string |  |
| ai_receptionist_enabled | Whether the AI Receptionist answers chats in the website widget (the Web channel). **false** makes the widget open with the welcome message, the actions and a "Leave a message" button, without AI. Other channels are not affected. **true** or null runs the AI while the AI Receptionist is enabled and AI chats are left this month. Null means true (e.g., true, false or null). | boolean |  |
| website_widget_detected | Whether the widget has loaded on a website at least once. Loads in the widget editor and the widget preview do not count. Set by the server only. The AI Receptionist uses it to tell whether the new widget is on the website (e.g., true, false or null). | boolean |  |

### Actions Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Portal action UID. Required by the API for persisted actions; nullable only for legacy/backfill reads. | string | Yes |
| action | Action key/type (client-portal action identifier). | string | Yes |
| label | Display label override; omit or null to resolve from portal defaults. | string |  |
| availability | Whether this action is available in the widget. | boolean | Yes |

### Welcome Buttons Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| label | Button label shown to the visitor. | string | Yes |
| message | Message text sent to the assistant when the button is clicked. | string | Yes |

## Example

JSON

```json
{
  "uid": "widcfg_48b3f7a2",
  "business_uid": "biz_2f8f7ab1",
  "created_at": "2026-04-22T10:30:00.000Z",
  "updated_at": "2026-04-22T11:12:45.000Z",
  "owner_uid": "staff_1182abc",
  "widget_title": "Acme Plumbing AI Assistant",
  "welcome_message": "Hi! Need help with plumbing services?",
  "brand_color": "#1f7ae0",
  "text_color": "#ffffff",
  "logo_url": "https://cdn.example.com/acme/logo.png",
  "actions": [
    {
      "uid": "action_book",
      "action": "book_appointment",
      "label": "Book now",
      "availability": true
    },
    {
      "uid": "action_call",
      "action": "call_business",
      "label": "Call us",
      "availability": true
    }
  ],
  "auto_popup_enabled": true,
  "auto_popup_delay": 8,
  "welcome_buttons": [
    {
      "label": "Book an appointment",
      "message": "I want to book an appointment."
    },
    {
      "label": "Emergency service",
      "message": "Do you provide emergency plumbing service?"
    }
  ],
  "button_text": "Chat with us",
  "ai_receptionist_enabled": true,
  "website_widget_detected": true
}
```