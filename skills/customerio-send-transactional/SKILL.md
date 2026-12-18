---
name: customerio-send-transactional
description: Write backend code that sends Customer.io transactional messages (email, push, SMS, in-app, inbox) through the Transactional API, POST /v1/send/*. Use when adding a welcome email, password reset, receipt, order confirmation, magic link, OTP, or any one-to-one triggered message to an app that uses Customer.io, or when fixing such code (401s, wrong key, Basic vs Bearer auth, EU region, empty messages, duplicate sends). Covers Node, Python, Go and raw HTTP, auth, regions, auto_create vs templates designed in Customer.io, attachments, scheduling, error handling and verifying delivery.
license: MIT
---

# Send transactional messages with Customer.io

A transactional message is one message to one person, caused by something
that person did: a signup, a password reset, a purchase. The app's backend
sends it by POSTing to the Transactional API. No Customer.io SDK is needed.
The HTTP request is the contract, and any HTTP client works.

Use this skill for code that sends. For tracking people and events
(`identify` / `track`), use `customerio-track-events`. For receiving delivery
events back, use `customerio-webhooks`.

## Rules that matter most

1. **Send from the backend only.** Browser and mobile code never holds the
   key. The client sends the business action to the backend, the backend
   checks it, then the backend sends the message.
2. **Auth is `Authorization: Bearer <App API key>`.** Not Basic auth. Basic
   auth with a site ID and API key is the older Track API, and it is the most
   common mistake here.
3. **Use the App API key**, created in Customer.io under
   Settings > API & Webhook Credentials, on the App API Keys tab.
   It is not the Track API key and not a CDP (Pipelines) write key. Store it
   as a backend secret, for example `CUSTOMERIO_APP_API_KEY`. Never commit it,
   log it, or ship it to a client.
4. **Pick the right region.** US workspaces use `https://api.customer.io`, EU
   workspaces use `https://api-eu.customer.io`. A key from one region is
   rejected by the other. Make the base URL configurable.
5. **A 200 means accepted, not delivered.** See *Verify delivery*.
6. **Never retry a send blindly.** The endpoint has no idempotency key, so a
   retry after a timeout can send the message twice. See *Errors and
   retries*.

## Endpoints

| Channel | Endpoint |
|---|---|
| Email | `POST {base}/v1/send/email` |
| Push | `POST {base}/v1/send/push` |
| SMS | `POST {base}/v1/send/sms` |
| In-app | `POST {base}/v1/send/in_app` |
| Inbox | `POST {base}/v1/send/inbox_message` |

## Request body

Fields every channel shares:

| Field | Notes |
|---|---|
| `transactional_message_id` | The message to send: its numeric ID, or its trigger name as a string, such as `"password_reset"`. |
| `identifiers` | Who it is for, exactly one of `{"id": "..."}`, `{"email": "..."}` or `{"cio_id": "..."}`. Use the same ID the app uses in `identify`. |
| `message_data` | Values for the template, read in Liquid as `{{trigger.<key>}}`. |
| `send_at` | Optional Unix timestamp to schedule the send, at most 90 days ahead. |
| `language` | Optional locale, matched against the message's translations. Falls back to the default. |
| `send_to_unsubscribed` | Optional. When omitted, the message's own setting applies, and that setting is on for a message created from scratch, so unsubscribed people still get receipts and resets. Set `false` only for messages that should respect opt-outs. |
| `disable_message_retention` | Optional. `true` keeps the rendered body out of delivery logs. Use it for messages that carry secrets, such as reset links and one-time codes. |
| `auto_create` | Optional. With a string `transactional_message_id`, creates the message on first send. See *Where the content lives*. |
| `queue_draft` | Optional. Queues the message as a draft instead of sending it. |

Email also takes `to` (the address to send to, required), `from`,
`reply_to`, `subject`, `preheader`, `body` (HTML), `body_plain`, `cc`, `bcc`,
`headers`, `attachments` and `tracked` (link and open tracking, on by
default). Up to 15 recipients in total across `to`, `cc` and `bcc`.

Push takes `title`, `message`, `image_url`, `link`, `sound`, `custom_data`
and `custom_payload` (native `ios` / `android` overrides).

SMS takes `to` (E.164, such as `+15551234567`) and `from`. SMS has no inline
body: the API drops `body` for compliance, so the text always comes from the
message's template.

In-app and inbox messages need a message designed in Customer.io first. Do
not use `auto_create` for them: the message would be empty.

The response on success is JSON with a `delivery_id`. Log it. It is the
handle for support questions and for matching webhook events later.

## Where the content lives

Ask the user which they want before writing the call, and recommend the
first:

- **Designed in Customer.io (recommended).** Someone builds the message in
  Customer.io, including subject and sender. The code sends only
  `transactional_message_id`, `identifiers`, `to` and `message_data`.
  Marketing or design can change the email without a deploy.
- **Owned by the code.** The code sends `subject`, `from` and `body` on
  every call. Pair it with a stable string name and `auto_create: true`, so
  the first send creates the message in Customer.io for reporting, and later
  sends reuse it. Keep `auto_create: true` on every call: it is safe to
  repeat. The message in Customer.io stays an empty shell that nobody edits
  there. This fits fully dynamic mail.

String names must not look like a number (`"42"` is rejected) and must be at
most 191 characters.

Quote a `from` display name that contains a comma:
`"\"Acme, Inc\" <hello@acme.com>"`. Unquoted, the API returns 400.

## Examples

Each example sends a password reset designed in Customer.io and returns the
`delivery_id`. To send code-owned content instead, add `subject`, `from`,
`body` and `auto_create: true`, and use a string name.

### Node (18+, built-in fetch)

```javascript
const CIO_API_BASE = process.env.CUSTOMERIO_API_BASE ?? "https://api.customer.io";

export async function sendPasswordReset(user, resetUrl) {
  const res = await fetch(`${CIO_API_BASE}/v1/send/email`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.CUSTOMERIO_APP_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      transactional_message_id: "password_reset",
      identifiers: { id: String(user.id) },
      to: user.email,
      message_data: { first_name: user.firstName, reset_url: resetUrl },
      disable_message_retention: true,
    }),
    signal: AbortSignal.timeout(10_000),
  });

  if (!res.ok) {
    const detail = await res.text();
    throw new Error(`Customer.io send failed: ${res.status} ${detail}`);
  }
  const { delivery_id } = await res.json();
  return delivery_id;
}
```

### Python (requests)

```python
import os

import requests

CIO_API_BASE = os.environ.get("CUSTOMERIO_API_BASE", "https://api.customer.io")


def send_password_reset(user, reset_url):
    res = requests.post(
        f"{CIO_API_BASE}/v1/send/email",
        headers={"Authorization": f"Bearer {os.environ['CUSTOMERIO_APP_API_KEY']}"},
        json={
            "transactional_message_id": "password_reset",
            "identifiers": {"id": str(user.id)},
            "to": user.email,
            "message_data": {"first_name": user.first_name, "reset_url": reset_url},
            "disable_message_retention": True,
        },
        timeout=10,
    )
    if not res.ok:
        raise RuntimeError(f"Customer.io send failed: {res.status_code} {res.text}")
    return res.json()["delivery_id"]
```

### Go (net/http)

```go
package mail

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"time"
)

var httpClient = &http.Client{Timeout: 10 * time.Second}

func apiBase() string {
	if b := os.Getenv("CUSTOMERIO_API_BASE"); b != "" {
		return b
	}
	return "https://api.customer.io"
}

func SendPasswordReset(ctx context.Context, userID, email, firstName, resetURL string) (string, error) {
	payload, err := json.Marshal(map[string]any{
		"transactional_message_id":  "password_reset",
		"identifiers":               map[string]string{"id": userID},
		"to":                        email,
		"message_data":              map[string]string{"first_name": firstName, "reset_url": resetURL},
		"disable_message_retention": true,
	})
	if err != nil {
		return "", err
	}

	req, err := http.NewRequestWithContext(ctx, http.MethodPost, apiBase()+"/v1/send/email", bytes.NewReader(payload))
	if err != nil {
		return "", err
	}
	req.Header.Set("Authorization", "Bearer "+os.Getenv("CUSTOMERIO_APP_API_KEY"))
	req.Header.Set("Content-Type", "application/json")

	res, err := httpClient.Do(req)
	if err != nil {
		return "", err
	}
	defer res.Body.Close()

	body, _ := io.ReadAll(res.Body)
	if res.StatusCode < 200 || res.StatusCode > 299 {
		return "", fmt.Errorf("customer.io send failed: %d %s", res.StatusCode, body)
	}
	var out struct {
		DeliveryID string `json:"delivery_id"`
	}
	if err := json.Unmarshal(body, &out); err != nil {
		return "", err
	}
	return out.DeliveryID, nil
}
```

### curl

```bash
curl -sS https://api.customer.io/v1/send/email \
  -H "Authorization: Bearer $CUSTOMERIO_APP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "transactional_message_id": "welcome",
    "auto_create": true,
    "identifiers": {"id": "user-123"},
    "to": "ada@example.com",
    "from": "Acme <hello@acme.com>",
    "subject": "Welcome to Acme, {{trigger.first_name}}",
    "body": "<p>Hi {{trigger.first_name}}, thanks for signing up.</p>",
    "message_data": {"first_name": "Ada"}
  }'
```

## Attachments

`attachments` is an object that maps a file name, with extension, to the
file's content in base64:

```json
"attachments": { "receipt-1042.pdf": "JVBERi0xLjQK..." }
```

- All attachments together must be at most 2 MB of base64. A too-large
  request gets a 413.
- Executable and script types (such as `.exe`, `.js`, `.bat`, `.ps1`) are
  refused with a 403.
- File names must not contain quotes, backslashes or control characters.
- For anything large, put a link in the body instead.

## Errors and retries

| Status | Meaning | What the code should do |
|---|---|---|
| 200 | Accepted, `delivery_id` returned | Log the ID |
| 400 | Bad request, such as malformed JSON, an unquoted `from` with a comma, or a bad attachment | Fix the request. Do not retry |
| 401 | Wrong key, wrong auth scheme, or wrong region | Check Bearer, the App API key and the base URL |
| 403 | Refused, such as a forbidden attachment type | Fix the request |
| 413 | Request too large | Shrink attachments |
| 429 | Rate limited | Wait for `Retry-After`, then retry |
| 5xx, timeout | Unknown whether it was accepted | See below |

There is no idempotency key on `/v1/send/*`. Retrying a 429 is safe because
the first call was refused. Retrying after a timeout or a 5xx can send the
message twice. For messages where a duplicate hurts (receipts, codes), send
from a job queue that records the `delivery_id` and does not resend once one
exists, and accept the rare duplicate over a lost message only when the user
agrees.

## Verify delivery

A 200 means Customer.io queued the message. Before calling the work done:

1. Trigger the real code path once (sign up, request a reset) with a test
   address the user controls.
2. Confirm the backend logged a `delivery_id`.
3. Check the delivery in Customer.io: the message's Deliveries tab, or the
   person's Activity. It should reach Sent or Delivered, or show a reason.

On a new account, sending is held until Customer.io approves the account,
and email needs a verified sending domain. A held or failed delivery there
is expected and is not a code bug. Read the delivery's reason before
changing code. See `customerio-email-best-practices` for domain setup.

## Testing without sending real mail

- Point `CUSTOMERIO_API_BASE` at a local mock server in unit tests and assert
  on the request body. Do not call the real API from CI.
- For a manual end-to-end check, send to an address the user owns.
- `queue_draft: true` creates the delivery as a draft that someone can review
  and send in Customer.io.

## Done means

- The send runs in backend code, triggered after the business action
  succeeded.
- The key comes from a backend secret and the base URL is configurable.
- Errors surface with the status and body. Nothing retries blindly.
- One real send was triggered through the app and its delivery was checked,
  or the user was told exactly what is still unverified.

Docs: https://docs.customer.io/messaging/send/transactional/api/
