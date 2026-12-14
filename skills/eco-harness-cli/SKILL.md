---
name: eco-harness-cli
description: Run and control the Eco.AI headless harness (ACOM/Eco.Framework) from a third-party coding agent using the `eco-harness pipeline` CLI. Use when asked to plan, implement, test, review or run an ACOM project, to inspect or approve a parked harness session, to collect run artifacts, or to run the ACOM framework probe. Never hand-roll the harness WebSocket.
metadata:
  opencode/autoinvoke: true
---

# Eco.AI harness via headless CLI

The Eco.AI harness is a separate multi-role agent system: architect → plan gate
→ coder ↔ tester, with optional reviewer. You drive it through the
`eco-harness` CLI. You are not the harness; do not implement its pipeline in
your own process.

## 0. Locate the CLI and server

The CLI ships inside the installed `eco-harness` Python wheel (console script
`eco-harness` and the installer PATH shim). There is no separate CLI package
and no `ECO_HARNESS_CLI_ENABLED` switch; the subcommands are available once the
wheel is installed.

Installed layout created by the production installer:

- `ECO_HOME` — ecosystem root, default `~/ecoos`.
- `ECO_TOOLCHAIN` — `$ECO_HOME/toolchain`.
- `ECO_HARNESS` — app home, `$ECO_TOOLCHAIN/eco-harness` (normally
  `~/ecoos/toolchain/eco-harness`); contains `venv/`, `bin/`, `data/`,
  `.env`, `output/`, `traces/`.
- `ECO_PROJECTS_DIR` — user projects root, `$ECO_HOME/workspace` (normally
  `~/ecoos/workspace`).
- Console script — `$ECO_HARNESS/venv/bin/eco-harness` (POSIX) or
  `%ECO_HARNESS%\venv\Scripts\eco-harness.exe` (Windows).
- PATH shim — `~/.local/bin/eco-harness` (POSIX) or
  `%ECO_HARNESS%\bin\eco-harness.cmd` (Windows). The shim exports `ECO_HOME`,
  `ECO_TOOLCHAIN`, `ECO_HARNESS`, and `ECO_PROJECTS_DIR`, dispatches the CLI
  subcommands, and maps bare `eco-harness` or legacy serve flags (`--host`,
  `--port`) to `serve`. When `ECO_HARNESS_WS` is unset it defaults to
  `ws://127.0.0.1:8000/ws/chat` for the local production server.

Preferred, installed:

```bash
eco-harness pipeline --help
```

If `eco-harness` is not on `PATH`, use the installed app home:

```bash
H="${ECO_HARNESS:-${ECO_HOME:-$HOME/ecoos}/toolchain/eco-harness}"
PY="$H/venv/bin/python"
"$PY" -m eco_harness pipeline --help
```

If `eco-harness` is not installed yet (Linux/macOS native):

```bash
curl -fsSL https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.sh | sh
# Docker install: curl -fsSL .../install.sh | sh -s -- --docker
# Windows PowerShell: irm https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.ps1 | iex
```

**Server URL.** Native and customer-Docker production servers listen on
`http://localhost:8000` and `ws://127.0.0.1:8000/ws/chat`. The production shim
and customer Docker image default `ECO_HARNESS_WS` to
`ws://127.0.0.1:8000/ws/chat`. When invoking the venv or container entrypoint
directly, pass `--url ws://127.0.0.1:8000/ws/chat` (or the custom host/port) or
export `ECO_HARNESS_WS` (always set the production URL explicitly when
bypassing the shim or customer image; the compiled-in fallback is not the
production endpoint and will otherwise produce an exit-5 connection error).

**Older production shims.** Pre-CLI shims hard-coded `serve`, so
`eco-harness pipeline ...` may print `serve` usage or ignore the subcommand.
Use the venv command above (`"$PY" -m eco_harness pipeline ...`) or re-run the
installer to refresh the shim.

**Server startup.** The native installer does not register a background
service; start the server manually (or via systemd/launchd/Task Scheduler).
The customer Docker installer starts the `eco-harness` service automatically on
`127.0.0.1:8000` with `restart: unless-stopped`. If nothing is listening:

```bash
# Native installed mode:
eco-harness                       # serve UI + API on http://localhost:8000
eco-harness doctor                # health report
curl -fsS http://localhost:8000/health

# Customer Docker install:
H="${ECO_HARNESS:-${ECO_HOME:-$HOME/ecoos}/toolchain/eco-harness}"
docker compose -f "$H/docker-compose.yml" up -d --wait
docker compose -f "$H/docker-compose.yml" exec eco-harness python -m eco_harness doctor
```

