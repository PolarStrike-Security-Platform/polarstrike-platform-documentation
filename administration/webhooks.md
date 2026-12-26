---
description: "Tell a program of your own what happens in a tenant: add a webhook, choose its events, prove who sends them, and see what waits."
tags: [Platform, Administration, Integrations]
publishedAt: "2026-12-25"
updatedAt: "2026-12-25"
---

# Send events to your own programs with webhooks

A webhook sends an event to an address of yours as soon as it happens, for example when an alert was created or a scan finished. Use it for a program that you wrote or that has no connector in the [Catalog](add-an-integration.md).

## Before you begin

- The tenant selected in the scope menu. A webhook belongs to one tenant. See [Tenants and scopes](../concepts/realms-and-scopes.md).
- An address that takes a `POST` request with JSON and that the Control Plane can reach. See [Use a proxy](../infrastructure/use-a-proxy.md) if it is behind one.
- If the receiver asks for a sign-in, the credential stored as a secret. See [Store and rotate secrets](manage-secrets.md).

## Add a webhook

1. Open **Integrations**, **Webhooks**, and select **Add webhook**.
2. Enter a **Name** and the **Endpoint URL**.
3. Choose the events. **Every event, also of technologies that are added later** sends all of them.
4. Choose under **Signs in with** how the receiver knows that an event comes from this platform.
5. Select **Add webhook**, then **Send test event** in its row.

| Signs in with | What the receiver gets |
| --- | --- |
| **None** | No credential. |
| **Bearer token** | `Authorization: Bearer` with the secret. |
| **Username and password** | `Authorization: Basic`. The secret holds `name:password`. |
| **Custom header** | The secret in the header you name, for example `X-API-Key`. |
| **HMAC signature** | `X-PolarStrike-Signature: sha256=` followed by the HMAC-SHA256 of the body in hexadecimal, made with the secret. |

A webhook of one page of a technology is the same webhook: the one you add under **Scans** in Keystone also appears here.

## What the receiver gets

```json
{
  "event_id": "7e0c3f0e-5c1b-4a55-9d3e-0f5a3c1f8a42",
  "event_type": "alert.created",
  "occurred_at": "2026-12-25T09:30:00+00:00",
  "data": {}
}
```

`data` describes what happened. The headers `Idempotency-Key` and `X-PolarStrike-Delivery-ID` hold the same value for every attempt of one event. A receiver that was interrupted can get an event a second time and knows it by this value.

Any answer from 200 to 299 means that the event arrived. Answer first and do the work afterwards: the platform waits as long as **Request timeout (ms)** says, 5 seconds at first.

## What waits, and how long

- When the receiver does not answer, its events wait, and the platform tries again until it does. **Waiting events** shows how many there are and when the next attempt is made.
- An event that waited for 3 days is given up.
- An event that the receiver refuses is tried again for about eight hours. It is given up only when the receiver took a later event.
- A successful test and every saved change send what waits at once.

**Deliveries** in the row of a webhook shows the last attempts and what the receiver answered.

## Change, switch off or delete a webhook

Select **Edit** in its row. Without **Send events**, the webhook gets nothing, and new events are not kept for it. **Delete** removes the webhook, its history and the events that wait for it.

## Who can do what

| You want to | Permission |
| --- | --- |
| See the webhooks and their deliveries | `webhooks:read` |
| Add, change, test or delete a webhook | `webhooks:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Not delivering** | The receiver did not answer the last event, or it refused it. | Open **Deliveries** and read the answer. Then select **Send test event**. |
| "Refused the credentials" | The receiver answered 401 or 403. | Check the secret of the webhook and how the receiver wants it. |
| "The platform cannot send to this address." | The address leads to the Control Plane itself or is not allowed. | Enter the address under which the Control Plane reaches the receiver. |
| "A header cannot be named ..." | Every request has this header already, or the name has other signs than letters, digits and hyphens. | Choose another name, for example `X-API-Key`. |

## Next steps

- [Add an integration from the Catalog](add-an-integration.md)
- [Send records to a syslog server](send-records-to-a-syslog-server.md)
- [Store and rotate secrets](manage-secrets.md)
