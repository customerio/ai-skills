---
name: customerio-webhooks
description: Write an endpoint that receives webhooks from Customer.io and verifies them, both reporting webhooks (email, push and SMS delivery events such as sent, delivered, opened, clicked, bounced, spammed, unsubscribed, and subscription changes) and requests sent by a journey's webhook action. Use when building a Customer.io webhook handler, syncing bounces or unsubscribes back to an app's database, checking the X-CIO-Signature header, or debugging webhooks that fail, repeat or arrive late.
license: MIT
---

# Receive Customer.io webhooks

Customer.io calls an app's endpoint in two ways:

- **Reporting webhooks** report what happened to messages and people:
  an email was delivered, opened, clicked or bounced, a person unsubscribed.
  They are set up under Integrations > Reporting Webhooks, and each one has
  its own signing key shown there.
- **Webhook actions** are a step in a journey or automation that sends a
  request the customer designs, such as "POST this person's data to our
  API". They are signed with the workspace's webhook signing key, found under
  Settings > API & Webhook Credentials > Webhook signing keys.

Both use the same signature scheme. Only the key differs.

## Rules that matter most

1. **Verify the signature on the raw body**, before parsing JSON. Parsing and
   re-serializing changes the bytes and the check fails.
2. **Answer 2xx fast, then do the work.** Reporting webhooks time out after
   4 seconds. Put the event on a queue or a background job and return `200`.
3. **Expect duplicates and handle them.** Deliveries retry, so key reporting
   events on `event_id` and skip ones already processed. Webhook actions send
   an `X-CIO-Idempotency-Key` header for the same purpose.
4. **Ignore fields you do not know.** Customer.io adds payload fields over
   time.
5. **Keep the signing key a secret** in the backend environment, such as
   `CUSTOMERIO_WEBHOOK_SIGNING_KEY`.

## Verifying the signature

Every request carries two headers:

- `X-CIO-Timestamp`: Unix time in seconds when the request was signed.
- `X-CIO-Signature`: lowercase hex HMAC-SHA256 of the string
  `v0:<timestamp>:<raw body>`, keyed with the signing key.

To verify: build that string from the header and the raw bytes, compute the
HMAC, and compare in constant time. Also reject timestamps far from now, so
a captured request cannot be replayed later. Five minutes is a reasonable
window. Customer.io does not set one, so pick what fits the app.

### Node (Express)

```javascript
import crypto from "node:crypto";
import express from "express";

const SIGNING_KEY = process.env.CUSTOMERIO_WEBHOOK_SIGNING_KEY;
const MAX_SKEW_SECONDS = 300;

export function isValidCioSignature(rawBody, timestamp, signature) {
  if (!timestamp || !signature) return false;
  const ts = Number(timestamp);
  if (!Number.isInteger(ts) || Math.abs(Date.now() / 1000 - ts) > MAX_SKEW_SECONDS) return false;

  const expected = crypto
    .createHmac("sha256", SIGNING_KEY)
    .update(`v0:${timestamp}:`)
    .update(rawBody)
    .digest();
  const given = Buffer.from(signature, "hex");
  return given.length === expected.length && crypto.timingSafeEqual(given, expected);
}

const app = express();

app.post("/webhooks/customerio", express.raw({ type: "*/*" }), (req, res) => {
  const ok = isValidCioSignature(
    req.body,
    req.get("X-CIO-Timestamp"),
    req.get("X-CIO-Signature"),
  );
  if (!ok) return res.sendStatus(401);

  const event = JSON.parse(req.body.toString("utf8"));
  enqueueCustomerioEvent(event);
  res.sendStatus(200);
});
```

`express.raw` must apply to this route even if the app uses
`express.json()` elsewhere. In Next.js route handlers, read the body with
`await request.text()` and verify that string before `JSON.parse`.

### Python (Flask)

```python
import hashlib
import hmac
import os
import time

from flask import Flask, abort, request

SIGNING_KEY = os.environ["CUSTOMERIO_WEBHOOK_SIGNING_KEY"].encode()
MAX_SKEW_SECONDS = 300


def is_valid_cio_signature(raw_body, timestamp, signature):
    if not timestamp or not signature:
        return False
    try:
        ts = int(timestamp)
    except ValueError:
        return False
    if abs(time.time() - ts) > MAX_SKEW_SECONDS:
        return False
    expected = hmac.new(SIGNING_KEY, f"v0:{timestamp}:".encode() + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature.lower())


app = Flask(__name__)


@app.post("/webhooks/customerio")
def customerio_webhook():
    raw = request.get_data()
    if not is_valid_cio_signature(raw, request.headers.get("X-CIO-Timestamp"), request.headers.get("X-CIO-Signature")):
        abort(401)
    enqueue_customerio_event(request.get_json(force=True))
    return "", 200
```

In Django, verify `request.body`. In FastAPI, verify `await request.body()`.

### Go (net/http)

