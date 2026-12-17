---
name: customerio-track-events
description: Write code that sends people and events to Customer.io with the Data Pipelines (CDP) SDKs, identify, track and page calls, from a browser app or a Node, Python or Go backend. Use when wiring Customer.io into an app, instrumenting signup, login, purchase or other product events, adding page tracking to a React, Next.js, Vue or other single-page app, or fixing events that never show up (wrong key, EU region, SSR crashes, page views counted twice, events lost in short-lived jobs).
license: MIT
---

# Track people and events with Customer.io

Customer.io builds its audiences and triggers its automations from two calls:

- `identify(userId, traits)` says who a person is and stores attributes on
  their profile, such as email, name and plan.
- `track(userId, event, properties)` records something the person did, such
  as `Order Completed`.

Browser apps add `page()` for page views. The Data Pipelines SDKs batch and
retry these calls, so use an SDK rather than raw HTTP.

Use this skill for sending data in. To send a message to one person from
code, use `customerio-send-transactional`. Mobile apps (iOS, Android, React
Native, Expo, Flutter) use Customer.io's mobile SDKs, which this skill does
not cover: see https://docs.customer.io/integrations/sdk/.

## Rules that matter most

1. **Use a Data Pipelines source write key.** In Customer.io, open Data
   Pipelines, add a source of the matching type (JavaScript for a browser,
   Node, Python or Go for a backend), and copy its write key. It is not the
   App API key and not the older Track API site ID and key.
2. **One source per runtime.** A browser app and its backend each get their
   own source and key.
3. **Browser write keys are public by design.** Put them in the framework's
   public env var. Backend write keys are secrets: read them from the
   environment, never a literal in source.
4. **Pick the region.** US workspaces use the default host. EU workspaces must
   set `https://cdp-eu.customer.io`, shown in each example below. Events sent
   to the wrong region do not show up.
5. **Use a stable user ID.** Pass the app's database ID as `userId` and put
   email and name in traits. Use the same ID everywhere, including in
   transactional sends.
6. **Identify before you track.** Call `identify` at signup, at login and
   when a session is restored, so later events attach to the right person.
7. **Do not log keys or SDK config objects.** Log milestones like
   `customerio-identify-sent` instead.
8. **Let the package manager choose SDK versions.** Run the install command
   rather than typing a version into `package.json`, `requirements.txt` or
   `go.mod` by hand. These SDKs are versioned below 1.0, so a guessed range
   like `^1.0.0` does not resolve. If you cannot install, look up the
   current version first, for example
   `npm view @customerio/cdp-analytics-node version`.

## What to instrument

Start small and real. One of each is enough to prove the integration:

- `identify` after signup and login, with `email` and any attributes
  messages will need.
- One to three `track` calls for actions that matter, such as
  `Signed Up`, `Trial Started`, `Order Completed`. Use past-tense names in
  Title Case and keep them consistent: automations match names exactly.
- In a browser app, one `page()` on load plus one per route change.

Show the user the plan (files, package, event names) before editing.

## Backend

### Node

```bash
npm install @customerio/cdp-analytics-node
```

```javascript
import { Analytics } from "@customerio/cdp-analytics-node";

export const analytics = new Analytics({
  writeKey: process.env.CUSTOMERIO_CDP_WRITE_KEY,
  // host: "https://cdp-eu.customer.io", // EU workspaces
});

analytics.identify({
  userId: user.id,
  traits: { email: user.email, name: user.name, plan: user.plan },
});

analytics.track({
  userId: user.id,
  event: "Order Completed",
  properties: { order_id: order.id, total: order.total },
});
```

Create one client per process and reuse it. In scripts, serverless functions
and jobs that exit quickly, flush before exit or the batch is lost:

```javascript
await analytics.closeAndFlush();
```

### Python

```bash
pip install customerio-cdp-analytics
```

```python
import os

from customerio import analytics

analytics.write_key = os.environ["CUSTOMERIO_CDP_WRITE_KEY"]
# analytics.host = "https://cdp-eu.customer.io"  # EU workspaces

analytics.identify(user.id, {"email": user.email, "name": user.name, "plan": user.plan})

analytics.track(user.id, "Order Completed", {"order_id": order.id, "total": order.total})
```

In scripts and short-lived workers, call `analytics.flush()` before exit.

### Go

```bash
go get github.com/customerio/cdp-analytics-go
```

```go
import (
	"os"

	analytics "github.com/customerio/cdp-analytics-go"
)

client, err := analytics.NewWithConfig(os.Getenv("CUSTOMERIO_CDP_WRITE_KEY"), analytics.Config{
	// Endpoint: "https://cdp-eu.customer.io", // EU workspaces
})
if err != nil {
	return err
}
defer client.Close()

client.Enqueue(analytics.Identify{
	UserId: user.ID,
	Traits: analytics.NewTraits().SetEmail(user.Email).SetName(user.Name).Set("plan", user.Plan),
})

client.Enqueue(analytics.Track{
	UserId:     user.ID,
	Event:      "Order Completed",
	Properties: analytics.NewProperties().Set("order_id", order.ID).Set("total", order.Total),
})
```

