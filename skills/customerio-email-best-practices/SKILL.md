---
name: customerio-email-best-practices
description: Guidance for getting email sent through Customer.io delivered and compliant. Covers sending domain setup (SPF, DKIM, DMARC, MX), why a new account's sends are held, transactional vs marketing mail and unsubscribes, bounces, spam complaints and suppression lists, CAN-SPAM and GDPR basics, and safe testing. Use when setting up email for an app that uses Customer.io, when emails are not arriving, land in spam, or show "previously bounced" or "marked as spam", or when deciding whether a message should reach unsubscribed people.
license: MIT
---

# Email best practices with Customer.io

Code can call the API correctly and the mail can still go nowhere. Most
"Customer.io isn't sending" problems are one of four things: the account is
not approved yet, the sending domain is not verified, the address is
suppressed, or the person is unsubscribed. Check those before changing code.

## 1. New accounts: sending is held until approval

Customer.io accepts API calls and tracks data from day one, but holds real
sends until it approves the account. A held delivery on a new account is
expected. Finish the integration anyway, then point the user to the account
approval and domain steps in their Customer.io settings.

## 2. Verify a sending domain

Email must come from a domain the user controls and has verified in
Customer.io, in the workspace's email settings. Customer.io shows the exact
DNS records to add. They go on a workspace-specific subdomain such as
`cio12345.example.com`, not on the root domain, so they do not clash with
the company's existing mail setup.

| Record | Purpose |
|---|---|
| MX | Return path, so bounces come back to Customer.io |
| TXT (SPF) | Authorizes Customer.io to send for the subdomain |
| TXT (DKIM) at `cio._domainkey.<subdomain>` | Signs messages. 2048-bit by default; a long value can be split into quoted strings in one record |
| TXT (DMARC) at `_dmarc` | Tells mailbox providers what to do with mail that fails checks. The minimum is `v=DMARC1; p=none` |

- Both SPF and DKIM must verify.
- If the company's DMARC policy uses strict alignment (`aspf=s` or
  `adkim=s`), it has to be relaxed for Customer.io to send through its own
  servers.
- Verification often takes minutes and can take up to 72 hours while DNS
  spreads.
- Sending domains are managed in the Customer.io app, not through the API.
  Give the user the steps; do not try to automate them.
- The `from` address in code must use a verified domain.

## 3. Transactional vs marketing

**Transactional** mail is a direct result of something the person did, such
as a receipt, password reset, security alert or account notice. People
expect it even after opting out of marketing.

**Marketing** mail is promotional: newsletters, offers, re-engagement.

- Transactional messages reach unsubscribed people by default: the
  message's "send to unsubscribed people" setting is on for a new message,
  and a request's `send_to_unsubscribed` overrides it. Turn it off only for
  messages that should honor opt-outs.
- Keep transactional mail free of promotions. Adding a sales pitch to a
  receipt can make it marketing under CAN-SPAM and GDPR, and then it must
  respect opt-outs.
- For high volume, consider a separate subdomain for transactional mail, so
  a marketing campaign that draws complaints does not hurt password resets.
  Customer.io can also send transactional mail from its own IP pool, which
  needs a separate verified domain used only for transactional sends.

## 4. Unsubscribes and consent

- Marketing mail needs a working unsubscribe link and a physical mailing
  address in the footer. Customer.io's subscription center handles the link
  and preferences: use it rather than building one.
- In the app, record consent where it happens (signup checkbox, settings
  page) and send it to Customer.io as a profile attribute with `identify`.
- The global `unsubscribed` attribute blocks marketing sends. Topic and
  channel preferences in the subscription center can block them too.
- Mirror unsubscribes back into the app with a reporting webhook if the app
  shows its own email settings (see `customerio-webhooks`).
- Under GDPR, delete a person in Customer.io when they ask to be forgotten,
  not only in the app's database.

## 5. Bounces, complaints and suppression

- A **hard bounce** (the address does not exist) puts the address on the
  workspace's bounce list. A **spam complaint** puts it on the spam list.
  Later email to either list is dropped, with a delivery reason like "Not
  delivering to previously bounced address" or "Not delivering to a user who
  marked your messages as spam".
- That is the system working. Do not work around it by changing the address
  or resending. An admin can remove an address in Settings > Email >
  Suppression list, but a complaint means the person asked not to get this
  mail, and repeat complaints hurt delivery for everyone else.
- **Soft bounces** (a full mailbox, a server that is down) are temporary.
  Watch for addresses that soft bounce again and again, and stop sending
  marketing to them.
- Keep lists clean: confirm email addresses at signup, and stop sending
  marketing to people who have not opened anything in months.

## 6. Debugging a message that did not arrive

Work through these in order, using the delivery in Customer.io (the
message's Deliveries tab or the person's Activity) and its reason:

1. Was the API call accepted? The app should have logged a `delivery_id`.
2. Is the account approved and the domain verified?
3. Is the delivery held, failed, or dropped, and what is the reason?
4. Is the person unsubscribed, and does the message honor opt-outs?
5. Is the address on the bounce or spam list?
6. Did it deliver but land in spam? Check authentication passed (SPF, DKIM
   and DMARC in the received message's headers), and look at the content:
   misleading subject lines, image-only bodies, and link shorteners all
   hurt.

## 7. Testing safely

- Send tests to addresses the user owns. Never to real customers, and never
  to made-up addresses at real domains: those bounce and count against the
  sender.
- Do not call the real API from automated tests. Point the base URL at a
  mock server instead.
- Customer.io's test groups and test sends let someone preview a message
  before it goes live.

Docs: https://docs.customer.io/journeys/channels/email/deliverability/authentication/