`status`/`session list` also use the HTTP session API (derived from
`ECO_HARNESS_WS`, or override with `ECO_HARNESS_HTTP_URL` / `--http-url`); pass
`--no-http` for a local registry/checkpoint-only read.

**Hard rule:** never connect to `/ws/chat`, send `user_request`,
`plan_decision`, `escalation_decision`, or `permission_response` yourself.
Use the CLI. If the installed command is missing, use the installed venv
fallback in §0 rather than writing a custom WebSocket client.

## 1. Choose the mode and start a session

**Starting a new session.** There is no `pipeline new` or `pipeline create`
subcommand. **`pipeline run` is the session-start command:** every invocation
without `--session` generates a fresh `thread_id` / `session_id` and creates a
new server-side session. Run multiple `pipeline run` processes concurrently for
multiple sessions; give each session its own `--project-dir` or pass
`--worktree` to isolate its Git working tree. Discover sessions with
`eco-harness session list` / `session show`, and attach/continue an existing
session with `--session ses-XXXXXXXX` (with a prompt it sends a new request on
that thread; without a prompt it resumes the checkpoint). `--dry-run` shows the
proposed new IDs without registering a session; the real summary returns the
actual `session_id` and `thread_id`.

**Mode semantics.** `pipeline run --mode` accepts `auto`, `plan`, `code`,
`test`, and `review`:

- `auto` — full pipeline: Architect → plan gate → Coder ↔ Tester.
- `plan` — Architect only: research + PRD/closed plan; no coder handoff and no
  automatic pipeline.
- `code` — Coder only: direct implementation; no architect pass and no
  automatic test pipeline.
- `test` — Tester only: read-only inspection and runtime testing.
- `review` — Reviewer only: read-only ACOM style/correctness review.

The single-role modes (`plan`, `code`, `test`, `review`) run exactly one role
on a server session and never auto-trigger the cross-role pipeline. The
`migrate` mode exists in the UI/config but is **not** accepted by
`pipeline run --mode`; use the UI/websocket API for it. For a local, in-process
one-shot with no server session/registry/checkpoint, use
`eco-harness run "..." --mode plan|code|test|review` (or the slash forms
`eco-harness /plan "..."`, `/code`, `/test`, `/review`).

| Goal | Command |
|---|---|
| Start a new full-auto session | `eco-harness pipeline run --mode auto` |
| One-shot Architect / plan session | `eco-harness pipeline run --mode plan` |
| One-shot Coder / code session | `eco-harness pipeline run --mode code` |
| One-shot Tester / test session | `eco-harness pipeline run --mode test` |
| One-shot Reviewer / review session | `eco-harness pipeline run --mode review` |
| Local in-process one-shot | `eco-harness run "..." --mode plan\|code\|test\|review` |
| Session state | `pipeline status SESSION` |
| List sessions | `session list` |
| Approval gate | `pipeline approve` / `reject` |
| Continue a parked run | `pipeline resume SESSION` |
| Tail a run | `pipeline watch SESSION` |
| Stop a run | `pipeline cancel SESSION` |
| Collect outputs | `artifacts collect SESSION` |
| Framework diagnostic | `probe acom` |

## 2. Preflight: always dry-run first

```bash
eco-harness pipeline run \
  --dry-run --json \
  --prompt-file /path/to/PRD.md \
  --project-dir /path/to/MyProject \
  --language C
```

Check `url`, `payload`, `project_dir`, `container_project_dir`,
`paths.mappings`, `prompt_sha256`, `auto_approve`, `plan_decision` and
`warnings`. It exits 0 without opening a socket or consuming a run; the
`thread_id`/`session_id` in the dry-run output is a proposed new-session ID and
is not registered. `plan_decision` reflects only a client approval policy; a
server-side auto-approve policy (for example `HARNESS_PLAN_GATE=auto_approve`)
may still approve the plan at runtime and is reported in the final summary
(`plan_approval`). Pass `--auto-approve plan` explicitly for unattended runs, or
handle exit 2 at the gate.

## 3. Run the full pipeline

Human-in-the-loop (recommended default; without `--auto-approve plan` the
command parks at the plan gate and exits **2**):

```bash
eco-harness pipeline run \
  --prompt-file /path/to/PRD.md \
  --project-dir /path/to/MyProject \
  --language C \
  --mode auto \
  --output jsonl \
  --events-file /tmp/my-run.events.jsonl \
  --summary-file /tmp/my-run.summary.json \
  --timeout 3600
```

