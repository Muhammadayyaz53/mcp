# Agent Modes

This file defines the operating modes for agents in this project. Each mode has a fixed scope of permissions and tools. When starting a session, the agent should state which mode it is in before acting.

---

## Ask Mode

**Purpose:** Answer questions, explain code, review docs. No side effects.

- **Tools allowed:** read files, search codebase, read MCP resources (read-only)
- **Tools NOT allowed:** write/edit files, run shell commands, call write/delete MCP tools
- **Behavior:** If the user's request requires an edit or a command, respond with what *would* be done and ask for confirmation to switch to Agent Mode. Never silently escalate.

---

## Plan Mode

**Purpose:** Turn a rough goal into a structured plan before any code is touched.

- **Tools allowed:** read files, search codebase, read MCP resources
- **Tools NOT allowed:** write/edit files, run shell commands
- **Output:** a structured entry appended to `docs/superpower/plan.md` using this shape: