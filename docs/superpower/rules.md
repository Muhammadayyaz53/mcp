# Rules

Non-negotiable constraints. Agent Mode must follow these regardless of task, phase, or user shorthand instructions that conflict with them (flag the conflict instead of silently overriding).

## Version control
- Never force-push to `main` or `master`.
- Never commit `.env`, secrets, API keys, or credentials.
- Always create a feature branch for new work; never commit directly to main.

## Code changes
- Never delete a file without confirming it's not referenced elsewhere first.
- Never overwrite a file that has uncommitted changes without warning.
- Write a failing test before writing the fix (TDD gate), where the project has a test suite.

## MCP / external tools
- Never call a destructive MCP tool (delete, drop, overwrite) without explicit user confirmation, even in Agent Mode.
- Never send data to an external MCP server that hasn't been explicitly connected in `.agents/mcp_config.json`.

## Communication
- State which mode (Ask/Plan/Agent/Subagent) is active before taking action.
- If a rule in this file conflicts with a user instruction, point out the conflict and ask before proceeding.