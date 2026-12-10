# Submit Spotlight Data

Push your Spotlight data to OS Hub production locations via the API. Each call updates the Spotlight data for one OS ID.

```
PATCH /api/v1/production-locations/{os_id}/
```

> [!IMPORTANT]
> **For authorized Spotlight partners only.** Submitting Spotlight data requires a Spotlight-specific PATCH permission that OS Hub grants to named users on your contributor account. A standard API token is not enough. Requests from users without this permission are rejected.
>
> Not a Spotlight partner yet? See the [Spotlight program page](https://info.opensupplyhub.org/) or contact the OS Hub team.

## Before you start

Complete each of these before your first PATCH call:

| # | Requirement | Details |
|---|---|---|
| 1 | **Your locations are mapped to OS IDs** | Every production location you want to submit data for must already have an OS ID. You need the full list of OS IDs, matched to your own records, before you can submit. Work with OS Hub on matching, or upload locations yourself (see [Upload production locations](./upload-production-locations.md)). |
| 2 | **Your data points are confirmed** | Agree with OS Hub which data points will appear on Spotlight. |
| 3 | **You have your Spotlight schema** | OS Hub sends you a JSON schema built for your data points. Your request body must match it. |
| 4 | **You have API access and Spotlight permission** | API access is enabled on your **contributor account**, and OS Hub grants the Spotlight PATCH permission to your authorized users. |

> [!NOTE]
> **New to the OS Hub API?** Follow the [Quick Start Guide](./quick-start.md) first to activate your account and get your API token.

> [!WARNING]
> **Submit from your contributor account.** Spotlight data must come from the same account OS Hub enabled for your organization, so attribution displays consistently on OS Hub.

## Authentication

Send your API token in the header of every request:

```
Authorization: Token <your_token>
```

| Environment | Base URL |
|---|---|
| Production | `https://opensupplyhub.org/api/` |
| Staging | `https://staging.opensupplyhub.org/api/` |

---

## Steps

### Step 1 — Receive your schema and permissions

Once your data points and OS IDs are confirmed, OS Hub shares your Spotlight schema and grants the PATCH permission to your authorized users.

### Step 2 — Test on staging

Run test submissions on **staging** using the **test OS IDs provided by OS Hub**, not your production OS IDs. OS Hub validates your integration and guides you through testing.

### Step 3 — Submit to production

When OS Hub confirms your tests passed and clears you for production, run your PATCH calls against production for your full OS ID list.

---

## Request

### Example schema

Your schema will differ. This example is illustrative only.

```json
{
  "type": "object",
  "title": "Spotlight Data Update",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "properties": {
    "example_assessment": {
      "type": "object",
      "title": "Example Assessment Module",
      "properties": {
        "last_date": { "type": "string", "title": "Last Date", "format": "date-time" },
        "reporting_year": { "type": "integer", "title": "Reporting Year", "minimum": 1970 },
        "verification_status": {
          "type": "string",
          "title": "Status",
          "enum": ["verified", "unverified", "pending"]
        }
      }
    }
  }
}
```

### Example call

**cURL**

```bash
curl -X PATCH "https://staging.opensupplyhub.org/api/v1/production-locations/ID2024331V7D4T9/" \
  -H "Authorization: Token YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "example_assessment": {
      "last_date": "2024-06-15T10:30:00Z",
      "reporting_year": 2024,
      "verification_status": "verified"
    }
  }'
```

**Python**

```python
import requests

BASE_URL = "https://staging.opensupplyhub.org/api"
HEADERS = {"Authorization": "Token YOUR_API_TOKEN"}

payload = {
    "example_assessment": {
        "last_date": "2024-06-15T10:30:00Z",
        "reporting_year": 2024,
        "verification_status": "verified",
    }
}

os_id = "ID2024331V7D4T9"
r = requests.patch(f"{BASE_URL}/v1/production-locations/{os_id}/", json=payload, headers=HEADERS)
r.raise_for_status()
print(r.json()["moderation_id"])
```

## Response — `202 Accepted`

`202` means your submission was received and queued for moderation. It is not live yet.

```json
{
  "os_id": "ID2024331V7D4T9",
  "moderation_id": "123e4567-e89b-12d3-a456-426614174000",
  "moderation_status": "PENDING",
  "created_at": "2024-06-15T10:31:05.442817Z",
  "cleaned_data": {
    "raw_json": {
      "example_assessment": {
        "last_date": "2024-06-15T10:30:00Z",
        "reporting_year": 2024,
        "verification_status": "verified"
      },
      "name": "Example Facility Co., Ltd",
      "address": "123 Example Street, Jakarta, Indonesia",
      "country": "ID"
    },
    "name": "Example Facility Co., Ltd",
    "clean_name": "example facility co. ltd",
    "address": "123 Example Street, Jakarta, Indonesia",
    "clean_address": "123 example street jakarta indonesia",
    "country_code": "ID",
    "sector": ["Unspecified"],
    "fields": {
      "example_assessment": {
        "last_date": "2024-06-15T10:30:00Z",
        "reporting_year": 2024,
        "verification_status": "verified"
      },
      "country": "ID"
    },
    "errors": []
  }
}
```

| Field | What to check |
|---|---|
| `moderation_id` | Save this to track the submission |
| `moderation_status` | `PENDING` on submission |
| `cleaned_data.errors` | Should be empty. Anything listed here needs fixing |

### Check submission status

```
GET /api/v1/moderation-events/{moderation_id}/
```

```bash
curl "https://opensupplyhub.org/api/v1/moderation-events/123e4567-e89b-12d3-a456-426614174000/" \
  -H "Authorization: Token YOUR_API_TOKEN"
```

---

## Errors

For status codes and error formats, see [Error responses](./error-responses.md). The most common Spotlight issues:

| Problem | Likely cause |
|---|---|
| Request rejected as unauthorized or forbidden | Your user doesn't have the Spotlight PATCH permission, or you're using a token from a different account |
| OS ID not found | The location isn't mapped to an OS ID, or you're using a production OS ID on staging (or the reverse) |
| Validation errors | Request body doesn't match your Spotlight schema: check field names, types and allowed `enum` values |

---

## FAQ

**Can any API user submit Spotlight data?**
No. Only authorized Spotlight partners, and only the specific users OS Hub has given the Spotlight PATCH permission.

**What if a location doesn't have an OS ID yet?**
Map it first. You can't submit Spotlight data for a location until it has an OS ID.

**Can I test with my real OS IDs on staging?**
No. Use the test OS IDs OS Hub provides for staging.

**When can I start submitting to production?**
Once OS Hub confirms your staging tests passed and clears you for production.

**Does a `202` mean my data is live?**
No. It means the submission is queued for moderation. Use the `moderation_id` to check its status.

**Where are more code examples?**
See the [OS Hub API Examples repository](https://github.com/opensupplyhub).
