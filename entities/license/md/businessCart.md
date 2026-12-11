## BusinessCart

A businessCart object represents a temporary collection of products, organized as cart items, that a business plans to purchase.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the entity | string | Yes |
| created_at | Timestamp when the entity was created | string | Yes |
| updated_at | Timestamp when the entity was last updated | string | Yes |
| business_uid | Unique identifier of the business | string | Yes |
| business_cart_items | The items in the cart. Each item is a business cart item object. | array of businessCartItem objects | Yes |
| cart_total | Calculated field | number |  |

## Example

JSON

```json
{
  "uid": "6f1a2b3c-4d5e-4f60-8a71-9b2c3d4e5f60",
  "created_at": "2025-03-10T09:15:00Z",
  "updated_at": "2025-03-10T09:20:00Z",
  "business_uid": "a1b2c3d4e5f6g7h8",
  "business_cart_items": [
    {
      "uid": "0c9d8e7f-6a5b-4c3d-9e2f-1a0b9c8d7e6f",
      "created_at": "2025-03-10T09:15:00Z",
      "updated_at": "2025-03-10T09:15:00Z",
      "business_cart_uid": "6f1a2b3c-4d5e-4f60-8a71-9b2c3d4e5f60",
      "offering_uid": "bc33f12d-98ee-428f-9f65-18bba589cb95",
      "price": 25,
      "currency": "USD",
      "Payment_type": "monthly",
      "display_name": "Pro plan",
      "subscription_uid": null
    }
  ],
  "cart_total": 25
}
```