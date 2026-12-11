---
description: Inspect active Dial & Done phone line, Caller ID, language routing, and credit balance
---

# Dial & Done Phone Line Status

Call the read-only `get_phone_identity` tool and present a concise summary of:

1. **Active Outbound Caller ID & Mode** (Verified Personal Caller ID, Dedicated DID with CNAM, or shared carrier line) and inbound callback number.
2. **Assistant Display Name & Speech Engine** (standard pre-built multilingual neural TTS voice selection and configured display name — no voice cloning is used).
3. **Call Credit Balance & Plan**.
4. Next options: verifying the user's mobile number as Caller ID via a 30-second keypad call, provisioning a dedicated number, or placing a call.