`Close` flushes queued events. Call it on shutdown.

### Other languages

Send to the Pipelines HTTP API with the write key as the Basic auth user
name and an empty password: `POST https://cdp.customer.io/v1/identify` and
`POST https://cdp.customer.io/v1/track` (EU: `cdp-eu.customer.io`). See
https://docs.customer.io/integrations/api/cdp/.

## Browser

Prefer loading the browser SDK on the client. It captures page context, and
it is what Customer.io's web in-app messages need.

### Apps with a bundler (Vite, webpack, Next.js and similar)

```bash
npm install @customerio/cdp-analytics-browser
```

Load the client once, at module scope, and keep the client object itself.
Do not return it from an `async` function: the client is thenable, so
`await` unwraps it and later code loses `page`, `identify` and `track`.

```javascript
// src/lib/analytics.js
import { AnalyticsBrowser } from "@customerio/cdp-analytics-browser";

export const cioanalytics = AnalyticsBrowser.load({
  writeKey: import.meta.env.VITE_CUSTOMERIO_CDP_WRITE_KEY,
  // cdnURL: "https://cdp-eu.customer.io", // EU workspaces
});

let sentPath = null;

export function sendPageOnce(path) {
  if (sentPath === path) return;
  sentPath = path;
  cioanalytics.page();
}
```

Use the framework's own public env name: `import.meta.env.VITE_*` on Vite,
`process.env.NEXT_PUBLIC_*` on Next.js, `PUBLIC_*` on SvelteKit and Astro.

Send every page view, the first included, through `sendPageOnce` from one
router hook. `sentPath` lives in module scope on purpose: React StrictMode
runs effects twice on mount in development, and a `useRef` first-render flag
lets the second run through, which counts the first page view twice.

```jsx
// React Router: mount once inside the router.
import { useEffect } from "react";
import { useLocation } from "react-router-dom";

import { sendPageOnce } from "../lib/analytics";

export function PageTracker() {
  const { pathname, search } = useLocation();
  useEffect(() => {
    sendPageOnce(pathname + search);
  }, [pathname, search]);
  return null;
}
```

Do not also call `page()` at module scope when a router hook exists, and do
not seed `sentPath` from `window.location`: under a `basename` or a hash
router the paths never match and the first view is sent twice. An app with
no router calls `sendPageOnce(window.location.pathname + window.location.search)`
once instead.

Then identify and track where the app learns who the user is and where the
action happens:

```javascript
cioanalytics.identify(user.id, { email: user.email, name: user.name });
cioanalytics.track("Trial Started", { plan: "pro" });
```

On logout, call `cioanalytics.reset()` so the next person on the device is
not merged into the last one.

### Server-rendered frameworks (Next.js, Remix, Nuxt, SvelteKit)

The load must run only in the browser. `"use client"` is not enough: client
components still render on the server, and the SDK touches `document`.
Guard the module with `typeof window !== "undefined"` or load inside a mount
effect. On the Next.js App Router, drive `sendPageOnce` from `usePathname()`
and `useSearchParams()` in a client component.

### Sites with no build step

Use the snippet Customer.io generates for the JavaScript source (Data
Pipelines > the source > its setup page). Paste it unchanged. Do not write
the loader by hand. Then read the snippet: if it already calls `.page()`,
do not add another initial `page()`. Never add a second `load(...)`. Call
`identify` and `track` on the global the snippet defines, usually
`window.cioanalytics`.

## Verify

Do not call the integration done after installing the package.

1. Run the app (or the backend path) and perform the instrumented actions
   with a test user.
2. In Customer.io, open the source under Data Pipelines and watch its live
   events. Expect `page`, `identify` with the test user ID and the `track`
   event name. Ingestion can take a short while, so check more than once.
3. Find the test person under People and confirm the traits and events.

If nothing arrives, check in this order: the key belongs to a Data Pipelines
source of the right type, the region host matches the workspace, the code
path actually ran, the browser load runs only on the client, short-lived
processes flush before exit, and the browser console and network tab show
requests to `cdp.customer.io` or `cdp-eu.customer.io` without errors.

## Done means

- The right source key for each runtime, from config, with the region set.
- `identify` with a stable ID at signup and login, and at least one
  meaningful `track`.
- In a browser app, exactly one page view per load and per navigation.
- Events seen arriving in Customer.io, or the user told exactly what is not
  yet verified.

Docs: https://docs.customer.io/integrations/data-in/
