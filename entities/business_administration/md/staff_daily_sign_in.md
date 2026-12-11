## Staff Daily Sign In

A StaffDailySignIn represents one day on which a staff member signed in to the business account from one platform. The system records one entry per staff member, per calendar day (UTC) and per platform, when the staff member logs in or refreshes an access token. Repeated sign-ins on the same day and platform do not create more entries. When another user signs in as the staff member (impersonation), for example a support operator, the system records a separate entry that identifies that user in `actor_uid` and `actor_type`. Use this entity to measure staff activity, for example the number of days each staff member was active in a date range.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the StaffDailySignIn (e.g., "k3n8x2p7qz5wd1ma") | string | Yes |
| staff_uid | The unique identifier of the Staff entity that signed in (e.g., "6oyq22tigyk680xy") | string | Yes |
| sign_in_date | The calendar day of the sign-in, in UTC, in ISO 8601 date format (YYYY-MM-DD) (e.g., "2026-01-15") | string | Yes |
| platform | The type of device the staff member signed in from. `desktop` - a desktop or laptop browser. `mobile` - a mobile phone, from the mobile app or a mobile browser. `tablet` - a tablet device. The value is null for older entries that the system recorded before it started to record the platform (e.g., "desktop", "mobile") | string,null (enum: `desktop`, `mobile`, `tablet`, `null`) |  |
| actor_uid | The unique identifier of the user who signed in as the staff member. Relevant only when the sign-in was done by an impersonator, for example a support operator who used "Login as". The value is null when the staff member signed in. The value is also null for entries that the system recorded before November 2026, because it did not record the impersonator before then (e.g., "op7k2m9x4qa1zb3c") | string,null |  |
| actor_type | The type of the user in `actor_uid`. Relevant only when the sign-in was done by an impersonator. For example, `operator` means a support operator signed in as the staff member. The value is null when the staff member signed in, and for entries that the system recorded before November 2026 (e.g., "operator") | string,null |  |
| created_at | The date and time of the first sign-in on this day and platform, in ISO 8601 format (e.g., "2026-01-15T08:42:10Z") | string | Yes |
| updated_at | The date and time when the entry was last updated, in ISO 8601 format (e.g., "2026-01-15T08:42:10Z") | string | Yes |

## Example

JSON

```json
{
  "uid": "k3n8x2p7qz5wd1ma",
  "staff_uid": "6oyq22tigyk680xy",
  "sign_in_date": "2026-01-15",
  "platform": "mobile",
  "actor_uid": null,
  "actor_type": null,
  "created_at": "2026-01-15T08:42:10Z",
  "updated_at": "2026-01-15T08:42:10Z"
}
```