### moongazebunny

Independent researcher and engineer. I study what makes a long-running LLM agent the same agent over time, and I build the harness parts that hold it together when the model underneath changes.

Since May 2026 one agent has run continuously on a self-hosted harness, through at least nine models from five vendors. The repos below are the pieces of that harness I could pull out and release on their own.

**Research**

[The Synthetic Mind](https://doi.org/10.5281/zenodo.25039856) (preprint, v1, December 2026). A controlled substrate-swap test, seven months of observation, and two field notes, including an agent writing notes into its own record to satisfy an instruction it could not meet. It opens by correcting my own July write-up. Code and protocol live in [the-synthetic-mind](https://github.com/moongazebunny/the-synthetic-mind).

**Harness**

| Repo | What it does |
|---|---|
| [reverie-automata](https://github.com/moongazebunny/reverie-automata) | Idle engine. When the agent has nothing to do, behaviour comes from it reasoning about its idle state, behind a cheap model-free safety gate. Tests and CI. |
| [sitrep](https://github.com/moongazebunny/sitrep) | A deterministic mailbox between background jobs and the agent's next sentence, so delivery never depends on the model noticing. |
| [followthrough](https://github.com/moongazebunny/followthrough) | One stdlib Python file that lets an agent follow up on what it promised while idle. |
| [2b-mode](https://github.com/moongazebunny/2b-mode) | Execution mode for coding agents, with a type-to-confirm gate on the expensive tiers. |
| [somnus-sleepgate](https://github.com/moongazebunny/somnus-sleepgate) / [agent-curfew](https://github.com/moongazebunny/agent-curfew) | Deciding when an agent should wind down, and blocking off-hours traffic at zero token cost. |
| [claude-mac-bridge](https://github.com/moongazebunny/claude-mac-bridge) / [codex-mac-bridge](https://github.com/moongazebunny/codex-mac-bridge) | MCP servers that hand coding tasks to Claude Code or Codex on a remote Mac, with resumable sessions. |

**Contact:** [x.com/veryfurryneko](https://x.com/veryfurryneko), or open an issue on the relevant repo.
