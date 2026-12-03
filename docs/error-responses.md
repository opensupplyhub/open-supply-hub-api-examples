# Error Responses

What each HTTP status code means when you create or update production locations, and how your integration should handle it.

| I'm calling… | API | Jump to |
|---|---|---|
| `POST /api/facilities/` | Legacy | [Create or match a facility](#legacy-post-apifacilities) |
| `PATCH /api/v1/production-locations/{os_id}/` | v1 | [Update a production location](#patch-apiv1production-locationsos_id) |

> [!WARNING]
> **Don't treat every `2xx` as success.** On the legacy endpoint, a submission that could not be geocoded or matched still returns `200`. If your code only checks for `2xx`, it will drop those records without telling you. [Read why](#a-200-is-not-always-a-success).

---

## Legacy `POST /api/facilities/`

| Status | Meaning |
|---|---|
| `201` | Created. |
| `200` | Either you sent `create=false` (match only), **or** the submission did not geocode or did not match. Check the body. |
| `400` | Parse or validation error. The `errors` array names the problem. |
| `401` | Not authenticated, or the account email is not confirmed. |
| `402` | The account is blocked because it has used up its API allowance. |
| `403` | The account is missing the submit entitlement, or is submitting a private record without that entitlement. |
| `429` | Throttled. See [Handling `429`](#handling-429). |
| `500` | The geocoder itself errored. |
| `503` | OS Hub is in maintenance mode. |

### A `200` is not always a success

When an address cannot be geocoded, the API returns `200`, not a `4xx`. The body has a `status` field set to `GEOCODED_NO_RESULTS` and a message saying so. A matching error behaves the same way.

To avoid losing records:

1. Treat **only `201`** as "created".
2. On **every `200`**, read the `status` field in the body before deciding what happened.
3. Log or queue any `200` whose `status` shows a geocoding or matching problem, so someone can fix the address and resubmit.

---

## `PATCH /api/v1/production-locations/{os_id}/`

| Status | Meaning |
|---|---|
| `202` | Accepted. A moderation event has been created. |
| `400` | Bad query parameters, or a body that is not a JSON object. |
| `404` | Unknown OS ID. |
| `409` | Duplicate of a recent submission, or a data-quality warning. See below. |
| `422` | Field validation error. The `errors` array names the field. |
| `429` | Throttled, or an identical resubmission. See [Handling `429`](#handling-429). |
| `500` | Unexpected error. |
| `503` | OS Hub is in maintenance mode. |

> [!NOTE]
> `202` means your update has been **accepted for moderation**, not that it is live on the production location yet.

### Resolving a `409`

Once someone has confirmed the submission is intentional, resubmit with one of these query parameters:

| Parameter | Use when |
|---|---|
| `?duplicate_override=true` | The `409` flagged a duplicate of a recent submission. |
| `?ignore_warnings=true` | The `409` flagged a data-quality warning. |

> [!CAUTION]
> Don't add these parameters to every request by default. They exist so a person can confirm a flagged submission, not to skip the checks.

---

## Handling `429`

There are two different `429` responses, and they need different handling. The message text in the body tells them apart.

| | Rate limit | Duplicate guard |
|---|---|---|
| **Cause** | Too many requests in a short period. | An identical payload from the same account within a 15-minute window. Applies to both create and update. |
| **`Retry-After` header** | Yes: the number of seconds to wait. The body also says when the API will be available. | No. |
| **What to do** | Wait for the `Retry-After` period, then retry with backoff. Don't retry in a tight loop. | Treat it as **already submitted**. Don't retry it unchanged: it will keep failing until the 15-minute window expires. |

> [!TIP]
> Check for the `Retry-After` header first. If it is missing, the `429` is the duplicate guard, not a rate limit.
