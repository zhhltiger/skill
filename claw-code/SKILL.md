---
name: claw-code
description: Claw Code — clean-room agent harness framework (Python porting workspace + Rust CLI). Use when working on the claw-code project itself, or when building agent harness/tool orchestration systems inspired by Claude Code's architecture.
---

# Claw Code

Better Harness Tools — a clean-room agent harness framework with Python workspace and Rust CLI implementations.

## Project Structure

```
claw-code/
├── src/                          # Python porting workspace
│   ├── main.py                   # CLI entrypoint
│   ├── models.py                 # Shared dataclasses (Subsystem, PortingModule, etc.)
│   ├── commands.py               # Command backlog metadata
│   ├── tools.py                  # Tool backlog metadata
│   ├── runtime.py                # PortRuntime — prompt routing, bootstrap, turn loop
│   ├── query_engine.py           # Port orchestration summary layer
│   ├── port_manifest.py          # Workspace manifest generation
│   ├── parity_audit.py           # Parity audit against archived TS source
│   ├── setup.py                  # Setup/prefetch orchestration
│   ├── session_store.py          # Session persistence
│   ├── permissions.py            # Tool permission context
│   ├── tool_pool.py              # Tool pool assembly
│   ├── bootstrap_graph.py        # Bootstrap/runtime graph stages
│   ├── command_graph.py          # Command graph segmentation
│   ├── remote_runtime.py         # Remote/SSH/teleport runtime modes
│   ├── context.py                # Workspace context
│   ├── deferred_init.py          # Trust-gated deferred init
│   ├── prefetch.py               # Keychain/project prefetch
│   ├── transcript.py             # Transcript management
│   └── reference_data/           # Snapshot files (commands, tools, subsystems)
│       └── subsystems/           # Per-subsystem metadata JSON
│           └── skills.json       # Skills subsystem snapshot
├── rust/                         # Rust CLI implementation
│   └── crates/
│       ├── api/                  # Anthropic API client + SSE streaming
│       ├── commands/             # Shared slash-command metadata
│       ├── compat-harness/       # TS manifest extraction harness
│       ├── runtime/              # Session/runtime/config/prompt orchestration
│       ├── rusty-claude-cli/     # Main CLI binary (REPL + prompt mode)
│       └── tools/                # Built-in tool implementations
└── tests/                        # Python verification
```

## Python Workspace CLI

Run from claw-code root:

```bash
python -m src.main summary                  # Render Markdown summary
python -m src.main manifest                  # Print workspace manifest
python -m src.main subsystems --limit 16     # List subsystems
python -m src.main parity-audit              # Run parity audit
python -m src.main setup-report              # Setup/prefetch report
python -m src.main command-graph             # Command graph segmentation
python -m src.main tool-pool                 # Tool pool assembly
python -m src.main bootstrap-graph           # Bootstrap graph stages
python -m src.main commands --limit 20       # List mirrored commands
python -m src.main tools --limit 20          # List mirrored tools
python -m src.main route "prompt..."         # Route prompt
python -m src.main bootstrap "prompt..."     # Bootstrap session
python -m src.main turn-loop "prompt..."     # Run turn loop
```

Test all:
```bash
python -m unittest discover -s tests -v
```

## Rust CLI

Build:
```bash
cd rust
cargo build --release -p rusty-claude-cli
```

Run:
```bash
cd rust
cargo run -p rusty-claude-cli -- prompt "Ask something"     # Single prompt
cargo run -p rusty-claude-cli --                              # REPL mode
cargo run -p rusty-claude-cli -- init                         # Bootstrap project
cargo run -p rusty-claude-cli -- login                        # OAuth login
cargo run -p rusty-claude-cli -- --help                       # Help
```

Test:
```bash
cd rust
cargo test --workspace --exclude compat-harness
```

## REPL Slash Commands

| Command | Description |
|---------|-------------|
| `/help` | Show help |
| `/status` | Session status |
| `/compact` | Compact session history |
| `/model [name]` | Inspect/switch model |
| `/permissions [mode]` | Inspect/switch permissions |
| `/clear` | Clear session |
| `/cost` | Token usage |
| `/resume <id>` | Load saved session |
| `/config` | Inspect config |
| `/memory` | Inspect memory files |
| `/init` | Bootstrap `.claude.json` |
| `/diff` | Git diff |
| `/version` | Version info |
| `/export [file]` | Export transcript |
| `/sessions` | List sessions |
| `/exit` | Exit REPL |

## Environment Variables

- `ANTHROPIC_API_KEY` — API credential
- `ANTHROPIC_BASE_URL` — API base URL override
- `ANTHROPIC_MODEL` — Default model
- `RUSTY_CLAUDE_PERMISSION_MODE` — Default permission mode
- `CLAUDE_CONFIG_HOME` — Config root override

## Architecture Notes

The framework implements a modular agent harness with:
- **Commands** — slash-command routing with plugin/skill support
- **Tools** — tool execution pool with MCP support and permission context
- **Runtime** — prompt routing, session management, turn loop execution
- **Bootstrap** — startup/prefetch orchestration with deferred init
- **Remote** — SSH/teleport/direct-connect/deep-link runtime branching

Python workspace uses snapshot-based metadata (`reference_data/`) to mirror the original TS architecture without proprietary source.
