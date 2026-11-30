---
name: project_render_rest_api_fallback_when_mcp_down
description: Render MCP down (ENOTFOUND mcp.render.com) does NOT mean blind on Render — the REST API api.render.com still works with the key file.
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-11-30T18:22:30.679Z
---

When the Render MCP fails to connect with `getaddrinfo ENOTFOUND mcp.render.com`, that is only the MCP **host** being unresolvable — the Render **REST API at `api.render.com` is still reachable**, so a session is NOT blind on Render. Authenticate with the API key in `C:/Users/dj/_render_key_val.txt` (read from the FILE, never echo/commit it — see [[feedback_api_keys_via_file]]) as header `Authorization: Bearer <key>`.

Verified 2026-11-30 (Render MCP was down the whole session): I confirmed a deploy was live via
`GET https://api.render.com/v1/services/srv-d78le0fkijhs738dsli0/deploys?limit=6` — each item's `deploy.status` (`live` / `deactivated`), `deploy.commit.id`, and `finishedAt`. That proved commit dc5ca05a was live (finished, superseding e35285fc) WITHOUT the MCP and without calling an owner-walled app endpoint.

**Why:** the fleet repeatedly says "Render MCP is down, so I can't check the deploy / metrics / logs." That conflates the MCP transport with Render itself. The REST API is a full substitute for read checks (deploys, services, metrics, logs, env listing). It was the only way this session could served-confirm a backend deploy (sms.py has no served marker to byte-fetch).

**How to apply:** before declaring "can't verify the deploy / can't reach Render," hit `api.render.com` with the key file first (ties to [[feedback_verify_limits_before_declaring]]). Service = `srv-d78le0fkijhs738dsli0`, workspace = `tea-d78l9fqdbo4c7388n9og`. Keep it READ-ONLY for verification; NEVER PUT env-vars via REST without the fetch-full-list + merge discipline (see [[feedback_render_env_var_patch_not_put]]).
