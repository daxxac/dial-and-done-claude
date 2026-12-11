# Dial & Done for Claude & Claude Duet

**Dial & Done** gives Claude, **Claude Duet**, and Claude Code a real-world carrier phone line across **24+ languages** — built to navigate automated IVR menus, wait on hold, negotiate within pre-authorized bounds, escalate unexpected mid-call questions live, and return verified outcomes backed by verbatim transcript quotes.

- **Website:** [https://dialanddone.com](https://dialanddone.com)
- **Developer & MCP Docs:** [https://dialanddone.com/en/developers](https://dialanddone.com/en/developers)
- **Remote MCP Endpoint (Streamable HTTP + OAuth 2.1 PKCE):** `https://dialanddone.com/v1/mcp`
- **Privacy Policy:** [https://dialanddone.com/legal/privacy](https://dialanddone.com/legal/privacy)
- **Terms of Service:** [https://dialanddone.com/legal/terms](https://dialanddone.com/legal/terms)

---

## Key Capabilities

- **Bounded Authority Envelope:** Pre-authorize acceptable alternative times and strict financial limits (`$0` default) before dialing so the voice agent never commits unauthorized terms.
- **24+ Native Languages (Stock Neural Voices Only — No Voice Cloning):** Automatically greets and speaks in the callee's language (English, German, French, Spanish, Italian, Dutch, Portuguese, Polish, Czech, Swedish, Norwegian, Danish, Finnish, Greek, Turkish, Hebrew, Ukrainian, Russian, Arabic, and more) using standard pre-built neural TTS voices with upfront AI disclosure, adapting dynamically if the interlocutor switches languages mid-call. Dial & Done never clones a real person's voice.
- **Live Mid-Call Escalations & Whispers:** When a callee asks an out-of-policy question (e.g., an unexpected deposit or different date), Dial & Done holds briefly and wakes Claude / Claude Duet immediately (`requires_user_confirmation`) so you stay in control.
- **Proactive Claude Duet Workflows:** Combine Dial & Done with Gmail, Google Calendar, and Slack in Claude Duet — schedule calls for target business hours (`scheduled_at`) while you sleep, let Duet wait on hold in the cloud, and wake up to verified results with verbatim quotes in your Morning Brief.
- **Verified Personal Caller ID & Dedicated Numbers:** Verify your existing mobile number via a 30-second keypad call so recipients see your number, or provision a dedicated DID with inbound callback routing.
- **Starter Call Credit:** New accounts signing up through the OAuth 2.1 flow receive **$2.00 in starter call credit** automatically.

---

## MCP Tools Included

| Tool | Mode | Description |
|---|---|---|
| `get_phone_identity` | Read-only | Inspect active outbound Caller ID, dedicated DIDs, assistant display name, and call credit balance. |
| `execute_phone_task` | Write / Gate | Place or schedule a bounded outbound phone call (`+E.164`) and wait for completion or mid-call escalation. |
| `get_phone_task` | Read-only | Check live call status, pending escalation questions, verified outcome, and verbatim evidence (supports long-polling). |
| `respond_to_escalation` | Write / Gate | Answer a live mid-call escalation (`decision_id`) or inject a real-time whisper (`decision_id="whisper"`). |
| `cancel_phone_task` | Write / Gate | Immediate kill switch — sends SIP `BYE` (`<200ms`) and aborts an active or scheduled call. |
| `get_phone_task_transcript` | Read-only | Retrieve the full diarized stereo transcript (`agent` vs `callee`) for audit. |
| `manage_phone_identity` | Write / Gate | Verify personal Caller ID, provision/release dedicated DIDs (+CNAM), or configure assistant display name and stock TTS engine. |

---

## Installation

### Claude.ai & Claude Duet
1. Install **Dial & Done** from the **Claude Directory** (`claude.ai/plugins`), or open **Customize → Connectors → Add custom connector** and enter:
   ```text
   https://dialanddone.com/v1/mcp
   ```
2. Complete the one-time **OAuth 2.1 + PKCE** sign-in (email/phone 6-digit code or API key). Your connected phone line and `phone-errands` skill are automatically available in both Claude chat and **Claude Duet**.

### Claude Code CLI
```bash
/plugin install dial-and-done --marketplace daxxac/dial-and-done-claude
```
Or mount the remote MCP server directly:
```bash
claude mcp add --transport http dial-and-done https://dialanddone.com/v1/mcp
```

---

## Safety & Compliance

Dial & Done enforces upfront AI disclosure on every call, speaks exclusively in standard pre-built stock neural TTS voices (**no voice cloning**), enforces region-aware recording consent, strict preflight blocks against emergency numbers (`911`/`112`/`999`), anti-impersonation and anti-phishing filters, and per-number anti-harassment rate limits.

## Support

Questions or support: [dasha@dialanddone.com](mailto:dasha@dialanddone.com) · [https://dialanddone.com/en/developers](https://dialanddone.com/en/developers)
