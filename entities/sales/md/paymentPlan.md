## PaymentPlan

A PaymentPlan collects a fixed amount from a client's saved payment method on a recurring schedule. A plan is either **standalone**, where every installment is an independent charge unrelated to any payable, or **linked**, where every installment is collected against an existing payment request (an open invoice) and reduces its balance until it is fully paid. The two are distinguished by `payment_request_uid`.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the PaymentPlan (e.g., "7gilictbt12jir3v") | string | Yes |
| name | A short name for the plan, shown to the staff member and to the client (e.g., "Kitchen remodel plan") | string | Yes |
| description | A free-text description of the plan (e.g., "3 monthly installments for invoice #1042") | string |  |
| payment_request_uid | The payment request this plan collects against.<br /><br />* **When set** — the plan is **linked**: each installment is charged against that payable's open balance instead of creating a standalone charge, reducing the invoice balance until it is paid.<br />* **When null** — the plan is **standalone**: each installment is an independent charge, unconnected to any invoice.<br /><br />Only an open invoice's payment request may be linked, and the value is immutable after creation. Treat it as an opaque identifier — the length varies by payable type. Obtain it from `GET /business/payments/v1/payment_requests` (e.g., "a1b2c3d4e5f6g7h8") | string |  |
| payment_request_title | The title of the linked payment request, as shown to the staff member. Null for a standalone plan, and when the linked payment request no longer exists | string |  |
| amount | The amount charged per installment, in the plan's currency. Must be greater than 0. For a linked plan this is the per-installment amount the client calculated by dividing the invoice balance across `cycles` and **rounding up** to two decimals; the last installment is then clamped down to the remaining balance, so the amount actually collected on the final cycle may be lower than this value. (e.g., 333.34) | number | Yes |
| amount_paid | The total amount collected by this plan so far, across all completed installments (e.g., 666.68) | number |  |
| currency | Three-letter ISO 4217 currency code. For a linked plan this must equal the currency of the linked payment request (e.g., "USD", "EUR", "GBP") | string | Yes |
| cycles | The total number of installments the plan will collect. Must be between 1 and 100. Required unless `frequency_type` is `one_time`, in which case it is ignored and stored as 1 (e.g., 3) | integer | Yes |
| cycles_count | The number of installments already collected. When it reaches `cycles`, the plan's `status` becomes `completed` (e.g., 2) | integer |  |
| frequency_type | How often the plan collects an installment.<br /><br />* `one_time` - A single payment on `start_date`.<br />* `weekly` - Every week.<br />* `bi_weekly` - Every two weeks.<br />* `monthly` - Every month. | string (enum: `one_time`, `weekly`, `bi_weekly`, `monthly`) | Yes |
| start_date | When the first installment is collected, in ISO 8601 format (e.g., "2026-09-01T09:00:00Z") | string | Yes |
| end_date | When the last installment is scheduled to be collected, derived from `start_date`, `frequency_type` and `cycles` (e.g., "2026-11-01T09:00:00Z") | string |  |
| next_payment_date | When the next installment is due to be collected. Carries a full timestamp, not just a calendar date. Null while the plan is `paused`, and once it is `completed` or `cancelled` (e.g., "2026-10-01T09:00:00Z") | string |  |
| status | The current state of the plan.<br /><br />* `active` - The plan is running and will collect its next installment at `next_payment_date`.<br />* `paused` - A scheduled installment failed to charge, so collection stopped. The plan is kept as it is and will collect nothing further while paused. Setting `status` to `active` resumes it (see Update a PaymentPlan). It can also be cancelled.<br />* `completed` - Every cycle was collected (`cycles_count` reached `cycles`). Set by the system only.<br />* `cancelled` - The plan stopped before completing and will collect nothing further. Read `cancel_reason` for why and `canceled_by` for who.<br /><br />The only transitions a client may request are `paused` → `active` and `active` or `paused` → `cancelled`. | string (enum: `active`, `paused`, `completed`, `cancelled`) | Yes |
| matter_uid | The unique identifier of the client's matter this plan belongs to. For a linked plan this must be the same matter the payment request sits on (e.g., "m1m2m3m4m5m6m7m8") | string | Yes |
| client_uid | The unique identifier of the client this plan belongs to | string |  |
| client_name | The display name of the client this plan belongs to | string |  |
| staff_uid | The unique identifier of the staff member who created the plan (e.g., "1c3ab579d2d31fbb") | string |  |
| send_receipt | Whether a receipt is emailed to the client after each collected installment. For a linked plan the receipt's subject is the invoice.<br /><br />Required when creating a plan, but **not returned in responses** (e.g., true) | boolean |  |
| payment_method_type | The kind of saved payment method charged on every installment. Only a saved card is supported today (e.g., "card") | string (enum: `card`) | Yes |
| payment_method_uid | The unique identifier of the saved payment method to charge. It must belong to the matter's client and use the same payment provider as the business's payment gateway. For `card`, obtain it from `GET /platform/v1/clients/{client_id}/payment/cards` (e.g., "c1c2c3c4c5c6c7c8") | string | Yes |
| canceled_by | The display name of the staff member who cancelled the plan (e.g., "Dana Levi"). Empty when the plan was not cancelled by a person — either it is still running, or the system stopped it. Use `cancel_reason` to tell those apart. | string |  |
| canceled_date | When the plan was cancelled. Null while the plan was never cancelled (e.g., "2026-10-15T12:04:11Z") | string |  |
| cancel_reason | Why the plan stopped. Present whenever `status` is `cancelled`, null otherwise.<br /><br />* `canceled_by_staff` - A staff member cancelled the plan. `canceled_by` holds their name.<br />* `charge_failed` - A charge was declined or the gateway failed. The specific reason is on the failed `Payment` record, which carries this plan's uid in `scheduled_payments_rule_uid`.<br />* `payment_request_settled` - The linked payment request reached a zero balance through another route, so there is nothing left to collect.<br />* `payment_request_cancelled` - The linked payment request was cancelled, waived or deleted. | string (enum: `canceled_by_staff`, `charge_failed`, `payment_request_settled`, `payment_request_cancelled`) |  |
| created_at | When the plan was created (e.g., "2026-08-20T10:15:00Z") | string |  |
| updated_at | When the plan was last updated (e.g., "2026-10-01T09:00:12Z") | string |  |

## Example

JSON

```json
{
  "uid": "7gilictbt12jir3v",
  "name": "Kitchen remodel plan",
  "description": "3 monthly installments for invoice #1042",
  "payment_request_uid": "a1b2c3d4e5f6g7h8",
  "payment_request_title": "Invoice #0000038",
  "amount": 333.34,
  "amount_paid": 666.68,
  "currency": "USD",
  "cycles": 3,
  "cycles_count": 2,
  "frequency_type": "monthly",
  "start_date": "2026-09-01T09:00:00Z",
  "end_date": "2026-11-01T09:00:00Z",
  "next_payment_date": "2026-11-01T09:00:00Z",
  "status": "active",
  "matter_uid": "m1m2m3m4m5m6m7m8",
  "client_uid": "q9wd5xkn3rb8ylt6",
  "client_name": "Jane Cooper",
  "staff_uid": "1c3ab579d2d31fbb",
  "payment_method_type": "card",
  "payment_method_uid": "c1c2c3c4c5c6c7c8",
  "canceled_by": "",
  "canceled_date": null,
  "cancel_reason": null,
  "created_at": "2026-08-20T10:15:00Z",
  "updated_at": "2026-10-01T09:00:12Z"
}
```