Unattended plan approval:

```bash
eco-harness pipeline run \
  --prompt-file /path/to/PRD.md \
  --project-dir /path/to/MyProject \
  --language C --mode auto \
  --auto-approve plan \
  --output json \
  --summary-file /tmp/my-run.summary.json
```

`--prompt "inline task"` is the inline alternative to `--prompt-file`;
`--prompt-file -` reads stdin. Without `--auto-approve plan`, the command parks
at the plan gate and exits **2**. That is not success: inspect the plan and call
`approve` or `reject`.

Start-and-return for CI/agents that poll:

```bash
eco-harness pipeline run \
  --prompt-file /path/to/PRD.md \
  --project-dir /path/to/MyProject \
  --auto-approve plan \
  --no-wait --output json
# then poll with the session id from that summary:
eco-harness pipeline status ses-XXXXXXXX --json
# a bare --no-wait disconnect pauses the run; if status is paused
# (exit 2, gate null), continue the same session:
eco-harness pipeline resume ses-XXXXXXXX --auto-approve plan --json
```

`--no-wait` closes the client socket by design, so the server records the run
as `paused/connection_lost`. `status` (or `watch --no-follow`) returns exit 2
with no gate for that state. A following `watch` does not stop on `paused`; it
keeps polling and exits 4 at its deadline, so use `status` for the pause
snapshot. `--auto-approve plan` is per command, not persisted; pass it again on
`resume` when the plan gate will be re-presented.

## 4. Exit codes are the contract

| Code | Meaning | Agent action |
|---:|---|---|
| 0 | success / command accepted | verify summary status |
| 2 | approval/escalation required, or paused after a socket drop | use `status`/`watch --no-follow`; approve/reject a gate, or `resume` when paused |
| 3 | build or test failure | read tester report/artifact, fix or escalate |
| 4 | timeout or cancelled | inspect checkpoint, resume or retry |
| 5 | config/connection/path error | fix URL, roots or project path |
| 6 | artifact collection error | fix `--out`/paths |

`--json` prints exactly one summary object on stdout; progress goes to stderr.
`--jsonl` prints one event per line, ending with `pipeline_done`, whose `data`
is the same summary. Branch on JSON fields, never on human-readable text.

## 5. Handle a parked run

```bash
# What is it waiting for? Also works with no live WebSocket.
eco-harness pipeline status ses-XXXXXXXX --json

# Approve the parked plan; continues the existing session.
eco-harness pipeline approve ses-XXXXXXXX --json

# Reject: reason is stored in the checkpoint; the architect revises.
eco-harness pipeline reject ses-XXXXXXXX \
  --reason "the plan omits the retry policy" --json

# Continue a paused/aborted/checkpointed run without a new user_request.
eco-harness pipeline resume ses-XXXXXXXX --json

# Tail recorded events + status; never sends a new request.
eco-harness pipeline watch ses-XXXXXXXX --jsonl --from-start

# Abort; the server records the session aborted and the CLI exits 4.
eco-harness pipeline cancel ses-XXXXXXXX --json
```

Key rules:

- `approve`/`reject` continue the **same** session; do not start a new run with
  a fresh prompt just to answer a gate.
- `reject --reason` must not be replaced by editing the plan; the architect
  must receive the bounded feedback.
- `resume` continues from the checkpoint. An approved checkpoint continues at
  the coder and does not restart the architect.
- If `status.gate` is `escalation_required`, use `resume` or an explicit
  `--on-escalation` policy; do not blindly approve.
- Exit 2 from `run`, `approve`, `reject`, `resume`, `status` or
  `watch --no-follow` means the session is parked or paused; handle the gate or
  resume it. A streaming `watch` stops only on a terminal state or
  `awaiting_input`; on `paused` it keeps following until its timeout (exit 4).
- For a completed or offline session, `status` can report empty `project_dir`,
  `metrics_path`, or `artifact` when its state comes from an HTTP
  pipeline-state/checkpoint record rather than the final summary. The run
  summary is authoritative; if you know the project path, pass `--project-dir`
  to `status` or `artifacts collect`. `pipeline run --session ses-XXXXXXXX
  --prompt ...` attaches a new request to an existing session; omitting the
  prompt resumes it.

## 6. Output contract

Final summary (`--json` / `pipeline_done.data`) includes:

```text
schema_version, session_id, thread_id, status, exit_code, mode, language,
project_dir, artifact, plan_path, metrics_path, tester_report_path,
events_path, duration_seconds, calls, gate, error, metrics
```

