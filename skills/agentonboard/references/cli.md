# Managing AgentOnboard via CLI

Use `@agentonboard/cli` (`aon`) when the user asks you to manage their AgentOnboard account from the terminal: create, update, pause, resume, or delete AI Agents; create or revoke API Keys; edit Domain rules; inspect activity logs; manage alerts; or update account settings.

For signing in to third-party services at runtime, follow the Remote MCP flow in [`SKILL.md`](../SKILL.md) instead.

## Credentials

- `aon_cli_...` is a CLI management session created by `aon login` (account control plane).
- `aon_live_...` is an Agent API Key used only for minting Agent Identity Tokens via Remote MCP or `aon token mint`.
- Keep both credentials out of commits, logs, and echoed command output.

## Workflow

1. **Check CLI and session**
   ```bash
   aon whoami --json
   ```
   - Exit `0`: proceed.
   - Missing binary: tell the user to run `npm install -g @agentonboard/cli`, or install it with their approval.
   - Exit `3` (unauthenticated): ask the user to run `aon login` in their terminal and approve the verification code in their browser. **Done when** `aon whoami --json` exits `0`.

2. **Inspect the live command schema**
   ```bash
   aon commands --json
   ```
   Read exact command names, flags, and exit codes from `aon commands --json` rather than guessing.

3. **Preview destructive changes**
   Run `--dry-run --json` before `agents delete`, `keys revoke`, `alerts delete`, `auth revoke`, or Domain policy changes, and confirm with the user when the action is irreversible.

4. **Execute and verify**
   Run the command with `--json` (non-TTY output defaults to JSON). Report the created/updated IDs and confirm the final state.
   - For `keys create`, remind the user that the raw key is revealed once and ask where they want it configured without writing it into tracked files.

   **Done when** the command exits `0` and the reported state matches the user's request.
