## CreditNote

Credit note entity allows businesses to modify their issued invoices in a compliant invoicing flow. The credit note is a binding legal document that represents the credit factor of the invoice balance, of which the outstanding balance is being calculated from.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The credit note's unique identifier. Auto-generated UID for the credit note | string |  |
| invoice_uid | The unique identifier of the invoice this credit note is issued against. Required field. Links to Core invoice | string | Yes |
| status | Credit note status. Required field. Potential values: ISSUED, SETTLED. Issue refers to when the document is being officially issued and binding. Settled refers to the point where a monetary refund was executed per the credit value. | string (enum: `ISSUED`, `SETTLED`) |  |
| unique_number | Credit note unique, sequential number. Numeric value (like invoice number). Auto-generated if not provided. Format: numeric sequence (e.g., 1, 2, 3...) or yearly prefixed (e.g., 2025-0001, 2025-0002...) | string |  |
| total_amount | The total amount of the credit note (sum of all items including taxes). Auto-calculated from items, read-only field | number |  |
| currency | Three-letter ISO currency code (e.g., "USD", "ILS"). Required field. Must match invoice currency | string | Yes |
| issue_date | The date the credit note was issued. Read-only field | string |  |
| notes | Credit note notes/reason. Maximum 200 characters. Optional. Used to provide context for the credit | string |  |
| line_items | Array of credit note line items. Required, at least one item required | array of creditNoteLineItem objects | Yes |
| created_at | Created date and time. Auto-generated timestamp | string |  |
| updated_at | Updated date and time. Auto-updated timestamp | string |  |
| net_total | The credit note total amount excluding taxes. Auto-calculated, read-only | number |  |
| grand_total | The credit note total amount including taxes. Auto-calculated, read-only (same as total_amount) | number |  |
| taxes | Tax information array aggregated from all line items. Auto-calculated, read-only. Array of tax objects with structure: {name: string, rate: number, tax_total: number}. Aggregated by rate (sums tax_total for same rate + name) | array of taxInfo objects |  |

## Example

JSON

```json
{
  "uid": "cn_abc123def456",
  "invoice_uid": "inv_abc123",
  "status": "ISSUED",
  "unique_number": "2025-0001",
  "total_amount": 75,
  "currency": "USD",
  "issue_date": "2025-11-19",
  "notes": "Goodwill credit.",
  "net_total": 62.5,
  "grand_total": 75,
  "taxes": [
    {
      "name": "VAT",
      "rate": 20,
      "tax_total": 12.5
    }
  ],
  "line_items": [
    {
      "name": "Consulting Services Credit",
      "quantity": 1,
      "unit_amount": 50,
      "total_amount": 50,
      "taxes": [
        {
          "name": "VAT",
          "rate": 20,
          "tax_total": 10
        }
      ]
    },
    {
      "name": "Custom Goodwill Credit",
      "quantity": 1,
      "unit_amount": 25,
      "total_amount": 25,
      "taxes": []
    }
  ],
  "created_at": "2025-11-19T10:30:00Z",
  "updated_at": "2025-11-19T10:30:00Z"
}
```