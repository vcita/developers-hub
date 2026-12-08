## StaffChatMessage

One message of a StaffChat: a message of the staff member, or a reply of the BizAI agent. The BizAI agent stores the messages of each turn after the turn, so a message is read-only except for its card states. A message is deleted only with its chat.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the message (e.g., "5c1d7e2a-3b9f-4a6e-8d0c-7f2e1a9b4c63"). | string | Yes |
| staff_chat_uid | The unique identifier of the StaffChat that holds the message (e.g., "0b6f2c1e-8d4a-4f3b-9c7e-2a5d1f9e3b47"). | string | Yes |
| business_uid | The unique identifier of the business that owns the chat (e.g., "k98axtpqg7h1whh6"). | string | Yes |
| staff_uid | The unique identifier of the staff member who owns the chat (e.g., "0fdf1a4928dc79b3"). | string | Yes |
| turn_index | The number of the turn in the chat, starting at 0 (e.g., 3). A turn is one message of the staff member and the reply of the agent, so both messages of a turn have the same `turn_index`. Messages are ordered by `turn_index`, then by `role` (the `user` message first). | integer | Yes |
| role | Who wrote the message.<br /><br />* `user` - The staff member, or the service that started the turn for the staff member.<br />* `assistant` - The BizAI agent.<br />* `system` - A notice of the platform in the chat (for example, that a client was deleted). | string (enum: `user`, `assistant`, `system`) | Yes |
| status | How the message ended. A `user` message is always `complete`.<br /><br />* `complete` - The whole message was stored.<br />* `stopped` - The staff member stopped the reply. `content` holds the part that was sent before the stop.<br />* `failed` - The agent failed during the reply. `content` holds the part that was sent before the failure, and can be empty. | string (enum: `complete`, `stopped`, `failed`) | Yes |
| content | The text of the message, as the agent streamed it to the panel (e.g., "I moved the appointment to Tuesday at 10:00."). A reply can hold the inline tags of the BizAI chat protocol: `<interaction>` blocks with `<entity/>` cards, suggestions and questions. The client parses them the same way as a live reply, so a reopened chat shows the same cards. Each card holds the data of the entity at the time of the chat. | string | Yes |
| chat_topic | The topic of the StaffChat at this message, as the agent detected it. Null when the message has no topic | object |  |
| entity_cards | The entity cards that the message shows, in the order of `content`. Each card is a copy of the `<entity/>` tag in `content`: its `type`, its `uid` and the flat attributes of the entity at the time of the chat. When a client is deleted, the cards that show the client are replaced with a card of type `deleted_client`. | array of objects | Yes |
| interaction | For a `user` message that answers a card of the previous reply: the answer. Null for a typed message. | object |  |
| card_states | The state of each card of the message after the staff member acted on it, by the key of the card in the message (e.g., {"int_4f8a2c": {"status": "confirmed"}}). The client sets it, so that a reopened chat shows the card as confirmed, cancelled, dismissed or answered. An empty object when no card was acted on. | object | Yes |
| agent_context | The internal context of the agent for this reply: the steps, tool calls and tool results of the turn and the state that the agent needs to continue the chat. An opaque document that the BizAI agent writes and versions. Returned only on `assistant` messages, and only when the token belongs to the internal app of the BizAI agent (which reads the chat for the staff member). Never returned to other Staff tokens, never published in events. | object |  |
| created_at | The date and time when the message was stored, in ISO 8601 format (e.g., "2026-12-08T09:15:00Z"). | string | Yes |
| updated_at | The date and time when the message was last updated, in ISO 8601 format (e.g., "2026-12-08T09:15:20Z"). | string | Yes |

### Chat Topic Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| title | The title of the topic (e.g., "Dana Levi"). | string |  |
| entity | The entity that the topic is about, with its `type` and `uid` and the flat attributes that the agent sent (e.g., {"type": "contact", "uid": "zk3qdvg4f3m6zdn8", "first_name": "Dana"}). | object |  |

### Interaction Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the card that the message answers (e.g., "int_4f8a2c"). | string |  |
| confirm | The choice on a confirmation card (e.g., "yes"). | string |  |
| entities | The entities that the staff member selected on the card. | array of objects |  |

## Example

JSON

```json
{
  "uid": "5c1d7e2a-3b9f-4a6e-8d0c-7f2e1a9b4c63",
  "staff_chat_uid": "0b6f2c1e-8d4a-4f3b-9c7e-2a5d1f9e3b47",
  "business_uid": "k98axtpqg7h1whh6",
  "staff_uid": "0fdf1a4928dc79b3",
  "turn_index": 3,
  "role": "assistant",
  "status": "complete",
  "content": "Do you want me to move Dana's appointment to Tuesday at 10:00?\n<interaction type=\"confirm\" uid=\"int_4f8a2c\"><entity type=\"appointment\" uid=\"appt_xyz789\" start_time=\"2026-12-09T08:00:00.000Z\" state=\"scheduled\" /></interaction>",
  "chat_topic": {
    "title": "Dana Levi",
    "entity": {
      "type": "contact",
      "uid": "zk3qdvg4f3m6zdn8",
      "first_name": "Dana"
    }
  },
  "entity_cards": [
    {
      "type": "appointment",
      "uid": "appt_xyz789",
      "start_time": "2026-12-09T08:00:00.000Z",
      "state": "scheduled"
    }
  ],
  "interaction": null,
  "card_states": {
    "int_4f8a2c": {
      "status": "confirmed"
    }
  },
  "agent_context": null,
  "created_at": "2026-12-08T09:15:00Z",
  "updated_at": "2026-12-08T09:15:20Z"
}
```