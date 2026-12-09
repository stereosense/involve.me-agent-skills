---
name: headless-crm-api
description: Save leads from your own website or app to the involve.me CRM with the headless CRM API, and manage contacts, funnels and responses with your AI assistant.
---

# Save leads to involve.me CRM

Use the connected involve.me MCP tools for contact, funnel and response management, following the server's instructions. For headless CRM API setup or troubleshooting, follow the steps below.

1. Use `account_get_context` and `crm_config_get` as needed. If CRM access is denied, use known fields and explain what needs an owner or admin.
2. Reuse the form's backend handler or add one, such as a serverless function for a static site. Provide code for the user's stack if you can't edit their project.
3. Reuse the backend's organization API token. If needed, use the organization's `uuid` to send an owner or admin to `https://app.involve.me/organization/{organization_uuid}/edit#api-tokens`. Have them create a token and set `INVOLVEME_API_TOKEN` directly in backend secrets.
4. Test through the form with a fresh email suitable for active workflows. If you can't run the form, give the remaining setup steps and ask the user to submit once. Verify the saved contact with `crm_contact_query`.

## Contact API

Send JSON to `POST /api/v1/organizations/{organization_id}/contacts` with the organization API token as a Bearer credential. Use the numeric organization `id` and the origin that issued the token.

- `email` is the only required field and the unique key for matching contacts within the organization. Send a valid email address up to 255 characters.
- `fields` accepts `first_name`, `last_name`, `phone`, `mobile`, `company`, `address`, `postcode`, `city`, `state`, and `country`. The limit is 100 characters, 20 for `postcode`, and 50 for `phone` and `mobile`, which require international calling codes. Use a supported two-letter country code.
- `properties` uses CRM property keys. Send text up to 100 characters, finite numbers, booleans, dates as `YYYY-MM-DD`, configured select labels, or non-empty arrays of multi-select labels.
- `tags.add` accepts 1–32 distinct tag names up to 255 characters each. Missing tags are created. Omit `tags` if there are none to add.
- `on_duplicate` defaults to `update`, which overwrites supplied values, keeps omitted values, and adds tags. Use `null` to clear a field or property. `skip` leaves an existing contact untouched and creates no tags. Both modes create a contact for a new email.

`201` and `200` return `contact_uuid` for creates and updates respectively. `204` has an empty body for a skipped duplicate.

## Troubleshooting

Start with the backend's HTTP status and redacted response body.

- `401` Check the configured token, its expiry or revocation, and whether its creator is active.
- `403` Check the token's organization and its creator's update permission.
- `404` Check the origin and numeric organization ID.
- `409` A contact or tag save is in progress. Retry shortly. A delayed update can overwrite newer values.
- `422` Fix the reported validation errors, including stale property keys or labels.
- `429` Respect `Retry-After`.

## Test the API directly

Use the token's origin for `INVOLVEME_API_BASE_URL`, usually `https://app.involve.me`, and the numeric ID for `INVOLVEME_ORGANIZATION_ID`. Replace `alex@example.com` with the test address.

```bash
curl --silent --show-error --fail-with-body \
  "${INVOLVEME_API_BASE_URL}/api/v1/organizations/${INVOLVEME_ORGANIZATION_ID}/contacts" \
  -H "Authorization: Bearer ${INVOLVEME_API_TOKEN}" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  --data '{"email":"alex@example.com","fields":{"first_name":"Alex"}}'
```
