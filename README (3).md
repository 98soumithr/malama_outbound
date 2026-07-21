# Kayla — Outbound Appointment Reminder Voice Agent

A voice agent that calls patients ahead of their appointment, confirms whether
they can attend, handles reschedules and cancellations, answers clinic
questions, and hands a structured outcome to the back office.

Built for **Community Clinic of Maui** as a demo.

**Stack:** Vapi (voice) · n8n (orchestration) · Google Sheets + Gmail (back office)

---

## Deploy to GitHub Pages

1. Push `index.html` and `README.md` to the repo root.
2. **Settings → Pages → Source:** `Deploy from a branch`
3. **Branch:** `main`, folder `/ (root)` → Save
4. Wait ~60 seconds. Your demo is live at
   `https://<username>.github.io/<repo>/`

Pages serves over HTTPS, which is required — browsers block microphone access
on insecure origins. Opening `index.html` directly from disk will not work.

Then open the page, expand **Vapi credentials**, and paste your **public key**
and **assistant ID**. They save to browser storage and persist across reloads,
so it's a one-time step per machine.

---

## Prefilling credentials (optional)

To skip the paste step on your own machine, add a gitignored config file:

**`config.local.js`**
```javascript
window.CCM_CONFIG = {
  assistantId: "your-assistant-id",
  publicKey:   "your-public-key"
};
```

**`.gitignore`**
```
config.local.js
```

The page loads this file if present and ignores it silently if not — so the
repo stays clean and still works for anyone who clones it.

> Only ever use the **public** key here. The private key is for server-side
> outbound calling; in a public repo it would let anyone place calls on your
> account.

---

## Demo build — read this first

This repo ships the **conversation layer only**. Kayla speaks as though she has
a live patient record open — "let me pull that up", "that's saved" — but no
backend is connected. The appointment slots she offers are fixed in the prompt,
and nothing is written anywhere.

If you also wire up outbound phone calling: **only dial numbers belonging to
people who know this is a demo.** The agent tells real people on a real line
that their appointment has moved and a confirmation email is coming. Fine among
colleagues, not fine otherwise.

---

## Repo contents

```
index.html          Browser demo — Vapi Web SDK, transcript, persona controls
README.md           This file
config.local.js     Optional, gitignored — prefills credentials locally
```

The system prompt lives in the Vapi dashboard; the workflow definitions live in
n8n. This repo is the demo surface.

---

## Architecture

```
GOOGLE SHEET — appointments, one row per patient
     │
     │  WF-1 · DIALER   schedule trigger, hourly
     │  finds rows ~24h out, not yet called
     ▼
POST api.vapi.ai/call   name + time injected per call
     │
     ▼
KAYLA — the conversation
     │
     ├──▶ WF-2 · TOOL          mid-call, only if she needs the calendar
     │                         latency-critical: the patient is waiting
     │
     └──▶ WF-3 · POST-CALL     once, after the call ends
              ├─ update the appointment row
              ├─ append to the call log
              ├─ email the patient
              ├─ email the clinic admin   (cancels + escalations)
              └─ text the new time        (reschedules only)
```

### Why three workflows, not one

Each is triggered independently, by Vapi, at a moment n8n cannot predict.

| | Trigger | Runs | Latency |
|---|---|---|---|
| **WF-1** Dialer | Schedule (cron) | Hourly | Irrelevant |
| **WF-2** Tool | Webhook (sync) | 0–3× per call | Critical — patient is listening to silence |
| **WF-3** Post-call | Webhook (async) | Once per call | Irrelevant |

WF-1 does not call WF-2. It hands Vapi a phone number and exits in about two
seconds. Vapi then runs the call, and reaches back into n8n only if Kayla needs
the calendar.

Chaining them breaks three ways:

- **WF-2 may never run.** On a call where the patient just says yes, Kayla never
  needs the calendar. Chained, those calls would get no email and no sheet
  update — and they are most of your calls.
- **WF-2 may run three times.** Check slots, then reschedule. Chained, that is
  three post-call emails for one conversation.
- **The call ending is not observable from n8n.** WF-3's trigger is Vapi saying
  "this call is over, here is the summary." WF-2 finished forty-five seconds
  earlier.

