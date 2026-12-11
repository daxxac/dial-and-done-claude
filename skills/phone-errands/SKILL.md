---
name: phone-errands
description: >-
  Use this skill whenever the user wants to make, schedule, monitor, or follow
  up on a real-world phone call (booking restaurants, clinics, hotels, or
  services; checking availability, hours, order status, or invoice status;
  waiting on hold; navigating automated IVR keypad menus), or when a calendar
  conflict, travel change, missed appointment confirmation, or operational task
  requires calling a phone number.
---

# Dial & Done — Phone Errands

Dial & Done provides a carrier phone line across 24+ languages with strict authority boundaries, live mid-call escalations, and anti-hallucination transcript verification.

## 1. Safety & Approval Rules

- **Never fabricate authorization:** Include only facts, time windows, personal details, and budget limits that the user explicitly authorized.
- **Upfront AI disclosure & stock neural voices only (no voice cloning):** Dial & Done always speaks in its own standard pre-built neural TTS voice with upfront AI disclosure; it never clones or models a real person's voice and never impersonates individuals, banks, or government agencies.
- **Confirm before placing a real PSTN call or committing money:**
  - Draft the call plan first — destination organization, phone number in E.164 format, objective, acceptable alternatives, and financial limit (`allow_financial_commitment`, `max_financial_amount_minor`) — and confirm with the user before invoking `execute_phone_task`.
  - Never dial emergency numbers (`911`, `112`, `999`), never impersonate organizations or individuals, and never ask callees for verification codes or payment card details.

## 2. Execution Workflow

1. **Check line & Caller ID (read-only):**
   - Call `get_phone_identity` to inspect the active outbound phone number, verified personal Caller ID, assistant display name, or call credit balance.
   - If the user wants recipients to see their own mobile number on Caller ID, offer 30-second keypad verification via `manage_phone_identity` with `verify_caller_id_start` followed by `verify_caller_id_check`.

2. **Prepare the bounded Authority Envelope:**
   - Format `destination_phone` in E.164 (for example, `+14155550199`).
   - Provide `organization_name` and a clear, concise `objective`.
   - Put pre-approved fallback slots into `acceptable_alternatives` (for example, `["19:30", "20:00"]`) so Dial & Done can confirm an alternative slot without putting the interlocutor on hold.
   - Put facts approved for upfront sharing into `disclosable_facts` (such as `client_name`, `guests_count`, or booking reference) and facts to share only if asked into `gated_facts`.
   - Keep `voice_engine` set to `"auto"` unless requested otherwise so calls speak the interlocutor's language automatically.
   - If the destination business is closed in its local timezone, supply `scheduled_at` (RFC 3339 timestamp during business hours).

3. **Monitor the live call loop until terminal or escalation:**
   - `execute_phone_task` waits up to `wait_up_to_seconds` (default `90`) and returns immediately when the call completes or reaches a mid-call question (`requires_user_confirmation`).
   - While `status` is `"in_progress"`, the phone call is still active: keep calling `get_phone_task` with `wait_up_to_seconds` set to `45` until `status` becomes `"requires_user_confirmation"`, `"completed"`, `"failed"`, or `"cancelled"`.

4. **Handle mid-call confirmations & notes:**
   - When `status` is `"requires_user_confirmation"`, present `pending_escalation.question` and `pending_escalation.options` to the user right away.
   - Once the user chooses, pass their answer via `respond_to_escalation`.
   - To send a mid-call note while a call is active, call `respond_to_escalation` with `decision_id` set to `"whisper"`.
   - If the user asks to hang up, call `cancel_phone_task` immediately.

5. **Report verified outcomes:**
   - Base the summary on `outcome` and `verification.evidence` (verbatim quotes from the interlocutor).
   - Distinguish clearly between verified confirmed outcomes (`readback_confirmed` true with quotes), voicemail or no-answer results, and unconfirmed details.
   - Use `get_phone_task_transcript` whenever the user wants the full turn-by-turn conversation transcript.