```go
package webhooks

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"math"
	"net/http"
	"os"
	"strconv"
	"time"
)

const maxSkew = 5 * time.Minute

func ValidCioSignature(key, body []byte, timestamp, signature string) bool {
	ts, err := strconv.ParseInt(timestamp, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-ts)) > maxSkew.Seconds() {
		return false
	}
	given, err := hex.DecodeString(signature)
	if err != nil {
		return false
	}
	mac := hmac.New(sha256.New, key)
	mac.Write([]byte("v0:" + timestamp + ":"))
	mac.Write(body)
	return hmac.Equal(given, mac.Sum(nil))
}

func Handler(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(io.LimitReader(r.Body, 1<<20))
	if err != nil {
		http.Error(w, "bad body", http.StatusBadRequest)
		return
	}
	key := []byte(os.Getenv("CUSTOMERIO_WEBHOOK_SIGNING_KEY"))
	if !ValidCioSignature(key, body, r.Header.Get("X-CIO-Timestamp"), r.Header.Get("X-CIO-Signature")) {
		http.Error(w, "invalid signature", http.StatusUnauthorized)
		return
	}
	var event map[string]any
	if err := json.Unmarshal(body, &event); err != nil {
		http.Error(w, "bad json", http.StatusBadRequest)
		return
	}
	enqueueCustomerioEvent(event)
	w.WriteHeader(http.StatusOK)
}
```

## Reporting webhook payloads

Each request is one event. A trimmed `email` / `delivered` example:

```json
{
  "event_id": "01E4C4CT6YDC7Y5M7FE1GWWPQJ",
  "object_type": "email",
  "metric": "delivered",
  "timestamp": 1613063089,
  "data": {
    "customer_id": "user-123",
    "identifiers": { "id": "user-123", "email": "ada@example.com", "cio_id": "a3000001" },
    "delivery_id": "RPILAgUBcRhIBqSfeiIwdIYJKxTY",
    "recipient": "ada@example.com",
    "transactional_message_id": 3
  }
}
```

- `object_type` is the kind of thing: `email`, `push`, `sms`, `in_app`,
  `webhook`, `customer` and others.
- `metric` is what happened. For email: `sent`, `delivered`, `opened`,
  `clicked`, `converted`, `bounced`, `dropped`, `deferred`, `spammed`,
  `unsubscribed`, `failed`, `undeliverable` and a few more. For `customer`:
  `subscribed`, `unsubscribed`, `cio_subscription_preferences_changed`.
- `data` depends on the event. Message events carry `delivery_id` (it
  matches the `delivery_id` a transactional send returned), `recipient`,
  `identifiers`, and an ID for what sent it, such as
  `transactional_message_id`, `campaign_id` or `newsletter_id`. `clicked`
  adds `href` and `link_id`. Failures add `failure_message`. `customer`
  events carry `email_address` instead of `recipient`. Read fields
  defensively.
- Switch on `object_type` and `metric` together, and treat unknown pairs as
  no-ops.

Common uses:

- `email` / `bounced` or `spammed`: mark the address as bad in the app, so
  the app stops offering features that depend on email reaching that person.
- `customer` / `unsubscribed` or `cio_subscription_preferences_changed`: mirror
  the preference into the app's own settings page.
- `email` / `delivered` for a transactional `delivery_id`: show "sent" in
  the app's UI.

Choose only the events the app uses when creating the webhook. Opens and
clicks are high volume, and by default only the first open and first click
per message are sent.

## Delivery, timeouts and retries

**Reporting webhooks**

- Timeout is 4 seconds. Only a 2xx counts as success.
- On some errors (such as 400, 401, 403, 404, 410, 429, 500, 502, or a
  refused connection) Customer.io waits an hour before retrying. Other
  failures retry with exponential backoff for up to seven days.
- While one call is failing, later calls for that webhook queue behind it.
  An endpoint that is down for an hour delays every event after it.

**Webhook actions**

- Timeout is 16 seconds.
- Retried up to 11 times over about an hour on a timeout, 408, 409, 429 or
  5xx. A 429 also slows the sender down.
- The same `X-CIO-Idempotency-Key` repeats on retries and manual resends, so
  store it and skip repeats.
- The response body can be used later in the journey and is capped at 100 KB.

## Testing

- Unit test the verifier with a signature computed by the same formula and a
  fixed key, plus three failure cases: a changed body, a wrong key, and an
  old timestamp.
- To see real requests, point a webhook at a tunnel to the local server
  (for example `ngrok http 3000`) and trigger the event, such as a test
  transactional send to an address the user owns.

## Done means

- The signature is checked on the raw body with a constant-time compare and
  a timestamp window, using the right key for the kind of webhook.
- The handler returns 2xx quickly and does the work in the background.
- Duplicates are skipped by `event_id` or `X-CIO-Idempotency-Key`.
- Unknown events and fields are ignored, not errors.

Docs: https://docs.customer.io/integrations/api/webhooks/
