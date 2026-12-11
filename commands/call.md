---
description: Delegate a bounded real-world phone call via Dial & Done
argument-hint: "[phone-or-business] [objective]"
---

# Place a Dial & Done Phone Call

Prepare and execute a bounded outbound phone errand using the `dial-and-done` tools:

1. Identify the target business or contact, phone number in E.164 format, objective, acceptable alternatives, and budget limit from the user's request.
2. If the phone number or a key detail (such as desired date, time, or party size) is missing, ask a concise clarifying question before dialing.
3. Confirm the call brief (destination number, organization, objective, acceptable alternatives, and financial limit — defaulting to `$0` unless explicitly approved) with the user.
4. Run `execute_phone_task`, continue polling `get_phone_task` while `status` is `"in_progress"`, relay any `requires_user_confirmation` question immediately, and summarize the verified outcome with verbatim interlocutor quotes when finished.