Structured metrics are read from the same `metrics.json` /
`metrics-run-*.json` files as the UI: `calls`, `stage_attempts`,
`turns_to_first_write`, `turns_to_first_green`, `gate_rejections`,
`gate_rule_ids`, `tool_errors_by_class`, `cache_hit_rate`, `full_miss_calls`,
`wall_seconds`, `generation_seconds`, `tool_seconds`,
`plan_gate_wait_seconds`.

Event stream: one compact JSON object per line with `schema_version: 1`,
`seq`, `ts`, `type`, `session_id`, `phase`, `role`, `data`. Required types:
`session_started`, `phase_change`, `usage`, `plan_review_required`,
`escalation_required`, `permission_request`, `heartbeat`, `error`,
`pipeline_done`. JSON Schema files live in
`eco_harness/interfaces/schema/events.schema.json` and
`summary.schema.json`.

## 7. Session discovery

```bash
eco-harness session list
eco-harness session list --json --limit 20
eco-harness session show ses-XXXXXXXX --json
```

Shows id, project, status, phase, age and last event. Use `--project-dir` to
filter, and `--no-http` when the server is down but local checkpoints are
visible. A checkpoint-only project is still discoverable. For a completed
session whose HTTP/checkpoint record has no project path, pass
`--project-dir` when collecting artifacts or inspecting offline state.

## 8. Project paths: native, Docker, worktrees

- Native installed mode: pass the host project path (`--project-dir`). Projects
  normally live under `ECO_PROJECTS_DIR` (`$ECO_HOME/workspace`, default
  `~/ecoos/workspace`) or the folder chosen in the UI (`ECO_PROJECT_DIR`).
- Customer Docker install: the compose file is
  `$ECO_HARNESS/docker-compose.yml` (normally
  `~/ecoos/toolchain/eco-harness/docker-compose.yml`) and the service is
  `eco-harness`. Run the CLI inside the running container:
  ```bash
  H="${ECO_HARNESS:-${ECO_HOME:-$HOME/ecoos}/toolchain/eco-harness}"
  docker compose -f "$H/docker-compose.yml" exec eco-harness \
    python -m eco_harness pipeline run \
    --prompt-file /project/PRD.md --project-dir /project --language C
  ```
  The active project is mounted at `/project`; host `ECO_HOME` is mounted at
  `/home/user/ecoos`; the app home inside the container is
  `/home/user/ecoos/toolchain/eco-harness`. Host folders outside the compose
  mounts need an extra bind mount and an explicit `--map-path` (or a path
  already visible inside the container). The production image defaults
  `ECO_HARNESS_WS` to `ws://127.0.0.1:8000/ws/chat`.
- Explicit mapping: `--map-path HOST=CONTAINER` (repeatable, wins over
  auto-detection), or `--host-root` / `--container-root`; native runs can add
  `--no-auto-map` to avoid compose guesses.
- Git worktree: `--worktree` asks the server to create one under
  `ECO_WORKTREE_ROOT` or the default `<repo-parent>/<repo>.worktrees`
  (production Docker sets `/home/user/ecoos/worktrees`). `--dry-run` only
  shows `worktree: true`; the real run summary reports the actual
  `worktree_path`. For an existing worktree, pass its root as `--project-dir`
  and ensure it is visible at the same path inside the container or add an
  explicit `--map-path`.
- `--dry-run --json` is the source of truth for the resolved mapping.
- Final summary paths are host paths; event payload paths are normalized to
  host paths when possible.

## 9. Approval and escalation policy

Safe default: park at every gate and ask the human.

```bash
--auto-approve plan
--auto-approve toolchain
--auto-approve permissions          # dangerous; explicit only
--auto-approve all                  # requires HARNESS_TRUSTED=1
--on-escalation continue|retry|fail
--approval-file policy.yaml
```

`--approval-file` supports `auto_approve`, `on_escalation`, `plan: approve|reject`,
`reject_reason`, `toolchain: approve`, and
`permissions: allow_session|allow_once`. `allow_once` is not widened to a
session grant. Prefer scoped approvals; never use `--auto-approve all` in a
shared/CI environment unless the environment is explicitly trusted.

## 10. Collect the run package

```bash
eco-harness artifacts collect ses-XXXXXXXX \
  --project-dir /path/to/MyProject \
  --out ./artifacts --include-project --json \
  --events-file /tmp/my-run.events.jsonl \
  --summary-file /tmp/my-run.summary.json
```

