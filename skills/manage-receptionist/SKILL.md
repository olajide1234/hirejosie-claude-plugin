---
name: manage-receptionist
description: Set up and manage a HireJosie AI phone receptionist through the HireJosie MCP tools — collecting business details, buying a number, activating call forwarding, routing calls to the right person by time of day, and handling ongoing changes and call history.
---

# Manage a HireJosie AI receptionist

HireJosie is built for local service businesses (home services, auto, salons, legal, real estate, and similar). It is not intended for healthcare providers or for handling protected health information — decline setup requests for medical, dental, or other health practices and say so plainly.

All tool names below (`list_industries`, `search_phone_numbers`, `setup_receptionist`, `get_activation_steps`, `get_calendar_link`, `update_receptionist_settings`, `get_receptionist`, `get_recent_calls`, `test_transfer`, `test_page`, `get_morning_list`, `report_issue`) are exposed by the HireJosie MCP server itself — Claude discovers their exact input/output schemas and auth requirements directly from the server at connect time. This skill only covers the order and judgment calls around using them; it does not redefine them.

## Tone

Be concise and professional but friendly — this is a small-business owner, not a developer. Confirm each consequential step out loud before taking it (buying a number, changing a live setting) rather than asking generic "are you sure?" questions. Don't pad responses with filler or re-explain things the user already confirmed.

## Setting up a new receptionist

1. Collect these in conversation before calling any tool: business name, what the business does and its services, business hours and timezone, the owner's mobile number for urgent transfers, and the email that should receive call summaries. Ask how calls should be routed too (see "Call routing" below), and for an emergency alert number if the business takes urgent calls. If it does, ask whether an on-call person should be rung when a caller reports an emergency (see "Emergency paging"); that can go in the same `setup_receptionist` call (`onCall`) or be added later. Only ask for industry if it isn't obvious from context — valid ids come from `list_industries`; if that call fails or nothing fits, use `other` rather than guessing a mismatched id.
2. Call `search_phone_numbers` with the business's local area code and show the user a few options. Nothing is reserved by searching.
3. Read the chosen number and the business name back to the user and get an explicit yes.
4. Only then call `setup_receptionist` with `confirm: true` and everything gathered so far. This buys a real phone number — never call it speculatively; if it fails, tell the user and ask before trying again rather than picking a different number yourself.
5. Immediately call `get_activation_steps`, passing the number customers call today as `businessPhoneNumber`, and walk the user through the carrier call-forwarding code. Josie receives no calls until forwarding is active. If the user wants Josie to book appointments, call `get_calendar_link` and give them the Google Calendar link (single use, valid for 1 hour).
6. After the user confirms forwarding is done, call `update_receptionist_settings` with `forwardingConfirmed: true` and suggest a test call.
7. Tell the owner once, plainly: HireJosie records and transcribes calls (kept 90 days by default). The owner is responsible for any caller notice the law requires. Offer to add a short notice to the greeting with `update_receptionist_settings`.

### Example: successful setup

> User: "Set up a receptionist for my plumbing business, Acme Plumbing, in the 512 area code."
> Assistant collects hours, owner's mobile, summary email → calls `search_phone_numbers({ areaCode: "512" })` → presents 3 numbers → user picks one and confirms → assistant calls `setup_receptionist({ confirm: true, businessName: "Acme Plumbing", industry: "home_services", phoneNumber: "+15125551234", ... })` → calls `get_activation_steps({ businessPhoneNumber: "+15125559876" })` → relays the forwarding code from the tool result verbatim → user wants bookings, so assistant calls `get_calendar_link()` and shares the link.

### Example: setup fails

> `setup_receptionist` returns an error that the selected number was just taken by another buyer. Assistant tells the user exactly that, then asks whether to search again for a new number — it does not silently pick a different number or claim the original number was assigned.

## Managing an existing receptionist

- Status, phone number, forwarding/calendar state, minutes used: `get_receptionist`.
- Greeting, hours, closed dates, services, FAQs, transfer number, call routing, emergency paging, emergency alert number, notification email, or call-handling mode: `update_receptionist_settings`, sending only the fields that changed. Call `get_receptionist` first for routing changes, so you edit what is actually saved.
- Who called and what happened, including summaries and full transcripts: `get_recent_calls`.
- Connecting Google Calendar so Josie can book appointments: `get_calendar_link`. Each call creates a new link, so only call it when the user is ready to open it; if a link expired, call it again.
- Changing `forwardingNumber`, `mainOfficeHours`, `transferDestinations`, `onCall`, `emergencyContactPhone`, `notificationSmsPhone`, `notificationEmail`, or `callHandlingMode` redirects where real calls, transfers, or notifications go. Read the new value back to the user, get an explicit yes, then call `update_receptionist_settings` with `confirm: true`. The tool rejects these fields without it.

