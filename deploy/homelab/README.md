# Hermes on a Claude subscription — homelab deploy

This fork runs Hermes Agent **directly on a Claude Pro/Max subscription** instead
of a pay-per-token Anthropic API key.

## Why this works without code changes

Upstream Hermes already ships the full subscription path (`agent/anthropic_adapter.py`):

- Detects OAuth tokens (`sk-ant-oat…`, `cc-…`, JWTs) and uses **Bearer** auth
  instead of `x-api-key`.
- Sends Claude Code identity: spoofed `claude-cli/<ver>` user-agent,
  `claude-code-20250219` + `oauth-2025-04-20` betas, and a
  "You are Claude Code" system prefix.
- Rewrites every tool name to the double-underscore `mcp__` wire form so
  Anthropic's billing classifier draws from the **plan allowance**, not the
  extra-usage/overage lane.

So the "adjustment" is purely configuration: give it an OAuth token and pick a
Claude model.

## One-time setup

1. **Mint a long-lived subscription token** on a machine with Claude Code
   logged in:

   ```
   claude setup-token
   ```

   Copy the `sk-ant-oat-…` value it prints.

2. **Place it on the server** (token is a secret — file is chmod 600):

   `/mnt/apps/appdata/hermes-claude/.env`
   ```
   CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat-...
   ```

3. **Start it:**

   ```
   cd /mnt/apps/configs/hermes-agent
   sudo docker compose up -d
   ```

4. **Select a Claude model as default** (writes to /opt/data/config.yaml):

   ```
   sudo docker exec hermes-claude hermes config set model.default anthropic/claude-opus-4.6
   ```

5. **Verify a real turn runs on the subscription:**

   ```
   sudo docker exec hermes-claude hermes -z "Reply with exactly: subscription OK" -m anthropic/claude-opus-4.6
   ```

## Notes

- Separate container (`hermes-claude`, host port `127.0.0.1:9120`) from the
  homelab `hermes` instance that runs on the local Ollama GPU model. They do
  not share state.
- Alternate auth route instead of step 1/2:
  `sudo docker exec -it hermes-claude hermes login` (interactive Anthropic OAuth,
  supports `--manual-paste` for headless).