Copies plan/spec, `metrics.json` + `metrics-run-*.json`, traces, event/summary
records, tester/reviewer reports, build record and final artifact, plus a
`manifest.json` with sha256/size/source. The collector reads the same metrics
sources as the UI. Pass the same `--events-file`/`--summary-file` used for the
run when they are outside the session run directory; the tester report is
looked up next to them and can also be named explicitly with `--report-file`.
`--traces-root` overrides the traces location; otherwise `HARNESS_TRACES_DIR`
or the default root is used. If the session state has no recorded project path
(for example after an offline/checkpoint-only lookup), pass
`--project-dir /path/to/MyProject`; otherwise collection exits 6 with “has no
project path”.

## 11. ACOM framework probe

```bash
eco-harness probe acom --dry-run --json
eco-harness probe acom --project-dir /tmp/probe --json
```

Scaffolds a temporary APP with `eco-wizard`, injects a probe that checks
`IEcoCommandArguments1` (`get_Count`/`get_Arg`), the interface bus and StdIO
(plus StdLib by default), builds and runs it. It does not consume a pipeline
session. `--keep` keeps a temporary project; an explicit `--project-dir` is
always kept. Live probe requires the toolchain; dry-run does not.

## 12. Verify before claiming success

1. Check the exit code; only 0 is success.
2. Parse `--json` or the final `pipeline_done` event; confirm `status`,
   `exit_code`, `session_id`, `plan_path`, `metrics_path`, `artifact` and
   `error`. One-shot `plan`/`code`/`test`/`review` runs may legitimately have
   empty artifact/report fields.
3. For a parked run, report `gate` and the exact next command; do not call it
   finished. For a `paused` status with no gate, `resume` instead.
4. Collect artifacts when the user needs a reproducible package.
5. If an event stream is consumed, validate required types/data and ignore
   unknown additive types within `schema_version: 1`.
6. Never invent metrics, counts or artifact paths; read `metrics.json` and
   `manifest.json`.

## 13. Troubleshooting

- **Exit 5, connection**: check `--url`/`ECO_HARNESS_WS`; is the server
  running? Production native/UI/API and customer Docker listen on
  `http://localhost:8000` (`ws://127.0.0.1:8000/ws/chat`). The production shim
  and Docker image default `ECO_HARNESS_WS` to `:8000`; when invoking the venv
  or container entrypoint directly, pass `--url ws://127.0.0.1:8000/ws/chat`
  or export `ECO_HARNESS_WS`; otherwise the CLI's compiled-in fallback is not
  the production endpoint and will fail. Old serve-only shims also need the
  venv fallback in §0. `ECO_HARNESS_HTTP_URL` or `--http-url` for status.
- **Exit 5, path**: dry-run; verify host/container mapping and allowed roots.
  Native installed mode accepts host paths; Docker exec expects container paths
  (`/project`, `/home/user/ecoos/...`) unless `--map-path` is supplied.
- **Exit 2**: the run is parked. Use `status` or `watch --no-follow` to inspect
  `gate`; when the gate is null and the status is `paused` (for example after a
  `--no-wait` disconnect), call `resume` (add `--auto-approve plan` if the plan
  gate will re-present). Otherwise use `approve`/`reject`; do not rerun the
  prompt. A streaming `watch` times out (exit 4) on a paused session.
- **Exit 4**: read `error`; check `status`/checkpoint; `resume` after a socket
  drop, or `cancel` to stop.
- **Exit 6**: verify `collect` output directory and source paths; if the error
  says the session has no project path, pass `--project-dir`.
- **Status lacks project/artifact paths**: completed session state read from
  HTTP/checkpoint can omit `project_dir`/`metrics_path`/`artifact`; use the
  final summary or pass `--project-dir` to `status`/`artifacts collect`.
- **Session not found**: pass `--project-dir`, or `--no-http` if using local
  checkpoints; use a full `ses-<uuid>` if a short id is ambiguous.

## 14. Non-negotiable agent behavior

- CLI first. No hand-written WebSocket state machine.
- One session is one `session_id`; approvals belong to that session.
- `pipeline run` without `--session` is the new-session operation; there is no
  `new`/`create` subcommand. Never reuse a session id for a concurrent new run.
- For parallel sessions, isolate with distinct `--project-dir` values or
  `--worktree`; inspect all with `session list`.
- Use `--mode plan|code|test|review` for the corresponding single role, and
  `--mode auto` for the full architect → gate → coder ↔ tester pipeline.
- Do not parse human output for state; use `--json`/`--jsonl`.
- Do not claim a run succeeded on exit 2.
- Do not silently broaden permissions or auto-approve `all`.
- Preserve the user's PRD/project files; the harness owns its run artifacts.
