---
description: Delegate a bounded real-world phone call via Dial & Done
argument-hint: <phone-or-business> <objective>
---

# Place a Dial & Done Phone Call

Help the user prepare and execute a bounded outbound phone errand using the `dial-and-done` MCP tools:

1. Parse the target business/person, phone number (`+E.164`), objective, and any acceptable alternatives or budget constraints from `$ARGUMENTS` and conversation context.
2. If the phone number or a critical parameter (such as desired date/time or party size) is missing, ask a concise clarifying question before dialing.
3. Confirm the exact call brief (destination number, organization, objective, acceptable alternatives, and financial authority limit — defaulting to `$0` / no financial commitment unless explicitly approved) if not already confirmed by the user.
4. Execute `execute_phone_task`, stay in the `get_phone_task(wait_up_to_seconds=45)` polling loop while `status == "in_progress"`, relay any `requires_user_confirmation` escalation immediately, and summarize the verified outcome with verbatim callee quotes when complete.
