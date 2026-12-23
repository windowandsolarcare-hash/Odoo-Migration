---
name: feedback_handoffs_silent_golive_picker
description: "Everything before go-live runs behind the scenes; DJ approves go-live ONLY in Dispatcher, and Dispatcher itself does the push"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-23T17:04:56.579Z
---

DJ rule (2026-12-23): build, QC, handoffs and self-wake all happen behind the scenes, with no parking. Go-live is DJ's only gate, and he checks ONE place: Dispatcher.

**Flow (DJ approved 2026-12-23):**
1. The builder stages the work and Lead QCs it. Customer-facing work also needs an Audit happy-path pass.
2. The builder sends Dispatcher a GO-LIVE PACKAGE: synopsis, repo, path(s), the absolute local staged file(s), the expected live base blob sha (CAS), the QC'd blob sha, and the ENDPOINT_MAP status.
3. Dispatcher shows DJ an AskUserQuestion picker. DJ's go goes straight to Dispatcher, which is the executing session, so it isn't laundering.
4. Dispatcher does the gh api Contents PUT with CAS from the staged file, confirms the committed blob sha equals the QC'd sha, and messages Lead. Lead verifies the live boot and content.
5. If the base sha has moved, stop and send it back to the builder.
6. ★ FROZEN FILES: a go-live package must point at frozen copies in a unique folder (e.g. C:/Users/dj/_golive/<item>/) that nobody edits after QC. Dispatcher RE-HASHES each file immediately before its PUT (a raw sha1 over the bytes, not git hash-object, which can normalize line endings), and the picker can sit for 20+ minutes. Incident 2026-12-23: Specialists kept editing the shared _stage_opt3 files while DJ's picker was open. messaging.py went out un-QC'd and had to be reverted to its base. Only the QC'd shared.py stayed live.

**Why:** Pickers in the Specialists and Lead windows meant DJ had to check several windows, and the auto-mode classifier blocked relayed "push it" messages. Overnight QC'd fixes stalled for hours.
**How to apply:** Never relay "DJ approved" to another session. Dispatcher pushes, and does it off the critical path of answering DJ. Settings: autoMode.allow (fleet SendMessage, CronCreate, coordination files) and crossSessionInbound=accept were added to ~/.claude/settings.json, with a backup at settings.backup_2026-12-23.json. See [[feedback_no_idle_with_unblocked_work]], [[feedback_deploy_tap_reaches_executor_not_relayed]], [[feedback_github_deployment_bash]].
