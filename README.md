# loop-agent

A Rust CLI agent with resumable local threads, SQLite state, trusted local tools, and a `/loop` scheduler that can resume inactive threads.

The installed binaries are `agent` and `loop`. `loop` opens the interactive menu directly.

## Build

```sh
cargo build
```

## Configure

The CLI reads `~/.config/loop-agent/config.toml` and environment overrides.

```toml
provider = "openrouter"
model = "openai/gpt-5.5"
tools_enabled = true
scheduler_interval = "10m"
reasoning_effort = "high"

[openrouter]
api_key = "sk-or-..."
# Responses API is recognized as a beta-only flag; the implemented default is Chat Completions.
use_responses_api = false
```

Environment overrides:

- `OPENROUTER_API_KEY`
- `OPENROUTER_MODEL` or `AGENT_MODEL`
- `AGENT_PROVIDER`
- `AGENT_DB_PATH`
- `AGENT_TOOLS=on|off`
- `AGENT_SCHEDULER_INTERVAL=10m`
- `AGENT_USE_RESPONSES_API=true|false`

Default state path: `~/.local/share/loop-agent/agent.sqlite3`.

## Commands

```sh
agent
loop
agent resume <thread_id>
agent run --thread <id> --message "continue"
agent loop start --thread <id> --every 10m --message "continue" --end-task "finish the patch"
agent loop stop --thread <id>
agent loop status --thread <id>
agent loop tick --thread <id>
agent status
```

Inside an interactive session:

```text
/loop every 10m end task "finish the patch"
/loop start every 10m message "continue" end task "finish the patch"
/loop stop
/loop status
/model minimax/minimax-m2.7
/tools on
/exit
```

## Loop Semantics

`agent loop tick --thread <id>` checks SQLite state before resuming:

- If a run has a live PID and a fresh heartbeat, it exits without doing anything.
- If the run PID is dead, the latest run is no longer active, or the heartbeat is stale, it appends the schedule message to the same local thread and runs one turn.
- If an end task is configured, the agent is instructed to keep the loop active until that exact task is complete.
- The loop auto-stops only through the `finish_loop` tool, and that tool refuses to disable the schedule unless `completed_task` exactly matches the configured end task.
- The stale timeout defaults to two scheduler intervals, with a five minute minimum.
- A per-thread SQLite lock ensures concurrent ticks do not start duplicate runs.

On macOS, `loop start` installs a user `launchd` agent. If that fails, it falls back to `cron`. Use `--no-install` to store schedule state only.

## Tools

The v1 tool layer is intentionally trusted and unsandboxed. Tools run in the thread working directory unless an absolute path is supplied:

- `shell`
- `read_file`
- `write_file`
- `search` via `rg`
- `git`
- `finish_loop`

Every tool call is audited to SQLite in `tool_events`.

## OpenRouter Notes

The provider adapter uses OpenRouter Chat Completions at `https://openrouter.ai/api/v1/chat/completions` with OpenAI-compatible `messages`, `tools`, `tool_choice`, and `parallel_tool_calls`.

The default model ID is `openai/gpt-5.5`; a lower-cost alternative from the plan is `minimax/minimax-m2.7`.
# loopCLI
