## Feature

A feature flag in the license catalog. Managed through the /v3/license/features admin API.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| id | Unique identifier of the feature (e.g., 2231) | integer |  |
| uid | Unique identifier of the feature and the key used to address it on this API (e.g., "a1b2c3d4e5f6g7h8") | string |  |
| name | Internal name of the feature, unique across features and case-insensitive (e.g., "online_scheduling", "3_services_limitation") | string | Yes |
| description | Human-readable description of what the feature controls (e.g., "3 service limitation per account") | string |  |
| packageable | Whether the feature may be attached to a package. Only packageable features can be added via POST /v3/license/packages/add_feature (e.g., true, false) | boolean |  |
| domain | Functional domain the feature flag belongs to, from the R&D Domain-Driven Design domain list (the same key used as the domain's API path segment), plus the Package Manager categories `bundles`, `spam_prevention` and `other`. At most one per flag. Optional -- null for flags that have not been classified yet (e.g., "financial_ops", "scheduling") | string (enum: `communication`, `clients`, `assets`, `campaigns`, `online_presence`, `sales`, `financial_ops`, `payments`, `catalog`, `scheduling`, `business_administration`, `verticals`, `access_control`, `licensing`, `operators`, `apps`, `ai`, `integration`, `bundles`, `spam_prevention`, `other`) |  |
| removable | Whether the feature can be deleted, which is false while any package uses it (e.g., true, false) | boolean |  |
| created_at | When the feature was created, formatted for display (e.g., "Wed, May 29, 2013 at 12:21pm") | string |  |
| updated_at | When the feature was last updated, formatted for display (e.g., "Thu, September 03 at 9:50am") | string |  |

## Example

JSON

```json
{
  "id": 2231,
  "uid": "a1b2c3d4e5f6g7h8",
  "name": "3_services_limitation",
  "description": "3 service limitation per account",
  "packageable": true,
  "domain": "catalog",
  "removable": false,
  "created_at": "Wed, May 29, 2013 at 12:21pm",
  "updated_at": "Thu, September 03 at 9:50am"
}
```