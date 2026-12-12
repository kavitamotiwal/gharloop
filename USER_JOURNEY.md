# GharLoop — MVP user journey

**Live:** https://kavitamotiwal.github.io/gharloop/
**Product:** a customer-side "home memory" that turns last-service dates into a rolling plan and a per-job brief. No booking, no messaging, no account actions, no scraping.

## 1. Who this is for

| Persona | Situation | What breaks today |
|---|---|---|
| **Meera, 34, Mumbai, 3BHK** | Works full time, manages the home, has pets, hard water | After an AC service she has no reason to think about the next home job until something breaks. Then she calls the local technician. |
| **Rohan, 29, Bengaluru, 2BHK** | Rents, price-sensitive, books only when needed | Uses whoever is fastest at the moment of need; no memory of what was done when. |
| **The silent non-returner** | Completed a job, never came back, never complained | Leaves no public trace. This is the majority of the problem, and review mining cannot see them. |

**Job to be done:** "Keep my home running without having to remember what's due — and without being sold to."

## 2. The journey at a glance

```
Job completed ──► GharLoop remembers ──► "Due" window ──► Brief ──► Customer acts
      ▲                                                              │
      └──────────── Mark done ◄── service happens ◄──────────────────┘
```

| # | Stage | User goal | What they see | What they do | System behaviour |
|---|---|---|---|---|---|
| 1 | Arrive | "Is this useful?" | Hero: *"Let's give your home a memory"* | Reads 2-line promise | No signup, no data request |
| 2 | Onboard | Get value fast | 2 steps: home profile → last-service dates | Answers 6 short fields, picks approximate months; can skip to demo | Builds profile in `localStorage` |
| 3 | Today | "What needs attention?" | Greeting, **next job**, home-health ring, overdue/due-now cards | Scans the top 3, opens the next one | Ranks by time-to-due, importance, season |
| 4 | Brief | "What do I actually do?" | Why now, checklist, questions, what to have ready, time, after-care | Reads; copies, shares, or adds calendar reminder | Generates brief from service + profile |
| 5 | Act (outside app) | Get it done | Calendar reminder / copied brief | Books with whoever they choose; shows the brief | No booking, no contact |
| 6 | Mark done | Keep the plan honest | Toast: *"AC service marked done. Next window: 13 Jun 2027."* | Taps **Mark done** or edits the date | Recomputes the next window |
| 7 | Return | "What's next?" | Updated Today + Plan | Checks in monthly-ish | Persists locally across visits |

## 3. Stage by stage

### Stage 1 — Arrival (5 seconds)
- **Intent:** decide whether this is another booking app.
- **Sees:** "Your home's memory, so the next service doesn't slip." Footer states it does not book, contact anyone, or act on the account.
- **Design choice:** no login and no permissions before value. The privacy promise is visible before any data entry.
- **Exit:** **Continue** or **Skip — load a demo home**.

### Stage 2 — Onboarding (under 2 minutes)
- **Step 1 — the home:** name (optional), city, home type, cooking frequency, pets, children, water hardness. Six fields, all pre-filled with sane defaults.
- **Step 2 — the history:** eight core services (AC, deep cleaning, purifier, geyser, chimney, pest, washing machine, fridge), each with *Not sure / this month / 3 / 6 / 9 / 12 / 24 months ago*.
- **Key affordance:** "Approximate is fine… leave as Not sure." This protects the silent non-returner who genuinely does not remember.
- **Result:** a home-health score, a ranked plan, and the first "next job" answer.
- **Failure handling:** if a date is unknown, the card says *"Tell GharLoop when this was last done and it will work out the next window"* instead of inventing one.

### Stage 3 — Today (the trigger moment)
- **Headline:** *"Your next home job is AC service."*
- **Reason string:** *"Last done 13 Jun 2026 · usually every 6 months · next around 13 Dec 2026. Best window: before summer."*
- **At a glance:** services tracked, overdue count, due-now count, home-health ring.
- **Cards:** status pill (Overdue / Due now / Coming up / On track), urgency bar, and three actions — **Brief**, **Remind**, **Mark done** — plus an inline date field.
- **Why this matters:** this is the moment the old journey lacked. The need is visible before it becomes urgent, which is the only point where a planned booking is possible.

