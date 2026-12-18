---
name: customerio-integrate
description: Plan and wire Customer.io into an existing codebase, choosing what to build first and which keys go where. Use when someone says "add Customer.io to my app", "set up Customer.io", "integrate Customer.io", "connect our app to Customer.io", or asks how the pieces fit (tracking, transactional email, webhooks, mobile SDKs) before writing code. Routes to customerio-track-events, customerio-send-transactional, customerio-webhooks and customerio-email-best-practices.
license: MIT
---

# Integrate Customer.io into an app

Customer.io needs to know who people are and what they do, then it sends
messages based on that. An integration has up to three parts, built in this
order:

1. **Data in:** `identify` and `track` from the app. Skill:
   `customerio-track-events`.
2. **Messages out from code:** transactional sends from the backend, such as
   a welcome email or password reset. Skill: `customerio-send-transactional`.
3. **Events back:** webhooks for bounces, unsubscribes and deliveries.
   Skill: `customerio-webhooks`.

Most apps need part 1 and often part 2. Part 3 is only needed when the app
reacts to what happened to messages.

## Step 1: Detect the stack

| What the project has | Path |
|---|---|
| Browser app (React, Vue, Svelte, Angular, Next.js pages, plain HTML) | Browser SDK, in `customerio-track-events` |
| Node, Python or Go backend | Backend SDK, in `customerio-track-events`; transactional sends from here |
| Other backend (Ruby, PHP, Java, .NET) | Pipelines HTTP API for tracking, plain HTTP for transactional sends |
| iOS, Android, React Native, Expo, Flutter | Customer.io's mobile SDKs: https://docs.customer.io/integrations/sdk/ |

A web app with a backend usually gets browser tracking plus backend
transactional sends. A mobile app usually gets the mobile SDK plus backend
transactional sends. Keep transactional sends in the backend in every case.

## Step 2: Show the plan before editing

Tell the user, in plain words:

- which app and folders you found
- what you will wire: for example "browser tracking with one page view, one
  identify at login, and a `Signed Up` event"
- which files you will add or change and which packages you will install
- which keys they need to create in Customer.io, and the env var names

Get one approval for the plan, then carry it out. Ask again only if the
work changes: a different package, files you did not mention, a new key.

Ask before adding transactional sends if the user did not request them.
Explain what they are (welcome emails, resets, receipts) and let them
choose.

## Step 3: Keys

| Key | Where it comes from | Used for | Where it lives |
|---|---|---|---|
| Data Pipelines source write key, JavaScript source | Data Pipelines > the source | Browser `identify`, `track`, `page` | Public client env var; safe in the browser |
| Data Pipelines source write key, backend source | Data Pipelines > the source | Backend `identify`, `track` | Backend secret |
| App API key | Settings > API & Webhook Credentials | Transactional sends | Backend secret only |
| Webhook signing key | The reporting webhook's settings, or the workspace's webhook signing keys | Verifying incoming webhooks | Backend secret only |

Never put the App API key or a signing key in browser or mobile code. Never
log any key. Ask the user to paste keys into their env files themselves
rather than into the chat.

The user also needs to know their workspace's region. EU workspaces use
different hosts for every API, and each skill shows the EU setting.

## Step 4: Build, then prove it works

Follow the matching skill for each part. The work is done only when each
part has one real signal:

- Tracking: the test person and events appear in Customer.io.
- Transactional: one send through the app's real code path returned a
  `delivery_id`, and the delivery shows Sent, Delivered or a clear reason.
- Webhooks: a signed request was verified and handled.

On a new account, sends are held until Customer.io approves the account, and
email needs a verified sending domain. Neither blocks tracking. Report it
as the next step for the user, not as a failure. See
`customerio-email-best-practices`.

## Step 5: Report the boundary

Finish with what is wired (tracking only, or tracking plus transactional),
the proof that Customer.io received it, anything still held for approval
or a domain, and the next useful step, such as building the first
automation on the `Signed Up` event in Customer.io.
