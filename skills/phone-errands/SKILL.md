---
name: phone-errands
description: >-
  Use this skill whenever the user wants to make, schedule, monitor, or follow
  up on a real-world phone call (booking restaurants, clinics, hotels, or
  services; checking availability, hours, order status, or invoice status;
  waiting on hold; navigating automated IVR keypad menus), or when running
  proactively in Claude Duet and a calendar conflict, travel change, missed
  appointment confirmation, or operational task requires calling a phone number.
---

# Dial & Done — Phone Errands for Claude & Claude Duet

Dial & Done gives the model a real carrier phone line across 24+ languages with strict authority boundaries, live mid-call escalations, and anti-hallucination transcript verification.

## 1. Safety & Human-in-the-Loop Rules

- **Never fabricate authorization:** Include only facts, time windows, personal details, and budget limits that the user explicitly authorized (or that come from user-approved connected context such as Calendar or Email).
- **Upfront AI disclosure & stock neural voices only (no voice cloning):** Dial & Done always speaks in its own standard pre-built neural TTS voice with upfront AI disclosure; it never clones or models a real person's voice and never impersonates individuals, banks, or government agencies.
- **Confirm before placing a real PSTN call or committing money:**
  - When operating proactively (for example, inside Claude Duet background workflows), draft the call plan first — destination organization, phone number in `+E.164` format, objective, acceptable alternatives, and financial limit (`allow_financial_commitment`, `max_financial_amount_minor`) — and get explicit user approval before invoking `execute_phone_task`.
  - Never dial emergency services (`911`, `112`, `999`), never impersonate banks, government agencies, or real individuals without AI disclosure, and never request OTP codes, passwords, or payment card numbers from callees.

## 2. Standard Execution Workflow

1. **Check line & Caller ID (read-only, zero side effects):**
   - Call `get_phone_identity` when you need to inspect the active outbound phone number, verified personal Caller ID, assistant display name, or call credit balance.
   - If the user wants recipients to see their own mobile number on Caller ID, offer 30-second keypad verification via `manage_phone_identity(action="verify_caller_id_start", phone_number="+...")` followed by `action="verify_caller_id_check"`.

2. **Prepare the bounded Authority Envelope:**
   - Normalize `destination_phone` to `+E.164` (e.g., `+14155550199`, `+49301234567`).
   - Populate `organization_name` and a crisp, actionable `objective`.
   - Put pre-approved fallback slots or options into `acceptable_alternatives` (for example, `["19:30", "20:00"]`) so the voice agent can negotiate on the spot without putting the callee on hold.
   - Put facts the agent may share upfront into `disclosable_facts` (e.g., `client_name`, `guests_count`, booking reference) and facts that should only be shared if asked into `gated_facts` (e.g., callback phone or email).
   - Keep `voice_engine="auto"` unless the user explicitly asks for a specific voice engine: `auto` automatically speaks the callee's language across 24+ languages at the standard rate.
   - If the business is currently closed in its local timezone, pass `scheduled_at` (RFC 3339 timestamp during business hours) instead of dialing a closed office.

3. **Monitor the live call loop until terminal or escalation:**
   - `execute_phone_task` long-polls up to `wait_up_to_seconds` (default `90`) and returns immediately as soon as the call finishes OR hits a mid-call question (`status="requires_user_confirmation"`).
   - **Critical rule:** If `execute_phone_task` or `get_phone_task` returns `status="in_progress"`, the phone call is still live (waiting on hold or speaking). Keep calling `get_phone_task(task_id=..., wait_up_to_seconds=45)` until `status` becomes `"requires_user_confirmation"`, `"completed"`, `"failed"`, or `"cancelled"`.

4. **Handle mid-call escalations & live whispers:**
   - When `status == "requires_user_confirmation"`, present `pending_escalation.question` and `pending_escalation.options` clearly to the user right away.
   - Once the user answers, pass their choice back immediately via `respond_to_escalation(task_id=..., decision_id=..., option_id=..., text=...)`.
   - To inject an instruction while a call is active without waiting for an escalation, call `respond_to_escalation(task_id=..., decision_id="whisper", text="...")`.
   - If the user asks to hang up, call `cancel_phone_task(task_id=...)` immediately (`<200ms` SIP BYE).

5. **Report verified outcomes (especially for Claude Duet Morning Briefs):**
   - Always base your summary on `outcome` and `verification.evidence` (verbatim quotes from the interlocutor).
   - Clearly distinguish between **verified confirmed outcomes** (`verification.readback_confirmed == true` with quotes), **voicemail / no-answer**, and **unconfirmed details**.
   - Offer `get_phone_task_transcript(task_id=...)` whenever the user wants the full turn-by-turn stereo transcript.