### Stage 4 — Brief (the value moment)
- **Header:** service, status, and the same factual reason.
- **Body:** why now; a 3-item checklist; 3 questions to ask before work starts; what to have ready; typical duration; after-care tip.
- **Actions:** **Copy brief**, **Add to calendar** (downloads a real `.ics` with a one-day reminder), **Share** (Web Share or clipboard fallback).
- **Constraint:** the brief is a plan, not an order. It never names Urban Company as the provider or sends anything anywhere.

### Stage 5 — Act (outside the product)
- The customer books with whichever provider they prefer. GharLoop contributes intent, timing, and a better-specified job — not a transaction.
- **Instrumentation available today:** whether a brief was opened, copied, or added to a calendar. The actual booking is deliberately outside the product boundary.

### Stage 6 — Mark done (the loop closes)
- One tap sets the last-service date to today and immediately recomputes the next window, so the plan stays honest even if the provider was someone else.
- **New behaviour:** each completed job becomes the start of the next cycle instead of the end of the relationship.

### Stage 7 — Return and assistant
- **Plan:** everything grouped by *Overdue / Due now / Coming up (90 days) / On track*.
- **Assistant:** "What should I service next?", "Plan my pre-summer maintenance", "What do I ask the AC technician?", "I have hard water — what should I watch?", "I have pets — what changes?"
- **Answers use** the home profile, service dates, and public maintenance guidance. Local planner by default; optional cloud AI with the user's own key, with local fallback.

## 4. The 90-day loop

| Day | What happens | User action | Product role |
|---|---|---|---|
| 0 | Anchor service completed | Enters the date (or marks done) | Turns a transaction into a schedule |
| 1–7 | Novelty fades | Nothing | Plan still visible next visit |
| ~30 | Another service approaches | Opens Today, reads the brief | Surfaces the next job early |
| ~60 | Calendar reminder / plan review | Adds reminder, copies brief | Converts intent into a dated intent |
| ~90 | The window arrives | Books — anywhere | Supplies the trigger and the spec |

## 5. Where AI is used (and where it is not)

| Moment | AI role | Guardrail |
|---|---|---|
| Brief | Generates the checklist, questions, prep list from service + profile | Template-bound, no invented prices or promises |
| Assistant | Explains, prioritises, plans seasons, adapts to pets/hard water | System prompt forbids booking, contacting, pricing, account actions |
| Mode | Local rule planner by default; optional cloud model or on-device model | Clear label in the UI; fallback if the model is unavailable |
| Not AI | Due-date maths, ranking, status | Deterministic and inspectable |

## 6. Edge cases designed for

- **"I don't remember when it was done"** → Not sure is a first-class answer; the card asks instead of guessing.
- **User has pets / hard water / daily cooking** → briefs and seasonal advice adapt.
- **No cloud key** → the planner still works end to end.
- **Storage blocked** (private mode, iframe) → app keeps working in memory for the session.
- **Low attention** → one clear next action per screen; no dashboards to configure.

## 7. What success would look like

Leading indicators (measurable in this MVP):
1. Onboarding completion.
2. Brief opened for the top job.
3. Calendar reminder added or brief copied.
4. Mark done used at least once (loop closure).
5. Return visit within 30 days.

Lagging indicator (the assignment metric): share of customers who book another service within 90 days of a completed anchor booking. The journey is designed so the trigger exists before day 90, but the booking itself happens outside the product by design.

## 8. Assumptions and open questions

- **Distribution is out of scope.** The MVP is standalone, so the customer has to open it once. In a production setting the plan would be linked from the post-service completion screen — a product change UC would own, not something this MVP does.
- **"Every 6 months" is a default, not a fact.** It is visible and editable, and the brief never claims a service is mandatory.
- **No booking means no direct attribution.** The MVP can prove intent and preparation, not the transaction. A production test would need a consented follow-up survey or a booking funnel the MVP is not allowed to touch.
- **The 56% baseline comes from 20 people.** It is directional and reported with a wide confidence interval, not a precise benchmark.
