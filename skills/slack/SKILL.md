---
name: Slack
description: Slack access and posting rules — use whenever a task involves Slack channels, messages, the Slack MCP server, or Slack auth checks.
---

# Slack

Whenever I ask you to look into Slack, confirm the MCP auth is still good before anything else; if it is not, ask me for fresh tokens and update the two `environment` entries.

- The Slack MCP is a local `slack-mcp-server` configured with `SLACK_MCP_XOXC_TOKEN` + `SLACK_MCP_XOXD_TOKEN`.
- Those are Slack web-session tokens: they **expire when the Slack web session ends**, so treat them as potentially stale on every Slack request.
- Check the pair with the host's MCP listing (opencode: `opencode mcp list`) or a cheap `auth.test`; `invalid_auth` / not authenticated means fresh tokens are needed.
- How I get them: from a **browser** Slack session (`app.slack.com`), the `d` cookie for `xoxd`, and `JSON.parse(localStorage.localConfig_v2).teams[<team>].token` for `xoxc`.
- Do not post anything to Slack unless I explicitly ask in the current prompt.