The one merge that *is* valid: WF-2 and WF-3 both receive Vapi webhooks and
could share a URL with a Switch on `message.type`. Kept separate here because
one is latency-critical and one is not.

---

## Conversation design

### Outcomes

Every call resolves to exactly one, extracted by Vapi's structured data plan.

| Outcome | On the call | Follow-up |
|---|---|---|
| `confirmed` | Reads the appointment back, covers arrival time and what to bring | Patient email |
| `rescheduled` | Offers open slots one at a time, reads the new time back | Email + SMS |
| `cancelled` | Confirms once, offers to rebook, takes a reason gently | Patient + admin email |
| `callback` | Takes a preferred window and notes it | Front desk list |
| `voicemail` | Leaves one message with the callback number | Retry queue |
| `opted_out` | Acknowledges and removes from reminders | Sheet flag |

### What makes it sound human

- **Narrated pauses.** "One second while I update that." A coordinator at a desk
  does this; most voice agents skip it and read like a script.
- **Read-back.** Any new time, reason, or callback window is repeated before
  moving on. This is the moment an audience hears the agent holding state, and
  what makes a call feel resolved rather than trailing off.
- **Natural dates.** "Tuesday, March fourth at two fifteen in the afternoon" —
  never an ISO timestamp. In production this means formatting dates *before*
  they reach the prompt; skipping it is the most common reason these agents
  sound robotic.
- **Capped slots.** Three openings, offered one at a time. Hand the model ten
  and it will recite all ten.

### Guardrails

No diagnosis, dosage, or symptom advice — anything clinical returns to the
clinic. Medical emergencies are redirected to 911 immediately. Appointment
details are never disclosed to anyone other than the patient. No SSN, full date
of birth, or card numbers. No inventing hours, pricing, coverage, provider
names, or openings. Answers honestly when asked whether she is an AI. Stops and
offers a human when someone is upset or asks for one.

---

## Running a session

1. **Enter credentials** — once; they persist.
2. **Set the persona** — vary the name and time between runs.
3. **Confirm path** — say yes, ask nothing. Forty seconds. Shows the clean case.
4. **Reschedule path** — decline, take one of her openings, then ask
   *"do you take QUEST?"* at the end. The strongest call: she holds the new time,
   reads it back, then handles an off-script question.
5. **Cancel path** — cancel with a vague reason; let her offer the rebook.
6. **Hand over the mic.** Unscripted is where it sells.

Worth saying out loud when she promises the email: *"in production that fires
the workflow — sheet update, patient email, admin notification. Today this is
the conversation layer."* Four seconds, and it pre-empts the obvious question.

---

## Going to production

What this build leaves out:

- **`manageAppointment` tool** — one function with an `action` enum
  (`check_availability` / `confirm` / `reschedule` / `cancel`) behind a single
  n8n webhook and a Switch. One tool, not four.
- **WF-1 and WF-3** — the dialer and the post-call agent.
- **Real availability** — WF-2 against Google Calendar, capped at three slots.
- **Retry logic** — two attempts, four hours apart, then to the front desk list.

### Compliance

A production deployment needs a **BAA with Vapi and with the telephony
provider**. Keep PHI to the minimum necessary — first name and appointment time,
never diagnosis or treatment. Recordings belong in BAA-covered storage. Every
call needs a working opt-out path.

### Rough numbers

- Turnaround: ~800ms–1.1s per turn with the documented config
- Cost: roughly $0.09–0.13/min all-in (voice, TTS, STT, model, telephony)

---

## Troubleshooting

**No microphone prompt / "not allowed"** — the page must be served over HTTPS or
from `localhost`. GitHub Pages handles this; opening the file from disk does not.

**"Call failed" immediately** — wrong key type. The Web SDK needs the public key,
not the private one.

**Kayla goes silent mid-call** — a tool is attached with a dead or missing server
URL. For this demo build, detach `manageAppointment` entirely; the fixed slots
in the prompt cover it.

**Variables render literally** (`{{patient_name}}` spoken aloud) — the dashboard
"Talk to Assistant" tester passes no variables. Expected there; use this page
instead.

**She invents appointment slots** — drop `temperature` to around 0.4.

**Page loads but the button does nothing** — the Vapi SDK failed to load from
the CDN. Check the browser console and your network.
