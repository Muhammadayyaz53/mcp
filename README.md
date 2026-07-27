# Revnix MCP & Superpower Agent Ecosystem

Welcome to the **Revnix MCP & Superpower Agent** repository. This project showcases a clean integration of the **Model Context Protocol (MCP)** combined with a structured agent automation system ("Superpower Agent") and a premium landing page.

---

## 🚀 Key Features

1. **Model Context Protocol (MCP) Integration**: Connects LLM agents to local workspace tools (e.g., filesystem access) securely and efficiently.
2. **Superpower Agent Framework**: A standardized, rule-based workflow system that guides AI agents through development phases (Setup, Landing Page, Review, Debug, and Brainstorming).
3. **Premium Landing Page**: A modern glassmorphism landing page (`index.html`) with interactive animations, styled using outfit typography and curated CSS gradients.

---

## 📂 Repository Structure

```
├── .agents/
│   └── mcp_config.json       # MCP Server Configurations (e.g., filesystem)
├── .github/
│   └── agents/
│       └── superpower-agent.md # GitHub Agent workflow profile
├── docs/
│   └── superpower/
│       ├── agent.md          # Modes (Ask, Plan, Agent, Subagent)
│       ├── instruction.md    # Pre-flight instructions for AI agents
│       ├── plan.md           # Project roadmap and checklist tracking
│       ├── rules.md          # Core constraints (Version control, code updates)
│       └── skill/            # Pre-configured skills for AI behavior
│           ├── brainstorm/
│           ├── debug/
│           └── review/
├── index.html                # Main entry point (Revnix MCP Landing Page)
```

---

## 💻 Getting Started

### 1. View the Landing Page
The landing page is built using pure HTML/CSS and is fully responsive. You can view it in two ways:
* **Direct Open**: Open `index.html` directly in any web browser.
* **Local HTTP Server**:
  Run a lightweight server using node/npx:
  ```bash
  npx serve .
  ```
  Then open the URL (typically `http://localhost:3000`) in your browser.

### 2. Connect to the MCP Server
This repository comes pre-configured with a **Filesystem MCP Server**. 

To use it with supporting AI agents (like Claude Desktop or Antigravity):
1. The server configuration is stored in `.agents/mcp_config.json`.
2. The server command runs:
   ```bash
   npx -y @modelcontextprotocol/server-filesystem <absolute-path-to-workspace>
   ```
3. Update the path under `args` in `.agents/mcp_config.json` to point to your absolute directory path.

---

## 🤖 Superpower Agent Workflow

AI agents interacting with this repository follow a structured workflow defined in `docs/superpower/`. 

### Agent Modes
* **Ask Mode**: For clarifying requirements, answering questions, and initial brainstorming.
* **Plan Mode**: Creates a detailed implementation plan before writing any code.
* **Agent Mode**: Executes tasks autonomously once the plan is approved by the user.
* **Subagent Mode**: Spawns specialized sub-tasks (like browser verification).

### Workflow Execution (Pre-flight Checklist)
Before any major task, the agent will:
1. Load `docs/superpower/rules.md` to ensure constraints are respected.
2. Read `docs/superpower/agent.md` to establish the correct operating mode.
3. Reference `docs/superpower/skill/` to align behavior with predefined skills (e.g., debug, review).
4. Track implementation progress in `docs/superpower/plan.md`.

---

## 🛡️ Rules and Constraints
* **No force-pushing**: Always push changes safely.
* **No committed secrets**: Sensitive tokens or environment variables must never be checked into git.
* **Confirm destructive actions**: Deleting or overwriting files requires explicit confirmation.
