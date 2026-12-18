# Sources

The `customerio-*` skills restate facts that also live in Customer.io's docs
and in the skills the Customer.io CLI and MCP server serve (`cio skills read
<path>`). When one of those sources changes, update the matching skill.

| Skill | Served skills | Docs | Code |
|-------|---------------|------|------|
| `customerio-integrate` | `cio/integration.md` | | |
| `customerio-track-events` | `cio/sdk_setup.md`, `cio/integration_web.md`, `cio/integration_backend.md`, `cio/sdk_troubleshooting.md` | https://docs.customer.io/integrations/data-in/ | [cdp-analytics-js](https://github.com/customerio/cdp-analytics-js), [cdp-analytics-python](https://github.com/customerio/cdp-analytics-python), [cdp-analytics-go](https://github.com/customerio/cdp-analytics-go) |
| `customerio-send-transactional` | `fly-api/transactional_send.md` | https://docs.customer.io/integrations/api/app/sendemail/, https://docs.customer.io/integrations/api/limits/ | |
| `customerio-webhooks` | `fly-api/webhooks.md` | https://docs.customer.io/integrations/api/webhooks/, https://docs.customer.io/messaging/send/workflows/webhooks/action/ | |
| `customerio-email-best-practices` | `fly-api/subscriptions.md`, `fly-api/suppressions.md` | https://docs.customer.io/journeys/channels/email/deliverability/authentication/, https://docs.customer.io/messaging/send/transactional/email/ | |
