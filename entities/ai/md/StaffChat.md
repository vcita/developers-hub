## StaffChat

A BizAI chat of one staff member (BizAI 2.0). A chat holds the messages between the staff member and the BizAI agent, and stays in the staff member's chat history until it is deleted. Every chat belongs to one business and one staff member, and only that staff member can read or change it. The messages of a chat are StaffChatMessage entities. Not to be confused with BizAIChat, the chat of BizAI 1.0.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the chat (e.g., "0b6f2c1e-8d4a-4f3b-9c7e-2a5d1f9e3b47"). It is also the conversation identifier that the BizAI agent uses for this chat. | string | Yes |
| business_uid | The unique identifier of the business that owns the chat (e.g., "k98axtpqg7h1whh6"). Set from the token. A request never sets it. | string | Yes |
| staff_uid | The unique identifier of the staff member who owns the chat (e.g., "0fdf1a4928dc79b3"). Set from the token. Another staff member gets 404 for this chat. | string | Yes |
| title | The title of the chat that the history list shows (e.g., "Reschedule Dana's appointment"). The agent sets it from the chat topic, and the staff member can rename the chat. Null until the first title is known. | string |  |
| status | The state of the chat in the history list.<br /><br />* `active` - The chat shows in the main history list. A new chat is active.<br />* `archived` - The staff member archived the chat. It shows only in the archived list and in search. Set it back to `active` to restore the chat.<br /><br />A deleted chat is not returned at all. | string (enum: `active`, `archived`) | Yes |
| source | What started the chat. The history list and the chat show an icon for it.<br /><br />* `user` - The staff member started the chat in the BizAI panel.<br />* `pulse` - The staff member opened a Pulse recommendation and sent the first message about it. `recommendation_uid` names the recommendation.<br />* `internal_service` - A vcita service started the chat without the BizAI panel (phase 2).<br />* `partner_app` - The staff member started the chat in an app that they connected to BizAI (over MCP).<br /><br />Set on create and never changed. | string (enum: `user`, `pulse`, `internal_service`, `partner_app`) | Yes |
| recommendation_uid | The unique identifier of the Pulse recommendation that the chat is about (e.g., "rec_7h2k9m4p1q8w"). Set only when `source` is `pulse`, on create, and never changed. A staff member has at most one chat per recommendation: a create with a recommendation that already has a chat of this staff member returns 409, and the client lists the chats with the `recommendation_uid` filter to find it. | string |  |
| unread | True when the chat has a reply that the staff member did not see (`last_activity_at` is later than `last_opened_at`). The staff member's own message, a reply that they stopped and a reply that they got in a connected app do not make the chat unread. | boolean | Yes |
| needs_confirmation | True when the last reply of the agent waits for the staff member to confirm or cancel an action. False otherwise. | boolean | Yes |
| last_activity_at | The date and time of the last message in the chat, in ISO 8601 format (e.g., "2026-12-08T09:15:00Z"). The history list is sorted by it, newest first. Equal to `created_at` until the first message is stored. | string | Yes |
| last_opened_at | The date and time when the staff member last opened the chat, in ISO 8601 format (e.g., "2026-12-08T09:16:00Z"). The client sets it when the staff member opens the chat, which clears `unread`. The service also moves it for a message that does not make the chat unread. The service stores its own current time (at least `last_activity_at`), not the value sent. Null until the chat is opened for the first time. | string |  |
| created_at | The date and time when the chat was created, in ISO 8601 format (e.g., "2026-12-08T09:00:00Z"). | string | Yes |
| updated_at | The date and time when the chat was last updated, in ISO 8601 format (e.g., "2026-12-08T09:16:00Z"). | string | Yes |

## Example

JSON

```json
{
  "uid": "0b6f2c1e-8d4a-4f3b-9c7e-2a5d1f9e3b47",
  "business_uid": "k98axtpqg7h1whh6",
  "staff_uid": "0fdf1a4928dc79b3",
  "title": "Reschedule Dana's appointment",
  "status": "active",
  "source": "pulse",
  "recommendation_uid": "rec_7h2k9m4p1q8w",
  "unread": false,
  "needs_confirmation": true,
  "last_activity_at": "2026-12-08T09:15:00Z",
  "last_opened_at": "2026-12-08T09:16:00Z",
  "created_at": "2026-12-08T09:00:00Z",
  "updated_at": "2026-12-08T09:16:00Z"
}
```