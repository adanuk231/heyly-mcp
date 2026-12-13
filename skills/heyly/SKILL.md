---
name: heyly
description: Use Heyly MCP to read your daily Brief, search calls and transcripts, inspect caller dossiers and living memory, follow active calls live with silent prompter tips, manage contacts, tasks, #Projects, voice agents, and draft WhatsApp replies.
---

# Heyly AI Phone Copilot

Heyly connects your agent to your Heyly account over Streamable HTTP + OAuth 2.1 (`https://api.heyly.ai/mcp`).

## Recommended Workflows

1. **Morning / Daily Brief:** Call `heyly_get_brief` + `heyly_list_actions` to review today's missed calls, open tasks, and pending approvals in one pass.
2. **Pre-Call Prep:** Call `heyly_get_caller_dossier` (or `heyly_directory_lookup` for unknown numbers) + `heyly_query_memory` before dialing.
3. **Live Call Copilot:** Find an active call with `heyly_list_calls(status="active")`, call `heyly_tap_subscribe`, poll `heyly_tap_read_stream(wait_secs=25)`, verify facts with `heyly_search` / `heyly_query_memory`, and push silent cards to the user's screen with `heyly_tap_inject(mode="prompter")`.
4. **Post-Call Follow-up:** Read `heyly_get_call` + `heyly_get_transcript`, save durable facts with `heyly_save_memory`, create tasks with `heyly_manage_contact_task`, and draft a WhatsApp reply with `heyly_wa_draft`.
5. **Answer a question about a call** ("what did Dana say about the price last night?"):
   1. `heyly_list_calls(person="Dana", date="yesterday")`. Names work in Hebrew or Latin letters; dates are local time.
   2. `heyly_get_transcript(call_id, find="price|cost")`, or `from` / `to` for a part. Do not read a whole long call to find one thing.
   3. If the text reads garbled, or you must quote it exactly, run `heyly_reanalyze_call(call_id, mode="retranscribe", from, to)` for that part and read it again. It costs about $0.02 per 3 minutes, is stored, and is never charged twice. `version="both"` shows the live and the accurate text together.
   4. No transcript? `transcript_status` says why. `near_silent` means nobody could be heard: do not retry.
   5. To hear it: `heyly_get_call(call_id, audio_link=true, audio_from, audio_to)`. The link works for 15 minutes for anyone who has it, so do not post it.

## Safety Model

- Read tools (`readOnlyHint: true`) are safe and never modify external state.
- External side-effect tools (`heyly_dial`, `heyly_hangup_call`, `heyly_route_call`, `heyly_send_voice_agent`, `heyly_wa_send`, `heyly_execute_action`, `heyly_manage_automation`, `heyly_deploy_agent`, `heyly_update_agent_setup`, `heyly_grant_number_access`, and caller-audible `heyly_tap_inject` modes) are gated OFF by default in the Heyly per-number policy and audited on every call.
