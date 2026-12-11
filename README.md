# Dial & Done

**Dial & Done** provides a carrier phone line across **24+ languages** to navigate automated IVR menus, wait on hold, negotiate within pre-approved bounds, escalate unexpected mid-call questions in real time, and return verified outcomes backed by verbatim transcript quotes.

- [Dial & Done Website](https://dialanddone.com)
- [Documentation](https://dialanddone.com/en/developers)
- [Privacy Policy](https://dialanddone.com/legal/privacy)
- [Terms of Service](https://dialanddone.com/legal/terms)

## Overview

- **Bounded Authority Envelope:** Pre-authorize acceptable alternative time slots and strict financial limits (`$0` default) before dialing so unauthorized terms are never committed.
- **24+ Native Languages (Stock Neural TTS Only — No Voice Cloning):** Greets and speaks in the interlocutor's language (English, German, French, Spanish, Italian, Dutch, Portuguese, Polish, Czech, Swedish, Norwegian, Danish, Finnish, Greek, Turkish, Hebrew, Ukrainian, Russian, Arabic, and more) using standard pre-built neural TTS voices with upfront AI disclosure. Dial & Done never clones a real person's voice.
- **Live Mid-Call Escalations & Whispers:** When an interlocutor asks an out-of-policy question (such as an unexpected deposit or alternate date), Dial & Done pauses briefly and surfaces the question for immediate confirmation.
- **Background & Scheduled Errands:** Schedule calls for target local business hours, wait through long hold queues automatically, and review verified outcomes with verbatim quotes in daily briefings.
- **Verified Personal Caller ID & Dedicated Numbers:** Verify an existing mobile number via a 30-second keypad call so recipients recognize the caller number, or provision a dedicated phone number with inbound callback routing.

## Tools

| Tool | Mode | Purpose |
|---|---|---|
| `get_phone_identity` | Read-only | Inspect active outbound Caller ID, dedicated numbers, assistant display name, and call credit balance. |
| `execute_phone_task` | Write | Place or schedule a bounded outbound phone call and wait for completion or mid-call confirmation. |
| `get_phone_task` | Read-only | Check live call progress, pending confirmation questions, verified outcome, and verbatim quotes. |
| `respond_to_escalation` | Write | Answer a mid-call confirmation question or send a live mid-call note. |
| `cancel_phone_task` | Write | End an active call or cancel a scheduled call immediately. |
| `get_phone_task_transcript` | Read-only | Read the full diarized conversation transcript between the line and the interlocutor. |
| `manage_phone_identity` | Write | Verify personal Caller ID, provision or release dedicated numbers, or update assistant display name. |

## Getting Started

Install **Dial & Done** from the Claude Directory and complete the OAuth 2.1 sign-in prompt when connecting the phone line. New accounts automatically receive **$2.00 in starter call credit**.

## Safety & Compliance

Dial & Done enforces upfront AI disclosure on every call, speaks exclusively in standard pre-built stock neural TTS voices (**no voice cloning**), enforces region-aware recording consent, blocks emergency service numbers, prohibits impersonation, and applies per-number anti-harassment limits.

## Support

For help or questions, visit [Dial & Done Documentation](https://dialanddone.com/en/developers).
