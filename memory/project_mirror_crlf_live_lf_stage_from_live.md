---
name: project_mirror_crlf_live_lf_stage_from_live
description: "saunders-render-app GitHub blobs are LF now; the local mirror checkout is CRLF (autocrlf) — stage pushes from the gh-api LIVE base, never the mirror copy."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-16T21:26:14.565Z
---

Verified firsthand 2026-12-16 during the Odoo-rate-relief staging: in `windowandsolarcare-hash/saunders-render-app`, the **live GitHub blobs are LF**, but the **local read-only mirror** (`C:\Users\dj\Documents\Business\Saunders Render App`) renders them **CRLF** (Windows `core.autocrlf` on checkout).

Firsthand numbers: live `main.py` via `gh api contents` = 77,358 bytes, 0 `\r\n` (LF), blob sha `4bba3790`; the mirror copy = 78,639 bytes, 1,281 `\r\n` (CRLF). The 1,281-byte gap = exactly the line count. Same for `feed.py` (live 57,404 LF / mirror 58,501 CRLF). git-blob sha is computed on the stored blob, which is the **LF** form on GitHub.

**Why it matters:** if you stage a surgical edit by reading the MIRROR in binary (to "preserve line endings"), you preserve CRLF and your pushed blob differs from live on **every line** — a 1,281-line mass-ending diff masquerading as a 1-line change, and the sha won't line up with a live-based diff. This is the inverse of the stale CLAUDE.md "APPROACHES THAT FAILED" note that says GitHub-fetched files have CRLF — for THIS repo today they are LF (consistent with recent LF-normalized deploys).

**How to apply:** when staging any push to this repo, fetch the **LIVE** base with `gh api repos/<repo>/contents/<path> --jq '.content' | base64 -d`, apply your byte-edit to THAT, and diff/sha against it. Do not stage from the mirror working copy. Confirm the base is LF (`b"\r\n" not in base`) before editing. `git hash-object <staged>` must equal the eventual push base's `.sha` lineage, and `diff -u <live_base> <staged>` must show only your intended hunks. Ties to [[feedback_windows_python_msys_path_and_crlf_files]], [[feedback_staged_mirror_stale_base_refetch]], [[feedback_push_compare_and_swap]].
