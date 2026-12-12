# GharLoop â€” the 90-day trigger for home services

**Live MVP:** https://kavitamotiwal.github.io/gharloop/
**Repo:** https://github.com/kavitamotiwal/gharloop

A customer-side, single-file web app built from the discovery finding: Urban Company
customers do not mainly churn because they are unhappy. The next need simply goes
unnoticed until it is urgent, and by then a local provider is the default first call.

GharLoop turns a few last-service dates into a rolling home-maintenance plan, with a
short brief for each job (why now, what to check, what to ask, what to have ready).
It creates the missing trigger inside the 90-day window without discounts, memberships,
price changes, booking, messaging, account access, or scraping.

## What it does

- **Onboarding (2 minutes):** home type, city, pets, children, cooking, water, and
  approximate last-service dates for eight core services.
- **Today:** home-health score, next job, overdue/due-now cards with the reason and date.
- **Plan:** everything grouped by overdue / due now / next 90 days / on track.
- **Brief:** per-service checklist, questions to ask, what to have ready, after-care.
  Copy it, share it, or download an `.ics` calendar reminder.
- **Assistant:** answers about "what next", seasonal plans (summer, monsoon, winter,
  festive), hard water, pets, and what to ask a technician. Uses a private local
  planner by default; an optional OpenAI key (stored only in the browser) enables
  cloud answers with local fallback. On-device Chrome AI is used when available.
- **My home:** edit the profile, update service dates, export/import JSON, reset.
- **No backend.** All data lives in `localStorage`; nothing is sent anywhere except
  an optional user-supplied OpenAI key request.

## Try it like a mentor (about 3 minutes)

1. Open https://c8sq8c.csb.app/
2. Click **Skip â€” load a demo home** (or complete the two-step onboarding with your
   own dates).
3. On **Today**, open **Brief** on the top job. Read the checklist and questions.
4. Click **Add to calendar** â€” an `.ics` reminder downloads.
5. Click **Assistant**, ask *"What should I service next?"* then *"I have hard water.
   What should I watch?"*
6. Go back to **Plan** and confirm the groupings; use **Mark done** on a job and see
   the next window move.
7. Reload the page â€” the plan persists.

## Evidence behind the design

From the discovery engine in `..\urbancompany-discovery\`:

- 20 eligible survey respondents; 56% of decided respondents booked again within
  90 days (95% CI 32â€“81%).
- 10 of 11 non-returners (91%) named a local provider or another platform as their
  first call; 8 (73%) had no further need at the time.
- 150 public App Store reviews contained **zero** mentions of those two drivers;
  complaint volume clustered on service execution (30), scheduling breadth (18) and
  price (11). Public posts over-represent bad experiences and cannot see silent
  non-returners, so they were used only as a cross-check, never for sizing.

## Constraints respected

- No discounts, coupons, memberships, pricing changes, or professional pay changes.
- No booking, no messages to Urban Company or professionals, no account actions.
- No Urban Company scraping; only customer-entered data plus public maintenance
  guidance baked into the briefs.
- Works offline after first load; optional AI is bring-your-own-key.

## Files and deployment

- `index.html` â€” the entire app (HTML, CSS, JS). No build step, no dependencies.
- `deploy3.py` â€” publishes `index.html` as a static CodeSandbox and prints the URL.
  Re-run it after edits; it returns a new `https://<id>.csb.app/` URL. The static
  template needs `sandbox.config.json` with `{"template":"static"}`.
- `app.check.js` â€” extracted script used for `node --check` syntax validation.

Hosting note: the CodeSandbox URL is public HTTPS and does not depend on this
machine. If a longer-lived branded domain is preferred, the same folder can be
dropped on Netlify/Vercel/GitHub Pages with no changes.