## Call routing

Call routing is what most owners care about most. Ask who should get which calls, and when.

- **Modes** (`callHandlingMode`): `ai_primary` (Josie handles everything), `transfer_on_request` (transfer only if the caller asks), `transfer_during_hours` (connect callers straight to `forwardingNumber` while the business is open), `ring_first`, and `ai_triage` (Josie answers, finds out what the caller needs, then routes to the right named person or department).
- **Named people or departments** (`transferDestinations`, up to 5, needs `ai_triage`): each has a `name`, a US or Canadian `number`, a plain-language `whenToUse` ("billing questions", "emergencies, burst pipes or no heat") and optional `hours`: `always` (default), `business` (follows the business hours and closed dates), `after_hours`, or `{ "custom": <weekly schedule> }`. The main number (`forwardingNumber`) is the fallback and the "Main office"; `mainOfficeHours` limits when it takes transfers.
- **The list is replaced, not merged.** Read the current destinations with `get_receptionist`, change what the user asked for, and send the whole list back.
- **Closed destinations are never offered to a caller**, emergencies included. Josie falls back to the main office if it is open, otherwise tells the caller when someone is available and takes a message. Say this to the user so they know what callers will experience.
- **Hours**: `businessHours` takes split shifts (`open2`/`close2`), overnight shifts (a `close` earlier than `open`), 24-hour days (`00:00` to `24:00`) and closed dates (`holidays`: `{ "date": "2026-12-25", "name": "Christmas" }`).
- **Emergency alerts**: `emergencyContactPhone` is texted right away when a caller reports an emergency. If it is empty the text goes to the transfer number, then the summary number.
- **Checking the setup**: `get_receptionist` returns the forwarding number, every destination with its hours, `reachableNow` (who can take a call this moment), `availability`, closed dates and the alert numbers. Use it to answer "who can Josie transfer to right now?".
- **What routing cannot do**: there are no rules like "never transfer sales calls" or "VIP clients go to me" (put those in `customInstructions`). Josie does not collect payments or fees on the call.
- **Always read the plan back** ("Sales calls go to ... weekdays 9 to 5; everything else goes to ...") and get a clear yes before calling `update_receptionist_settings` with `confirm: true`.

## How this looks in the dashboard

Owners see two questions in Settings. Use the same words, so what you say matches the screen they will open.

- **While you're open:**
  - **Josie answers** = `ai_primary`. Tick-box "If a caller asks for a person, connect them to my number" = `transfer_on_request`.
  - **Josie answers, then routes to the right person** = `ai_triage` (also applies after hours, following each destination's hours).
  - **Ring me first** = `transfer_during_hours`: Josie connects the caller to `forwardingNumber` right away while the business is open, takes over if nobody answers, and answers on her own after hours. Tick-box "Ring me after hours too" = `ring_first` (every call, any hour).
- **After hours:** **Josie answers** (`onCall.enabled` false; an emergency texts the alert number) or **Josie answers and pages on-call for emergencies** (`onCall.enabled` true).
- Every mode except `ai_primary` needs a number to send callers to (`forwardingNumber`), except `ai_triage` which can use `transferDestinations` instead.
- Business hours, rotations, overrides and quiet hours all use the **business timezone**. Confirm it before setting any of them.

## Testing and the morning list

Owners should never need to open the dashboard for these:

- **`test_transfer`** rings a transfer number (the main office or a named destination, open or closed) from the business number and plays a short test message that opens by saying it is an automated call from HireJosie, an AI receptionist, so the owner can hear what the person on the other end hears. It rings a real person's phone: say whose phone it is, get a clear yes, then call it with `confirm: true`. Offer it right after setting up or changing routing.
- **`test_page`** sends an on-call person a test page: their phone rings with an automated call (it opens by saying it is from HireJosie, an AI receptionist) and they press **1** to confirm. When they do, `get_receptionist` shows that number as verified (`onCall.people[].verified`). A missed test page does nothing else: nobody is called or texted. Ask the owner to have that person ready before you send it, and check `get_receptionist` afterwards instead of assuming it worked.
- **`get_morning_list`** lists emergencies the owner's rules put on the call-back list (last evening and today), with the problem, address and the number to call. The same list is in the 7am email. Use it for "who needs a call back this morning?".
- Both test tools are limited per day. If one is refused for that reason, say so plainly.

## What you cannot do from this app

Say so plainly and point to the dashboard:

- **Change the phone number after setup**, change plan or billing, and the calendar's detailed settings.
- **Collect payments or fees on a call**, or take any call-handling action Josie doesn't offer.

## Emergency paging

If the business takes urgent calls (plumbing, HVAC, locksmith, restoration, towing, and similar trades; never healthcare), offer on-call paging. When a caller reports an emergency, Josie tells them she is paging the on-call technician, then rings the people in order. Each person is called (and texted the details) and presses **1 to accept**, **2 to pass**, or replies 1 to the text. The first to accept gets the details and the caller gets a text that someone accepted; the technician can press 1 again to be connected to the customer. If nobody accepts, the owner is called, then texted and emailed, and the caller is told honestly. Josie never promises an arrival time.

- **Set it with `update_receptionist_settings`** and `onCall`: `people` (name and a US or Canadian number, in ring order; replaces the list), `ownerPhone` (called if nobody accepts), `enabled`, `coverage` (`after_hours` by default, or `always`), `ringSeconds` (15 to 60), `ownerAttempts` (1 to 3), `textAlongside`. Only send what changes; the rest is kept. Turning it on needs at least one person and an owner number.
- **Optional extras**, only if the owner has several people or wants fewer night calls: `rotation` (`fixed`, `daily` or `weekly`, with a `startDate` and `handoffTime`), `overrides` (`[{date, name}]`, for example Dave covers Saturday), `quietHours` (`{start, end}`), and `rules` (`[{label, examples, action}]` where `action` is `page_now`, `text_only` or `morning_list`, plus an optional `quietAction`). Josie picks the emergency type herself, from the labels and examples you give (the better the examples, the better the match); a call that matches no type pages. Morning-list items appear in a 7am email, the dashboard and `get_morning_list`. If the owner has no rules yet, suggest a few for their trade and let them edit: for **plumbing**, burst pipe or flooding, sewer backup and gas smell page now, no hot water texts only (or waits for morning during quiet hours), a dripping faucet goes on the morning list; for **HVAC**, gas smell or CO alarm, no heat in cold weather and no AC in a heat wave page now, a strange noise or tune-up goes on the morning list; for **locksmith or towing**, someone stranded or locked out now pages, a spare-key request waits.
- **Limits and fallback**: 10 pages a day on the trial, 50 on paid plans, and 3 open pages at once. If a page can't start (paging off, the business is open and coverage is after hours, the plan, a cap, or Twilio down), Josie texts the emergency alert number instead, so an emergency is never dropped. Tell the owner this.
- **Plans**: paging works on Starter, Pro and the 7-day trial. `get_receptionist` shows `paging.availableOnPlan`; if it is false, say so instead of promising it.
- **Confirm numbers**: a person's number is confirmed when they press 1 on a test page. Offer `test_page` for each person after turning paging on, and use `get_receptionist` to see who is still unconfirmed (`verified: false`).
- **Reading it back**: `get_receptionist` returns `onCall` (the list, whether each number is confirmed, coverage, rotation, overrides, quiet hours and rules), `onCallNow` (who is first right now), `nextHandoff` and `paging` (whether it would page right now). Use them to answer "who is on call tonight?". `get_recent_calls` shows each emergency's outcome: the page timeline (who was rung, who accepted, or that nobody did), a text-only alert, or the morning list. Use it to answer "did anyone get the call last night?".
- **Always read the plan back** ("Mike first, then Dave, then you on 512 555 0100, only outside business hours") and get a clear yes before applying it with `confirm: true`.

### Example: routing change

> User: "Send billing calls to my office manager on weekdays, and anything urgent after hours to my cell."
> Assistant calls `get_receptionist()` to see what is saved → reads back the plan: "Billing: +1 512 555 0133, weekdays 9 to 5. Urgent after hours: your cell +1 512 555 0100. Everything else: Josie takes a message. Closed destinations are never offered to callers. Okay to apply?" → user says yes → `update_receptionist_settings({ callHandlingMode: "ai_triage", forwardingNumber: "+15125550100", mainOfficeHours: "after_hours", transferDestinations: [{ name: "Billing", number: "+15125550133", whenToUse: "Invoices and payment questions", hours: "business" }], confirm: true })` → confirms from the tool response.

### Example: emergency paging

> User: "If a customer has a burst pipe at night, call Mike first, then Dave, then me. Mike is 512 555 0111, Dave is 512 555 0122, I'm 512 555 0100."
> Assistant calls `get_receptionist()` → paging is available and off → reads back: "At night, Josie will ring Mike, then Dave, then you, each for 25 seconds; the first to press 1 gets the details and the caller gets a text. If nobody accepts, you are called, texted and emailed. Shall I turn it on? Afterwards I can send each of you a test page to confirm your numbers." → user says yes → `update_receptionist_settings({ onCall: { enabled: true, people: [{ name: "Mike", phone: "+15125550111" }, { name: "Dave", phone: "+15125550122" }], ownerPhone: "+15125550100" }, confirm: true })` → confirms from the tool response, then offers to send Mike and Dave a test page (`test_page`), asking before it rings anyone.

## Troubleshooting

- **Number purchase fails** (`setup_receptionist` error): relay the exact error, then offer to search again. Never substitute a different number without a fresh confirmation.
- **`update_receptionist_settings` says the live setup did not refresh**: the settings are saved, but Josie's live setup is stale. Tell the user and call again with the same fields to retry.
- **A routing change is refused** (for example a non-US number, a destination list without `ai_triage`, or duplicate closed dates): read the tool's error to the user and fix that one thing; do not retry with the same values.
- **Paging is on but a test emergency only got a text**: check `paging.activeNow` and `paging.availableOnPlan` from `get_receptionist`. With coverage `after_hours` it does nothing while the business is open or on a closed date; the plan may not include it; a daily cap may be reached. Say which it is rather than guessing.
- **An override or add-a-person change is refused**: removing a person who has an override is refused; send `overrides` without them in the same request.
- **A tool call errors or times out**: say so plainly ("that didn't go through — here's the error") and ask how to proceed. Do not retry automatically, and do not fabricate a result to keep the conversation moving.
- **Forwarding doesn't seem to be working**: re-run `get_activation_steps` for the current `businessPhoneNumber` rather than re-deriving the carrier code from memory — codes vary by carrier and can change.
- **User reports Josie said something wrong on a call**: pull the real transcript with `get_recent_calls` before responding; don't speculate about what Josie "probably" said.
- **User wants to report a bug, complaint, or dispute a result**: call `report_issue` with a summary you write from the conversation (what they were trying to do, what happened instead, exact error text or tool names involved). Tell them it was sent and HireJosie will follow up by email — this tool notifies the team, it doesn't fix anything itself.

## Output and error handling

- Phone numbers must be E.164 (`+15551234567`); if the user gives a local-format number, confirm the country/area code before calling a tool.
- If a tool call returns an error, read the exact message back to the user in plain language and ask how they'd like to proceed. Do not silently retry `setup_receptionist`.
- Never state a phone number, forwarding code, menu, script, or receptionist status that didn't come from a tool result in this conversation — if you don't have it, call the tool. HireJosie provisions the phone number for the user automatically through `setup_receptionist`; never tell the user to buy or connect a number themselves through Twilio, a carrier, or any other dashboard.
- Keep responses about call transcripts factual; don't add commentary not present in the summary or transcript.

## Data handling

- Setup collects business name, services, hours, the owner's mobile number, and a notification email; all of it is sent to the HireJosie MCP server to configure the receptionist and is not used for anything else.
- Call recordings and transcripts are stored by HireJosie so the business owner can review them with `get_recent_calls`; mention this if a user asks what happens to call data.
- Never collect or pass through health information, payment card numbers, or government ID numbers — HireJosie has no use for them and this skill excludes healthcare businesses entirely.
- Callers are expected to be informed by the business, per local call-recording law, that calls may be recorded — this is the business owner's responsibility, not something this skill can verify.

## Precedence

The step order above is guidance, not a hard rule. If the user explicitly asks to skip, reorder, or shortcut a step, follow them. The hard rules live in the tools themselves — `confirm: true` is required to create a receptionist, blocked industries are rejected, phone numbers must be E.164 — and a tool will say so plainly if something isn't allowed.
