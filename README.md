# Eco.AI Assembly Meta-Harness

Eco.AI Assembly is a cross-platform ACOM component assembly harness. It owns
the EcoOS domain tools, marketplace RAG, project-generation policy, bounded
role orchestration, human plan approval, and a shared event contract. Agent
backends are replaceable: the built-in agent, Pi, Codex, and Claude Code can
be selected per role.

See the [latest release notes](https://github.com/peerf-eco/eco-harness-releases/releases/latest)
for version-specific changes.

## Install

Two customer-grade flows, both one command, no source checkout.
The installer always downloads **native** eco-package / eco-wizard / ripgrep
builds for your OS and architecture, plus the prebuilt marketplace RAG index,
verified against the release manifest's sha256 checksums. Missing API keys never
block install or launch — finish configuration in the in-app `/setup`
wizard (or later in the app-home `.env`).

### Linux

```bash
curl -fsSL https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.sh | sh
```

or download and inspect first: `curl -fsSLO https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.sh && sh install.sh`.

- Requires `curl` or `wget` (everything else — including Python 3.11 — is
  provided by `uv` automatically, per-user, no sudo).
- Shims land in `~/.local/bin/eco-harness` and `~/.local/bin/eco-harness-update`;
  if `~/.local/bin` is not on your `PATH`, add it:
  `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc` (or your shell profile).

### macOS

```bash
curl -fsSL https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.sh | sh
```

Same as Linux; downloaded binaries are Apple-Silicon/Intel native (arm64 /
x86_64) and the installer strips the Gatekeeper quarantine attribute
(`xattr -d com.apple.quarantine`) so first launch is not blocked. Gatekeeper
may still warn on first run of an unsigned binary — right-click → Open, or
System Settings → Privacy & Security → Allow.

### Windows

From PowerShell:

```powershell
irm https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.ps1 | iex
```

or from cmd.exe:

```bat
powershell -Command "irm 'https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.ps1' | iex"
```

or download and run: `powershell -ExecutionPolicy Bypass -File install.ps1`.
`uv` provides Python 3.11 if missing (3.12 on Windows ARM64 — see below); the app installs to
`%USERPROFILE%\ecoos\toolchain\eco-harness` and `eco-harness.cmd` /
`eco-harness-update.cmd` shims are added to your **user PATH** (available in
new terminals).

**Windows 11 ARM64** (e.g. an Apple-silicon Mac running a Windows 11 ARM64
VM) is fully supported, with no degraded features. The installer detects the
native architecture and prefers the `windows/arm64` build of each tool. Note
that the two tools differ there: **eco-wizard's `windows/arm64` is a native
ARM64 binary**, while **eco-package's is the x64 build republished under the
arm64 name** (GraalVM native-image and aws-crt-jni have no Windows ARM64
target yet) and runs through Windows 11's built-in x64 emulation —
the updater says so explicitly in its report rather than implying a native
install. The installer also selects **Python 3.12** here instead of
3.11 — PyYAML, a required dependency, publishes no `cp311` `win_arm64` wheel,
so 3.11 would fail the install outright. RAG vector search works too: because
upstream `sqlite-vec` has no `win_arm64` wheel, this host installs
`sqlite-vec-win-arm64`, the peerf-eco rebuild of the upstream amalgamation,
which provides the same `sqlite_vec` module. See `WORKING_DOCUMENTATION.md`
§18.10.

### After install (all native OSes)

```bash
eco-harness                 # serve the UI + API on http://localhost:8000
eco-harness serve --port 8080 # custom port (legacy --port maps to serve)
eco-harness doctor          # health report
eco-harness pipeline --help # headless CLI (pipeline/session/artifacts/probe)
eco-harness-update          # self-update (wheel + binaries + RAG index)
```

The installed `eco-harness` shim dispatches all registered CLI subcommands
(`run`, `serve`, `update`, `doctor`, `pipeline`, `session`, `artifacts`,
`probe`). Bare `eco-harness` and the legacy serve flags (`--host`, `--port`)
still map to `serve`. Fresh installs write both shims; updates from this
release onward regenerate them from the newly installed wheel
(`eco-harness-update`, UI **Install Update**, `install.sh --update`,
`install.ps1 -Update`). If you are upgrading from an older pre-fix release
whose shim still hard-codes `serve`, its old updater upgrades the wheel but
cannot replace its own shim: run the new release's `install.sh --update` /
`install.ps1 -Update`, or run `eco-harness-update` a second time so the newly
installed updater refreshes the shims. The same
CLI is also available directly through the
venv: `"$HOME/ecoos/toolchain/eco-harness/venv/bin/python" -m eco_harness
doctor` (Windows:
`%USERPROFILE%\ecoos\toolchain\eco-harness\venv\Scripts\python.exe -m eco_harness doctor`).

Open http://localhost:8000 — the setup wizard at `/setup` walks you through
the OpenRouter key (or **Skip — add later in `.env`**; the app runs degraded
but starts regardless).

### Update notifications (optional)

Set `CHECK_UPDATES=true` in the app-home `.env` (or the process environment)
to have the harness check the public release manifest at startup and on every
new session, throttled by a six-hour cooldown. When a newer core, a changed
harness-managed `eco-package` / `eco-wizard` / `rg` binary (sha256/zip sha256),
or a refreshed RAG index is published, the UI header shows **Install Update**.

- The check reads the same `manifest.json` as the installer and
  `eco-harness update`, so its diff can never disagree with what an install
  would change. User-owned tools (`ECO_PACKAGE` / `ECO_WIZARD` / `ECO_RG`,
  custom paths, `PATH` finds) are reported but never overwritten, so they never
  trigger the notification.
- The **Harness updates** card at the top of **Settings** always shows the
  current version and has a manual **Check for Updates** button; manual checks
  work even when `CHECK_UPDATES` is unset (an explicit click is consent).
- **Install Update** runs `eco-harness update --json` as a background
  subprocess in the harness venv: wheel, managed binaries, RAG index and the
  `framework/devkit` mirror, each only when its version/sha256 actually
  differs. A wheel update needs a harness restart, which the UI prompts for;
  the running process is never restarted automatically and live sessions are
  not interrupted.
- Docker installs cannot run the native updater inside the container. The UI
  still reports availability and tells you to run `docker compose pull`.
  `CHECK_UPDATE` (singular) is accepted as an alias for older `.env` files.

Installed layout (Eco platform standard, see `env.example`):
`ECO_HOME` (default `~/ecoos`) is the ecosystem root, `ECO_TOOLCHAIN` =
`$ECO_HOME/toolchain`, and the app home `ECO_HARNESS` =
`$ECO_TOOLCHAIN/eco-harness`:

```text
~/ecoos/                          # ECO_HOME — Eco OS ecosystem root
├── toolchain/                    # ECO_TOOLCHAIN
│   ├── eco-package/              # ECO_PACKAGE  (native binary + bundle)
│   ├── eco-wizard/               # ECO_WIZARD
│   ├── rg/                       # ECO_RG       (ripgrep, grep tool engine)
│   ├── eco-idl/                  # ECO_IDL      (future)
│   └── eco-harness/              # ECO_HARNESS — this app's home:
│       ├── venv/                 #   Python 3.11 venv (uv-managed)
│       ├── bin/                  #   fallback binary dir + Windows shims
│       ├── data/                 #   marketplace_index.sqlite + marketplace_cache/
│       ├── .env                  #   OPENROUTER_API_KEY, ECO_API_TOKEN, … (chmod 600)
│       ├── workspace.yaml        #   UI settings overrides
│       ├── output/               #   generated projects + session registry
│       └── traces/               #   per-session LLM traces
├── framework/devkit              # ECO_FRAMEWORK
├── framework/runtime             # ECO_FRAMEWORK_RT
├── worktrees/                    # Docker Worktree sessions (ECO_WORKTREE_ROOT)
└── workspace/                    # ECO_PROJECTS_DIR — your projects
```

eco-package / eco-wizard / ripgrep (`rg`) are downloaded ONLY when not
already present: the installer checks `ECO_PACKAGE` (legacy `ECO_CLI`) /
`ECO_WIZARD` / `ECO_RG` env vars and the standard locations (the pre-rename
`eco-cli` spellings count as present too) first, keeps user-installed copies
as-is (version-checked — outdated ones get a replacement recommendation
instead of an overwrite; `PATH` finds are never probed/executed), and installs
fresh downloads into `$ECO_TOOLCHAIN/<tool>`, falling back to the app-home
`bin/` folder when those directories cannot be created. Harness-managed copies
(carrying the `.<tool>.version` marker) are refreshed in place by
`eco-harness-update`. `rg` is the default engine behind the `grep` tool (native
Windows has no POSIX grep); GNU `grep -rnE` and a built-in Python scanner are
automatic fallbacks, and `ECO_GREP_ENGINE=rg|grep|python` can pin one engine.
When `ECO_PACKAGE`, `ECO_WIZARD`, or `ECO_RG` is supplied in the installer
environment, the installer intentionally persists that value into the app-home
`.env`; this keeps the explicitly selected user-owned binary winning on later
launches and avoids silently switching versions.

Uninstall: remove the app home (`~/ecoos/toolchain/eco-harness`, Windows:
`%USERPROFILE%\ecoos\toolchain\eco-harness`; pre-standard installs:
`~/.eco-harness`) and the shim files / user-PATH entry. The installer-managed
tool directories are sibling paths (`$ECO_TOOLCHAIN/eco-package` and
`$ECO_TOOLCHAIN/eco-wizard`); remove those only when they are not shared with
other Eco tools. Preserve `$ECO_HOME/framework` and `$ECO_HOME/workspace` if
other Eco components or projects use them. For a complete Eco installation
removal, delete `$ECO_HOME` only after confirming it contains no other data.

### Docker (any host with Docker)

```bash
# Linux / macOS (note `-s --` to pass flags through the pipe):
curl -fsSL https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.sh | sh -s -- --docker

# Pick the target the image's toolchain builds for (image-backed targets only):
sh install.sh --docker --target linux/x86_64
sh install.sh --docker --target Linux · arm64      # aliases / display spellings ok
sh install.sh --docker --image ghcr.io/peerf-eco/eco-harness:0.1.7-13.2.0-x86_64-debian-x86_64
```

```powershell
# Windows — irm | iex cannot take flags; download first, then run:
curl.exe -fsSLO https://github.com/peerf-eco/eco-harness-releases/releases/latest/download/install.ps1
powershell -ExecutionPolicy Bypass -File install.ps1 -Docker
powershell -ExecutionPolicy Bypass -File install.ps1 -Docker -Target linux/x86_64
```

Installs the release `docker-compose.yml` (fetched from the same public
release; single source of truth with the checked-in `docker/docker-compose.yml`)
into the app home and writes your absolute host paths into the adjacent
`.env` — compose interpolates the volume sources from it, while the
container keeps the standard paths. Then it pulls the **per-target** harness
image from ghcr.io, starts it, and downloads the native binaries and RAG
index from the same public GitHub release (sha256-verified, exactly like the
native flow) into the mounted ecosystem root, which the container sees at the image's
`ECO_HOME` (`/home/user/ecoos`); tools live under `toolchain/<tool>` and the
harness app home at `toolchain/eco-harness`. The in-container update uses the public
release manifest by default — no S3 or extra configuration involved.

**Target selection.** Each published harness image layers the runtime on the
matching public toolchain base
(`ghcr.io/peerf-eco/toolchain:<toolchain_version>-<target_arch>-<distro>-<host_arch>`),
so the baked compiler builds for exactly one target. The tagged image name
encodes it: `<harness_version>-<toolchain_tag>` (e.g.
`0.1.7-13.2.0-x86_64-debian-x86_64`). With no flag the installer maps the host
architecture onto the matching Linux image; `--target <os>/<arch>` selects
another image-backed target (aliases like `x64`/`aarch64` and display
spellings work). A target with no published image stays native-only: the
installer prints the image-backed list and exits rather than silently running
an emulated x86 build. `--image <repo:tag>` bypasses the matrix entirely
(air-gapped / mirror installs). On an interactive terminal with no flag the
installer offers a numbered picker; `curl … | sh` (non-TTY) always uses the
host default without prompting.

If the UI requests a target the running image does not bake, the harness
returns a structured mismatch the chat renders as a dialog: switch the image
(exact command shown), continue with the available image target (clamped and
mirrored into the platform dropdown), or install natively and use
`setup_toolchain`.

```bash
# update the image (re-resolves the same target tag):
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml pull && \
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml up -d
# switch the install to a different image-backed target:
sh install.sh --docker --target linux/arm64
# update the binaries + RAG index (re-runs the manifest-driven download):
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml exec eco-harness python -m eco_harness update
# health:
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml exec eco-harness python -m eco_harness doctor
# headless CLI inside the running container (default endpoint :8000):
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml exec eco-harness \
  python -m eco_harness pipeline --help
```

The customer image exposes the same CLI inside the `eco-harness` container:
use `docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml exec
eco-harness python -m eco_harness <command>` (the wheel's `eco-harness`
console script is equivalent). Its in-container default endpoint is
`ws://127.0.0.1:8000/ws/chat`; pass `--url` or set `ECO_HARNESS_WS` to
override it.

### Key paths / env vars in installed mode

| What | Where |
|---|---|
| Ecosystem root (`ECO_HOME`) | `~/ecoos` (`toolchain/`, `framework/`, `workspace/`) |
| App home (`ECO_HARNESS`) | `$ECO_HOME/toolchain/eco-harness` (`venv/`, `bin/`, `data/`, `.env`, `output/`, `traces/`) |
| User project (`ECO_PROJECT_DIR`) | picked in the UI folder browser (or pre-set with `--project-dir`); defaults to `ECO_PROJECTS_DIR` (`$ECO_HOME/workspace`) when it exists |
| Binary lookup order | explicit → `ECO_PACKAGE` (primary) / `ECO_CLI` (legacy alias) / `ECO_WIZARD` / `ECO_RG` env → `$ECO_TOOLCHAIN/<name>` → app-home `bin/` (`.exe` probed on Windows) → `PATH` |
| Shared project toolchains | `ECO_TOOLCHAIN_CACHE` (Compose: `/data/eco-toolchains`, persistent named volume) |
| Prebuilt index | `$ECO_HARNESS/data/marketplace_index.sqlite` (refreshed by `eco-harness-update`) |
| Update checks | `CHECK_UPDATES=true` (automatic; startup + new session, 6 h cooldown); cached in `$ECO_HARNESS/update-state.json` |
| Config file | `$ECO_HARNESS/.env` (or `$ECO_HARNESS/workspace.yaml` for UI settings) |
| Headless CLI entrypoint | same `eco-harness` shim (POSIX `~/.local/bin/eco-harness`, Windows `%ECO_HARNESS%\bin\eco-harness.cmd`), the venv console script (`$ECO_HARNESS/venv/bin/eco-harness` / `venv\Scripts\eco-harness.exe`), or `python -m eco_harness`; packaged in the wheel, always enabled (no `ECO_HARNESS_CLI_ENABLED` flag) |
| CLI server endpoint | `--url` or `ECO_HARNESS_WS` (alias `HARNESS_WS_URL`), default `ws://127.0.0.1:8000/ws/chat`; `--http-url` / `ECO_HARNESS_HTTP_URL` overrides HTTP discovery |

For the packaging internals (wheel contents, manifest contract, hosted
artifacts, CI pipeline) and the go-live checklist (§18.9) see
`WORKING_DOCUMENTATION.md` §18.

## Optional external CLI backends

Roles can use the built-in internal agent or an external CLI installed on
`PATH`:

- `codex exec --sandbox workspace-write --skip-git-repo-check -` (prompt on stdin)
- `pi -e "prompt"`
- `claude -p` — the adapter adds `--bare`, JSON output, `dontAsk`, and an
  explicit tool list; needs `ANTHROPIC_API_KEY`.

If a configured executable is missing, that role fails with an actionable
error; the harness does not silently fall back to another backend.

## Settings panel

The gear icon opens the settings sidebar with six tabs. Most tabs save into
`.eco-harness/workspace.yaml` (the workspace override layer) and are picked up
by new sessions — running pipelines keep the config they started with. One
**Save settings** button persists the shared tabs; **Discard** reloads the
server state. **Web** is self-contained and has its own **Save web settings**
button (see below).

### Roles — per-role backend, model, reasoning

Each role (architect, coder, tester, reviewer) is a card with three selects:

- **backend** — `internal` or an external CLI (`pi`, `codex`, `claude`, `grok`)
- **model** — any profile from the model registry, or **Custom…** for an
  ad-hoc `provider/model-id` string (no registry entry needed)
- **reasoning** — the levels the **selected model** actually accepts, fetched
  from the provider's catalogue: `minimal` (thinking off) plus the model's own
  efforts, e.g. `low, high, max` for DeepSeek V4.1 — not one fixed ladder shared by
  every model. Overrides the profile default. A level the model does not offer
  stays visible with its translation spelled out (`xhigh → max`) so an existing
  `workspace.yaml` value never silently changes meaning. See
  [Reasoning effort resolution](#reasoning-effort-resolution).

Each role card also has an opt-in **Dynamic reasoning** checkbox. When enabled,
the configured effort is used for first-pass analysis/authoring, while report,
repair, and mechanical verification turns use the model's cheapest supported
tier. It is off by default; measure the A/B before making it a default. A
pinned `reasoning_efforts` declaration still bounds what is available, so pin
`low, high, max` (not `high, max`) when the model supports all three.

### Judge — semantic gate adjudicator

The Roles tab also has a **Judge** card. It is not a fifth agent role: it
configures the harness-wide `JUDGE_GATE` adjudicator for ambiguous *soft*
findings. Hard structural/code rules are never waivable.

- **Off** — deterministic gates only; no judge calls.
- **Shadow** — eligible findings are sent to the judge and logged, but the gate
  outcome never changes. This is the measurement mode.
- **On** — an eligible finding may be downgraded only when the verdict clears
  the confidence threshold and its rule is in the explicit allow-list. On with
  an empty allow-list evaluates like Shadow and waives nothing.

The rule picker lists exactly the rules `config/gate_rules.yaml` marks
judge-waivable (adjudicable with `waiver: judge`). **Use registry defaults**
fills in the rules marked `enabled_by_default`. Switching to On does not
silently widen waivers: it stays fail-closed until an explicit allow-list is
selected. The Judge's model source defaults to a copy of the Coder profile;
choose **Custom model…** to pin an independent model/provider/reasoning.

**`.env` or `workspace.yaml`?** Both work. `env.example` documents the
`JUDGE_GATE_*` variables because environment configuration remains supported
(and is the natural choice for headless/container deployments and managed
`.env` files), while `config/harness.yaml` holds the packaged defaults. The
Settings card is an optional editor for the same values in
`.eco-harness/workspace.yaml`. Resolution is **per key**, highest first:

```text
workspace.yaml judge_gate key saved from the UI
> JUDGE_GATE_* environment variable (.env)
> config/harness.yaml judge_gate
> built-in default
```

Only the keys you actually change in the Judge card are written to
`workspace.yaml`, so untouched fields keep following `.env`. If both define the
same key, the UI-saved workspace value wins — including an empty `rules` list
saved by **Clear ids**, which suppresses env-listed rules. Remove that key from
`.eco-harness/workspace.yaml` (or send `null` through `PUT /config/workspace`)
to restore environment precedence. Keep API keys and other secrets in `.env`
or a secret manager, never in YAML.

### Models — the model registry

Lists every configured model profile with provider/reasoning/PIN badges and
which roles use it. From here you can add, edit, or remove profiles:

- **Add model** takes a profile name, the model ID (`provider/model-id`), a
  provider, the default reasoning level, an optional OpenRouter **provider
  PIN** (a routing hint — which upstream provider serves the model, e.g.
  `tencent`; *not* a secret), and optional `max_tokens` / `temperature`.
- Profiles still owned by `config/models.yaml` can be edited (the edit is
  persisted as a workspace override) or deleted (persisted as a removal
  marker). A profile referenced by a role cannot be deleted.
- The `default` profile always exists — deleting it resets it to the
  `LLM_MODEL` env value.
- The reasoning selector under each profile offers the levels that model
  accepts (fetched, see [Reasoning effort resolution](#reasoning-effort-resolution)).
  DeepSeek's `/models` publishes `effort.supported_levels`, which the harness
  reads. If an endpoint publishes no readable vocabulary (for example a local
  alias), fill in the profile's **Supported efforts** field (or
  `reasoning_efforts` in `.eco-harness/workspace.yaml`): `low, high, max`.
  A new profile is seeded with a supported level once the catalogue/declaration
  answers; a supported level you pick is kept until you change it (or change
  the profile's model). Tick **Model requires reasoning** when the endpoint
  rejects reasoning-off.

### Access — LLM permissions

Permissions are bound to **roles**, not models: models are interchangeable
capability providers, roles are the harness's trust boundary. There are two
layers, resolved per role (later wins, key-by-key):

```text
code defaults < workspace defaults < repo roles.yaml per-role baseline < workspace per-role override
```

- **Harness defaults** — ten tool groups plus a command allowlist applied
  to every role:

  | Group | Gates |
  | --- | --- |
  | File read | `grep` `glob` `read` (line ranges) `bytes_seek` `read_file` `list_dir` `read_component_profile` `probe_component` |
  | File write | `write_file` `patch_file` `edit_file` `record_probe` |
  | Build | `run_build` (make) |
  | Run binaries | `run_artifact` |
  | RAG search | `search_marketplace` |
  | Skills | `read_skill` |
  | Network | `eco_package` `eco_wizard` |
  | Toolchain | `setup_toolchain` (requires both network and toolchain permission) |
  | Web search | `web_search` (DeepSeek/OpenRouter search) |
  | Web fetch | `fetch` (read one URL locally, via DeepSeek, or via OpenRouter) |

  The **command allowlist** narrows execution tokens: make targets (or
  `make` for a default build), artifact basenames for `run_artifact`, and
  eco-package subcommands and `setup_toolchain`. `*` (default) allows
  everything; an **empty list** denies all gated commands.

- **Per-role overrides** — a matrix of the same groups per role. Toggle a
  cell to deviate from the defaults; a `reset` link clears a role's
  deviations. Handoff/stop tools (`to_*`, `fail`) are pipeline plumbing and
  are never gated.

Enforcement is real: denied tools are removed from the role's toolset before
the system prompt is built (the model never sees them), and gated execution
tools are wrapped with the allowlist check (`eco_harness/permissions.py`).
It is a policy layer on top of the tools' own sandboxes (project_dir
containment, eco-package subcommand whitelist), not a replacement for them —
and it applies to **internal** backends only: external CLI backends
(pi/codex/claude/grok, marked `ext` in the matrix) run in their own process
with their own tool policy.

When `ESCALATE_ON_PERMISSION_ERRORS=1`, a path/scope denial becomes an
**Allow once / Allow for session / Deny** card in chat instead of an
immediate tool error. Grants and denials are session-scoped, survive
coder/reviewer resumes, and are visible in the Access panel. Harness-private
session state (`.eco-harness/runs`, `.harness-state`) can never be granted.

### RAG — index import, export, status

Shows live index stats (chunks, size, last import), imports files/folders,
and **exports** `marketplace_index.sqlite` for backup or another workspace.
See [RAG import and export](#rag-import-and-export) for formats and endpoints.

### Web — search and URL fetch for the Architect

Off by default. Enabling the master switch adds `web_search` and `fetch` to
the Architect (Plan phase and pipeline plan phase) when the role uses an
internal backend. The tab controls the mode (`snippets` / `hybrid` /
`managed`), ordered provider fallbacks, local extraction limits, SSRF/domain
policy, and the DeepSeek key. Default chain: DeepSeek Search → OpenRouter →
active LLM providers; fetch: local extraction → DeepSeek Fetch → OpenRouter
Web Fetch. Exa/Tavily/Firecrawl/Parallel/TinyFish are MCP-only and are not
direct provider choices. Changes apply to the next message; running sessions
keep the toolset they started with. See the
[web tools guide](https://github.com/peerf-eco/Eco.AI/blob/main/Eco.Toolchain/Eco.AI.Assembly1/docs/WEB_TOOLS.md)
for privacy, trust-model, and troubleshooting details.

### Trace metrics and Run health

Open the **Trace browser** from a project or session menu and switch to the
**Metrics** tab to inspect the selected session: calls and failures, per-stage
and per-model timing, token usage, list cost, retry and handoff counts, and
cache/prefix-reuse health. The tab loads aggregates lazily, so opening the
browser does not parse every call trace.

Completed pipelines also show a **Run health** card in chat with the run-level
outcome, retry pressure, and cache signals. Per-run and per-session rollups are
written to `<project_dir>/.eco-harness/runs/ses-<8hex>/` as `metrics.json` and
`metrics-run-<start>-<last>.json`; they contain aggregates only, never prompts,
transcripts, or tool output.

## Headless CLI

`eco-harness pipeline` is the headless contract for agents and CI (the full
design is in
[ECO_HARNESS_CLI_PRD.md](https://github.com/peerf-eco/Eco.AI/blob/main/docs/ECO_HARNESS_CLI_PRD.md)).
The canonical third-party agent skill is
[eco-harness-cli/SKILL.md](https://github.com/peerf-eco/Eco.AI/blob/main/docs/eco-harness-cli/SKILL.md);
run/lifecycle recipes are also in
[CLI_PHASE1.md](https://github.com/peerf-eco/Eco.AI/blob/main/docs/harness_contributor/CLI_PHASE1.md)
and
[CLI_PHASE2.md](https://github.com/peerf-eco/Eco.AI/blob/main/docs/harness_contributor/CLI_PHASE2.md).

`pipeline run` without `--session` is the session-start command: there is no
`pipeline new` or `pipeline create` subcommand. Each invocation generates a
fresh `thread_id`/`session_id` and starts a new server-side session. Multiple
`pipeline run` processes can run concurrently; `--project-dir` is always
required, so for concurrent sessions use a unique `--project-dir` per session
or add `--worktree` to isolate its Git working tree.
`--session ses-XXXXXXXX` attaches to an existing session instead of starting a
new one: with `--prompt`/`--prompt-file` it sends a new request on that thread;
without a prompt it sends `pipeline_resume` and resumes the checkpoint. Use
`session list` / `session show` (or `pipeline status`) to discover sessions.
`--dry-run` shows the proposed new `thread_id`/`session_id` and resolved payload
without opening a WebSocket or registering a session; the real summary returns
the actual server-side IDs.

`--dry-run --json` also reports the effective server plan-gate policy
(`server_plan_gate`, `server_plan_gate_source`, `server_plan_gate_status`,
`effective_plan_approval`, and the structured `plan_gate` object). The CLI
probes `GET /health` then `GET /config` with a short HTTP timeout (honoring
`ECO_HARNESS_HTTP_URL` / `HARNESS_HTTP_URL` or the WebSocket host); when the
server is offline or omits the policy, these fields are explicitly `"unknown"`
and dry-run still exits 0. A server `HARNESS_PLAN_GATE=auto_approve` policy
takes precedence over the client's `--auto-approve plan` and yields
`server_auto_approved`; when the server gate is HITL, client approval yields
`client_auto_approved`; with neither, the run parks (`parked`, exit 2).
One-shot modes (`plan`/`code`/`test`/`review`) have no plan gate and report
`effective_plan_approval: "not_applicable"`. Run summaries and `status` include
`plan_gate_result` (`server_auto_approved` | `client_auto_approved` |
`client_rejected` | `parked`), `plan_approval_source` (`server` | `client` |
`none`), and the historical `plan_approval` value.

`--mode` semantics:

- `auto` — full pipeline: Architect -> plan gate -> Coder <-> Tester.
- `plan` — Architect only: research + PRD/closed plan; no coder handoff and no
  automatic pipeline (single-role one-shot).
- `code` — Coder only: direct implementation; no architect pass and no
  automatic test pipeline (single-role one-shot).
- `test` — Tester only: read-only inspection and runtime testing (single-role
  one-shot).
- `review` — Reviewer only: read-only ACOM style/correctness review
  (single-role one-shot).

`plan`/`code`/`test`/`review` are single-role one-shot modes on a server
session with no automatic Architect -> plan gate -> Coder <-> Tester pipeline;
a resumed session may still run reviewers configured in its checkpoint.
`migrate` exists in the UI and websocket API but is not accepted by
`pipeline run --mode`. For a local,
in-process one-shot with no server session, registry, checkpoint or events, use
`eco-harness run "..." --mode plan|code|test|review` (or the slash forms
`eco-harness /plan "..."`, `/code`, `/test`, `/review`). The local one-shot does
not create a server session and has no checkpoint or event stream.

**Endpoint configuration.** The production default is
`ws://127.0.0.1:8000/ws/chat`, matching `serve`'s default port and the
customer Docker image. Override it with `--url`, `ECO_HARNESS_WS`, or the
legacy alias `HARNESS_WS_URL`. The dev Compose stack listens on `:8100`
instead: pass `--url ws://127.0.0.1:8100/ws/chat` or export
`ECO_HARNESS_WS=ws://127.0.0.1:8100/ws/chat` for source-checkout/dev runs.
The native shim defaults `ECO_HARNESS_WS` to `ws://127.0.0.1:8000/ws/chat`
only when neither `ECO_HARNESS_WS` nor `HARNESS_WS_URL` is set; the customer
image sets `HARNESS_WS_URL` so both aliases can override it at runtime. An
explicit `ECO_HARNESS_WS` / `HARNESS_WS_URL` or `--url` always wins.

The headless CLI is always enabled; there is no `ECO_HARNESS_CLI_ENABLED`
flag.

```bash
# Run the full pipeline and stream events (add --auto-approve plan for HITL-free)
eco-harness pipeline run --prompt-file PRD.md --project-dir ~/work/MyProject \
  --output jsonl --events-file run.jsonl --summary-file run.summary.json

# Inspect / control a parked session without a live websocket
eco-harness pipeline status ses-0da4bb4e --json
eco-harness pipeline approve ses-0da4bb4e --json
eco-harness pipeline reject ses-0da4bb4e --reason "add a retry policy" --json
eco-harness pipeline resume ses-0da4bb4e --json
eco-harness pipeline watch ses-0da4bb4e --jsonl
eco-harness pipeline cancel ses-0da4bb4e --json

# Single-role one-shot on a server session (no automatic pipeline)
eco-harness pipeline run --mode plan --prompt-file PRD.md \
  --project-dir ~/work/MyProject --json

# Attach a new request to an existing session (omit the prompt to resume)
eco-harness pipeline run --session ses-0da4bb4e --prompt "continue" \
  --project-dir ~/work/MyProject --json

# Discovery and run packages
eco-harness session list
eco-harness session show ses-0da4bb4e --json
eco-harness artifacts collect ses-0da4bb4e \
  --out ./artifacts --include-project \
  --events-file run.jsonl --summary-file run.summary.json

# Repeatable ACOM framework probe (no pipeline session)
eco-harness probe acom --project-dir /tmp/probe --json

# Same CLI inside the customer Docker container:
docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml \
  exec eco-harness python -m eco_harness pipeline status ses-0da4bb4e --json
```

`pipeline status` / `session show` merge `project_dir`, metrics, artifact and
report paths plus summary-derived fields from the registry, checkpoint, HTTP
pipeline-state and the session run directory when one source omits them; use
`--summary-file` or `--project-dir` only as optional resolver hints (or
`--project-dir` to filter `session list`). `artifacts collect` resolves the
project path from that normalized state and `--summary-file`, so a completed
session normally needs no `--project-dir`; if no source carries it, the error
lists the checked sources and points to `--project-dir`.

Exit codes are part of the contract: `0` success, `2` approval/escalation
required (or paused after a socket drop), `3` build/test failure, `4`
timeout/cancelled, `5` config/connection/path error, `6` artifact-collection
error. A `--no-wait` disconnect pauses the session: `status` or
`watch --no-follow` returns 2 with no gate, `pipeline resume` continues it, and
a streaming `watch` keeps polling until its timeout (exit 4). `--json` prints
exactly one object; `--jsonl` ends with a `pipeline_done` event carrying the
same summary. Event and summary JSON Schemas are frozen at `schema_version: 1`
in `eco_harness/interfaces/schema/`. The summary's structured metrics
(calls/turns/cache/gate waits) are read from the same `metrics.json` files as
the UI.

## Language and platform selection

The UI exposes `C`, `CPP`, `Python`, and `Java` beside the platform selector.
Language prompt and skill profiles are selected from `config/languages.yaml`
and `config/skills/languages/`. Python and Java layouts are intentionally
delegated to the upcoming `eco-wizard` release rather than invented by the
model.

## RAG import and export

The Settings panel (RAG tab) shows live index stats — chunk count, size, and
the last import summary — and accepts individual files, browser-selected
folders, source documents, Markdown/text documentation, and compatible SQLite
dumps. Imports update `marketplace_index.sqlite` through
`scripts/import_rag.py`; **Export** downloads the current index (a valid
SQLite file that can be re-imported as a dump or dropped into another
workspace as-is).

The API endpoints are:

- `GET /rag/status` — chunk count, size, last-import summary
- `POST /rag/import`
- `GET /rag/export`

For CLI use:

```cmd
python scripts/build_marketplace_index.py --rebuild
# Index straight from the ACOM development-kit tree ($ECO_FRAMEWORK) instead
# of a prior fetch into marketplace_cache/:
python scripts/build_marketplace_index.py --rebuild --source framework
python scripts/import_rag.py path/to/docs path/to/dump.sqlite
python scripts/export_rag.py --index marketplace_index.sqlite --out marketplace_index.team.sqlite
```

The current design keeps one shared marketplace index for team exchange.
Separate personal/project indexes and remote MCP-backed retrieval remain
future-compatible extension points.

## Customization

The harness has a two-layer customization model: git-tracked repo defaults
under `config/` and an operator-owned workspace layer under `.eco-harness/`
(no repo changes needed, survives pulls). Everything is resolved at agent
construction; lower layers win only when the workspace layer is absent or
empty.

### Role prompts: `config/prompts/` vs `.eco-harness/prompts/`

Resolution (first non-empty wins):

```text
1. .eco-harness/prompts/<role>.md    workspace override — replaces entirely
2. config/prompts/<role>.md          editable source of truth
3. built-in constant                 fallback in eco_harness/agent/internal/agents/<role>.py
```

Create `.eco-harness/prompts/coder.md` and the coder runs with YOUR text
instead of the repo prompt. An empty or whitespace-only file is treated as
absent, so a stub can never blank out real instructions.

### Skills: same name overrides, new names must be declared

Skill bodies are searched with the **workspace first** (`.eco-harness/skills/`
→ `config/skills/`), name order `v<N>.md → SKILL.md → <skill>.md`:

- **Same name** → your workspace body replaces the repo skill
  (`.eco-harness/skills/acom_framework/v1.md` wins over
  `config/skills/acom_framework/v1.md`).
- **Different name** → it becomes available as an additional skill, but it
  does NOT self-activate. A skill only loads when listed in the merged
  `skill_versions` map (`roles.yaml` / `languages.yaml`, overridable per
  workspace).

To activate skills for a role, override its map in
`.eco-harness/workspace.yaml`:

```yaml
roles:
  coder:
    skill_versions:            # NOTE: wholesale replacement of the repo map
      acom_framework: "1"      # keep — body from .eco-harness/skills/ if present
      eco_wizard: "1"          # keep
      team_style: "1"          # add — .eco-harness/skills/team_style/v1.md
```

Only `budgets` blocks merge key-by-key; every other role/language key
(including `skill_versions`) replaces the repo value wholesale when set in
the workspace file.

### On-demand skills (Anthropic-style)

Large or rarely-needed skills can be made dynamic instead of always baked
into the system prompt. Create a `SKILL.md` with YAML frontmatter:

```markdown
---
name: my_skill
description: One line saying WHEN the agent should fetch this skill.
---
(free-form markdown body)
```

Behavior once referenced from `skill_versions`:

- The prompt receives only the one-line description in an
  `=== ON-DEMAND SKILLS ===` manifest (plus the source path).
- Internal agents fetch the full body on demand via the auto-wired
  `read_skill` tool; external CLI agents read the listed path themselves.
- A plain `v<N>.md` file (or frontmatter-less `SKILL.md`) keeps the classic
  always-injected behavior — both forms coexist.

First live example: `config/skills/component_author/SKILL.md` (~60 KB of ACOM
C templates) — the coder sees only its description until hand-authoring
component code without eco-wizard makes fetching worthwhile.

### Rules files

Project-wide rules go in the root `AGENTS.md`; all layers found are
concatenated (repo root first):

```text
config/agents/<role>/AGENTS.md
.eco-harness/agents/<role>/AGENTS.md
```

### Domain vs language rules split

`config/prompts/acom_domain.md` holds language-agnostic ACOM knowledge
(identifier taxonomy, framework stack, dev-kit boundary, EcoMain flow, trust
model) and is shared by every role and language. All language-specific coding
conventions live once in `config/skills/languages/<lang>.md`. When adding
rules, put them in exactly one place — the two cross-reference each other
instead of duplicating.

The legacy `agent/skills/` root was retired in PRD_2 Phase 2
(`agent/skills/c.md` → `config/skills/component_author/`; the file later
became the on-demand `SKILL.md`). The root-level `agent`/`backend`
directories are now back-compat import shims — real code lives under
`eco_harness/`.

  Language skills belong in `config/skills/languages/<language>.md`. Stable
  prompt changes belong in `config/prompts/`; workspace-specific instructions
  belong in `.eco-harness/`.

## Working modes

The UI mode selector and CLI (defined in `config/modes.yaml`) choose which
role(s) run and whether the automatic plan→implement→verify pipeline is engaged:

- `auto` (default) — the deterministic loop: **architect plans → human plan
  approval (HITM) → coder ↔ tester build & runtime-test**. A lightweight intent
  gate classifies each message first: plain questions are answered directly
  (no pipeline), while a concrete coding task triggers the loop.
- `plan` — architect only: research + PRD / closed plan. **No pipeline and no
  coder hand-off** — the plan is surfaced as the final answer so you can approve
  it later in `auto` / `code`.
- `code` — coder only: direct implementation. **No architect pass and no
  automatic test pipeline**; you drive each phase manually from the mode menu.
- `migrate` — the same `auto` pipeline, but with a migration-focused system
  prompt: analyze the existing codebase, divide it into reusable modules, map
  each to ACOM component contracts, then incrementally refactor.
- `test` — read-only testing agent.
- `review` — read-only ACOM style/correctness reviewer.

In `auto` / `migrate` the architect emits `plan_review_required` and the server
waits for your `plan_decision` before the coder runs (`eco_harness/backend/server.py`).
`plan` / `code` / `test` / `review` load a single primary role with its profile
and no automatic Architect -> plan gate -> Coder <-> Tester pipeline (configured
phase reviewers may still run), so you can switch roles freely from the mode
menu. Each mode selects its own system prompt and capability set from
`config/modes.yaml`.

The headless CLI (`eco-harness pipeline run --mode`) accepts `auto`, `plan`,
`code`, `test`, `review` and maps them to the same role sets:
`auto` = Architect -> plan gate -> Coder <-> Tester; `plan` = Architect;
`code` = Coder; `test` = Tester; `review` = Reviewer. The single-role modes are
server-backed one-shots with no automatic Architect -> plan gate -> Coder <->
Tester pipeline; resumed sessions may still run checkpoint reviewers. `migrate`
is UI/websocket-only and is not accepted by `pipeline run --mode`. For a local,
in-process one-shot with no server session, registry, checkpoint or events, use
`eco-harness run "..." --mode plan|code|test|review` (or `/plan`, `/code`,
`/test`, `/review`). See [Headless CLI](#headless-cli).

## Attaching files & @-mention

The chat input supports **session-scoped file attachments** so the agent can
read your files directly. Attachments ride on **every** message in the current
session (until you start a New Session) — they are not cleared after a single
send, so the planner *and* the coder both see them.

- **@-mention a file** — type `@` anywhere in the message to open a file
  autocomplete. It searches from the active project root (or your home when no
  project is selected) and inserts a `@relative/path` token. The file is added
  to the attachment list and the agent reads it by its real path.
- **`+` button** — opens a file picker rooted at the active project. Select one
  or many files across folders (selections accumulate as you navigate); they are
  attached by absolute path.
- **Paste / drag-and-drop** — paste or drop images and text. Pasted content is
  attached inline (images ≤ 5 MB; larger files should use the `+` picker).
- **Chips** — attached files appear as removable chips above the input. Remove
  any one with its `×`, or clear everything with **New Session** (which keeps
  your platform / language / mode / worktree / project settings).

> **How delivery works:** small text files are inlined into the prompt; large
> text files and images are copied into `project_dir/.eco-attachments/` and
> referenced by path so the agent can `read()` them on demand; files already
> inside the project are referenced by their real relative path (no copy).
> The total attachment payload per message is capped at ~12 MB to protect the
> WebSocket connection.

## Worktree isolation

Enable **Worktree** beside the chat input, or pass `--worktree` to
`eco-harness pipeline run` (or the local `eco-harness run` one-shot). The
harness creates a **detached Git worktree** at the selected
project's repository `HEAD` and uses the corresponding project subdirectory as
`project_dir` for every agent read, write, build, and test in that session.
The primary checkout is never used as the write target. A successful run's
project artifacts **are** copied back by the collection policy below, but Git
commits, branch history, and ignored/untracked merge semantics are not merged
automatically.

When Worktree mode is enabled for a new session, the picker beside the toggle
also lists **existing worktrees** registered with the selected project's
repository (`git worktree list` plus the configured root). Each option shows
its name, checkout path, source repo and the session/commit it came from.
Choosing one reuses that checkout for the new session while the session stays
grouped under its base project card; **Create new worktree** remains the
default and behaves exactly as before. A reused checkout keeps its current
files, which may include local changes rather than a clean `HEAD` tree; an
empty ignored/untracked project target is snapshot-copied and marked
**snapshot** in the reference strip. The websocket field is `worktree_path`;
the backend validates the selection against the repository and the allowed
worktree roots before using it, and reports a preparation failure instead of
running against an empty directory.

### What gets copied into the worktree

There are two distinct cases:

| Selected project | Worktree contents |
|---|---|
| **Ignored project path** — matches `.gitignore` (for example a harness `output/<project>` directory), even when someone force-added a file under it | The **entire current project working tree** is snapshot-copied into the same relative path in the worktree. Hidden files and directories such as `.env`, `.eco-harness/`, `node_modules/`, `.venv/`, build outputs, caches, generated sources, and dependency trees are included. Nested `.git` directories are excluded. |
| **Not ignored, with tracked files** | The normal checkout of the repository at `HEAD`. Uncommitted edits, untracked files, and ignored files from the primary checkout are deliberately **not** copied. |
| **Not ignored, with no tracked files** | The current project working tree is snapshot-copied, as above. This covers new untracked projects that are not excluded by `.gitignore`. |

The snapshot copy is what makes the default development `output/proj-*`
projects usable: `git worktree add` alone only materializes tracked Git objects,
so without this step the agent would see an empty project directory. A forced-
added file under an ignored project path does not change that rule; the whole
project is still snapshotted so the agent does not lose the other working
files.

The snapshot is intentionally complete. It can therefore be large (for example
a JavaScript project's `node_modules/`) and it duplicates ignored secrets such
as `.env` into the worktree. Keep large generated trees out of the project or
use non-Worktree mode when that cost or duplication is unacceptable. For a
non-ignored tracked project, uncommitted changes and ignored dependency trees
are **not** copied; that worktree is a clean checkout of `HEAD`. The UI marks a
snapshot worktree with a **snapshot** badge and explains the contents in the
reference-strip tooltip.

### Repository selection and failure behaviour

- The worktree base is **always the repository containing the selected
  project**. There is no fallback to `ECO_PROJECT_DIR`, the default project, or
  another registered project.
- If the selected folder is not inside a Git repository, Worktree mode is
  rejected with a clear error. The UI disables the toggle when the project Git
  status reports `in_repo: false`.
- If the selected folder resolves to a different repository than the resolved
  base (for example through two Docker mount aliases for the same host
  directory), the request is rejected instead of creating a worktree for the
  wrong project.
- If worktree creation or project seeding fails, the partially created
  worktree is removed and the original error is reported. The primary
  checkout is not modified.

### Naming, location, and lifetime

When no explicit name is given, the directory is auto-named
`<repo>-<session8>-<commit7>` (for example
`Eco.AI.Assembly1-3f2b8c1a-d41cd09`). The name and path appear on the reference
strip below the progress bar as soon as the worktree is created and stay
visible until **New session**.

- `ECO_WORKTREE_ROOT` sets the destination root. UI sessions group worktrees
  under that root by base repository name, so projects with different repos do
  not share a working area.
- Without `ECO_WORKTREE_ROOT`, the default is a sibling of the repository:
  `<repo-parent>/<repo>.worktrees/<name>`.
- Worktrees persist until you remove them. Starting a new session with
  Worktree enabled creates a new worktree; an existing destination name is
  rejected rather than reused.
- The local `eco-harness run` one-shot uses the same creation routine and
  points `project_dir` at the worktree root instead of a selected project
  subpath. `eco-harness pipeline run --worktree` asks the server to create one
  and reports the actual `worktree_path` in the final summary; `--project-dir`
  is always required, so for concurrent sessions use a unique `--project-dir`
  per session, or add `--worktree` to isolate its Git working tree.
- A custom name is available through `--worktree-name` on the local one-shot
  CLI and through `worktree_name` on the websocket request.

### Artifact collection back to the base project

Worktree execution is isolated, but a **successful** session publishes its
results to the base project the user selected (issue #95). This is what makes
the registered project folder — not just the temporary worktree — contain the
build the agent produced. Collection is automatic when a run ends in
`success` or `completed_with_gaps`; `failed` and `aborted` runs are not copied.

The policy is intentionally a **merge**, not a checkout or a directory
replacement:

| Rule | Behaviour |
|---|---|
| Copy vs merge | The worktree project tree is overlaid onto the base project. Directories are created as needed; files that exist only in the base project are never deleted. |
| Overlapping paths | The run wins: a relative path present in the worktree overwrites the base file. This makes repeated runs deterministic — the most recent completed run is authoritative for the files it produced. If you edited the same file in the base checkout while the run was active, reconcile that file manually. |
| Git metadata | `.git` is skipped at every depth. A worktree's `.git` is a pointer file into the primary checkout; copying it would corrupt the base repository. |
| Repo-root projects | When the selected project is the repository root, the worktree root maps onto the primary checkout with the same overlay rules. Skipping `.git` keeps the base repository metadata intact. |
| Repeated runs | Collection is idempotent. A later successful run updates the same paths; session-scoped `plan_ses-<id>.md` and `docs/specs/*_ses-<id>.md` files keep earlier runs' plan/spec artifacts distinct. |

The copied set includes the project tree, the session's
`.eco-harness/runs/ses-<id>/` metrics rollup (and its
`metrics-run-*.json` segments), the plan (`plan_ses-<id>.md`, or legacy
`plan.md`) and every `docs/specs/*_ses-<id>.md` specification. The collection
result is recorded on the session as `artifact_collection` with
`artifacts_collected`, `artifacts_collected_at` and `artifacts_collected_to`
and is returned by the session metadata/export APIs. Completed worktree
sessions recorded before this policy existed are reconciled on the next
registry load. A legacy collection, or a filesystem-error retry on a
successful session, can also be re-run with
`POST /api/sessions/{session_id}/collect` (alias: `/collect-artifacts`).
That endpoint rejects `failed`/`aborted` sessions with HTTP 400 rather than
publishing partial work.

### Runner session id mapping

A runner/orchestrator may identify its run with a different id than the
harness `thread_id` (for example runner `31aca0d1` for harness session
`5efb41d7`). Supply it on the websocket connection or first request using any
of:

- query string: `?thread_id=<thread>&runner_session_id=31aca0d1`
- request field: `{"runner_session_id": "31aca0d1", ...}` on `user_request`
- header: `X-Runner-Session-Id: 31aca0d1`
- environment: `ECO_RUNNER_SESSION_ID=31aca0d1`

The id is stored on the session as `runner_session_id` (and the full
`runner_session_ids` list), as a `runner_sessions` entry in the registry that
maps runner id → harness session/thread id, and in the session export
(`runner_session_id` on every JSONL row). This lets a runner locate the
harness record without treating its own id as a harness thread id.

```cmd
python -m eco_harness run "Review this component" --mode review --worktree
python -m eco_harness /plan "Design a checksum component" --worktree
```

The local `eco-harness run` CLI runs a single role one-shot
(`plan|code|test|review`) in-process with no server session, registry,
checkpoint or event stream. The server-backed full `auto` pipeline and the
single-role `eco-harness pipeline run --mode ...` sessions live in the CLI /
websocket API; `migrate` is UI/websocket-only and is not accepted by
`pipeline run --mode`.

### Installed-mode and production notes

- **Native install:** worktree creation works from the installed wheel without
  a source checkout. Pick a project that is a Git repository (or a directory
  inside one). `ECO_WORKTREE_ROOT` is optional; set it to an absolute,
  writable path if the default sibling location is not appropriate for your
  backup or disk layout.
- **Harness-generated projects in installed mode:** the app-home
  `$ECO_HARNESS/output/` tree is not a Git repository by default. Worktree mode
  is therefore unavailable for those generated projects unless the project is
  placed inside a repository. Select a repository-backed workspace project, or
  initialise and commit a repository for that project first.
- **Production Docker install:** the release compose sets
  `ECO_WORKTREE_ROOT=/home/user/ecoos/worktrees`, inside the mounted
  `ECO_HOME`, so worktrees survive container recreation and updates. If you
  override it to a path outside that mount, add a matching host volume and a
  Git `safe.directory` entry for both the project and worktree roots.
- **Container identity (both Compose files):** the API container runs as the
  numeric host uid/gid (`ECO_HOST_UID`/`ECO_HOST_GID`), so worktree metadata
  written through bind mounts stays owned by the host user. `install.sh`
  derives those ids from `$SUDO_UID`/`$SUDO_GID` (when run under sudo) or from
  the owner of `$ECO_HOME`, and refuses uid 0; `install.ps1` writes
  `1000:1000` because Docker Desktop virtualises Windows file ownership.
  `/home/user` must be world-traversable for those uids to reach the
  `ECO_HOME` bind mount at `/home/user/ecoos`. `useradd` creates it `0700` on
  Debian, so the fix is applied at the source in `docker-image-factory`'s
  `Dockerfile.base` (`chmod 755 /home/user`), and each derived Dockerfile
  repeats it as defence in depth. This requires a coordinated release of the
  **base → toolchain → customer** images: a new compose against an older
  published customer image (which still hardcodes the uid-1000 drop) remains
  broken on non-1000 hosts. Re-running the installer pulls the new image via
  `docker compose pull`.
- **Docker worktree visibility:** worktree metadata records the *container*
  path. On the host, `git worktree list` may show those entries as
  **prunable**. The files are still on disk under the host worktree directory.
  Do not run `git worktree prune` on the host; automatic `git gc` can also
  prune entries older than `gc.worktreePruneExpire` (default three months).
  Set `git config gc.worktreePruneExpire never` if host-side metadata must be
  retained. For fully valid host entries, mount the host worktree directory at
  the identical absolute path inside the container and point
  `ECO_WORKTREE_ROOT` at that same path.

### Edge-case handling guide

| Symptom / situation | Cause | What to do |
|---|---|---|
| Toggle is disabled or request says “not inside a Git repository” | The selected project is not in a repository, or Docker exposes it through a path alias that Git cannot relate to the base repo. | Select the project through the repository mount (in dev Compose normally `/app/...`), or initialise/commit it as a repository. Do not rely on the old default-project fallback; it no longer exists. |
| Worktree is created but the project looks empty | This was the old `output/` bug. Current builds snapshot-copy ignored projects, including ignored projects with a force-added tracked file. | Update to a harness version containing this fix. Verify the reference strip path and check that `output/<project>` exists inside it. A snapshot worktree also carries the **snapshot** badge. |
| A non-ignored tracked project lacks `.env`, `.venv`, `node_modules`, or other ignored files | Worktree is a clean checkout of `HEAD`; ignored files are not part of Git. | Commit the required files, or provide a repository-specific bootstrap/setup step outside Worktree mode. An ignored project path is different: its whole current tree, including those files, is snapshotted. |
| Local edits to a tracked file are missing | Worktree starts at the last commit, not at the dirty working tree. This applies to non-ignored tracked projects. | Commit or otherwise publish the changes before enabling Worktree. An ignored project path is snapshotted from the current working tree, and the strip shows the **snapshot** badge. |
| Docker Compose is launched from a linked Git worktree and `git worktree add` fails | The checkout's `.git` is a file pointing at the main checkout's `.git/worktrees/...`, which is outside the normal `/app` mount. | Run the dev stack from the main checkout, or use `docker-compose.linked-worktree.yml` with `ECO_GIT_COMMON_DIR` set to the main checkout's absolute Git common directory. Host-side uvicorn is an alternative, but it loses the container toolchain contract. |
| Host `git worktree list` reports a container-created worktree as prunable | Metadata contains the container path, not the host path. | Inspect the files under the host worktree root; do not prune. Use the identical-path mount recipe above if you need host-valid metadata. |
| Worktree directory exists after a failed run | A previous attempt created the destination before failing. | The current code removes partial worktrees on seeding failure. For old leftovers, remove them with `git worktree remove --force <path>` from the base repository, or delete the directory and run `git worktree prune` in that repository. |
| Two sessions on the same project need isolation | Each session gets a separate worktree. | Enable Worktree for each new session; names include the session id and commit prefix. Do not reuse a worktree directory name. |
| Worktree root is not writable in Docker (`.git/worktrees/<name>: Permission denied`) | Container writes Git metadata with a uid different from the host repo owner — old dev images ran as root; customer images bake uid 1000, which mismatches hosts with another uid. | Both shipped Compose files now run as the host uid (`ECO_HOST_UID`/`ECO_HOST_GID`, written by the installers). Set the numeric ids in `.env` from `id -u`/`id -g`, then fix pre-existing root-owned dirs with `sudo chown -R $(id -u):$(id -g) .git/worktrees output traces <worktree-host-dir>` and retry. On Windows keep `1000:1000`. |
| Cannot create `output/` folders; adding a project fails with “Failed to fetch”; registry log says `.harness-registry.json is not writable` | Same uid mismatch: the old root-run api created `output/` and `traces/` as `root:root`, but the api now runs as `ECO_HOST_UID`. The registry save raises an unhandled 500, whose response bypasses CORS and reaches the browser as “Failed to fetch”. | Run `docker compose up -d` (the `volume-init` service checks and repairs every bind mount on each start), or `sudo chown -R $(id -u):$(id -g) output traces`. Then add the project through the **Output root** chip, not the Home chip; in the dev stack only `output/` (and the other explicit mounts) is host-backed. |
| A session completes but `traces/ses-<id>/` is missing and `metrics.json` reports `calls=0`, `trace_available=false`, or `observability_status=degraded` | The trace root is not writable by the API uid, so `write_call_trace()` cannot persist calls. The run itself continues by design. | Check `GET /health` for `observability_status` and the trace-root error, then run `docker compose up -d` to repair ownership (or fix `HARNESS_TRACES_DIR`). The lost calls are counted in `unobserved_calls`/`trace_write_failures`; a compact metadata-only journal is written next to the trace root as `ses-<id>-usage.jsonl` (or to `HARNESS_TRACE_FALLBACK_PATH`/temp when that path is unwritable). |

For a dev stack started from a linked worktree, the common-directory mount is:

```bash
MAIN_CHECKOUT=/path/to/main/Eco.AI
export ECO_GIT_COMMON_DIR="$(git -C "$MAIN_CHECKOUT" rev-parse \
  --path-format=absolute --git-common-dir)"
docker compose -f docker-compose.yml \
               -f docker-compose.linked-worktree.yml up --build
```

> **Dev Compose path-alias warning:** the dev compose mounts the same host
> `output/` directory both through `../..:/app` and at
> `/home/user/ecoos/workspace`. Git does not know those are the same directory.
> Prefer registering projects through the `/app/...` path. If a project is
> selected through the workspace alias, Worktree mode may correctly refuse it
> as “not in a Git repository” instead of creating a worktree for an unrelated
> base.
>
> **Do not create project folders directly under `/home/user/ecoos` in the dev
> stack.** That path is the image's `ECO_HOME`; only its `workspace/`,
> `framework/{devkit,runtime}/` and toolchain-binary subpaths are host bind
> mounts. A folder created beside them (for example `/home/user/ecoos/1122_Project`)
> lives in the container's writable layer and disappears when the container is
> recreated. Create projects under the host `output/` tree and pick them with
> the **Output root** chip, or under `/home/user/ecoos/workspace` (the same host
> directory).

## Workspace and per-agent limits

### How the working folder is chosen

The workspace (`project_dir`) is chosen per chat session:

- **Explicit project:** register a folder through the UI (project panel /
  folder browser). In installed mode this sets `ECO_PROJECT_DIR` (pre-seed
  it at install time with `--project-dir`); the user's project lives under it.
  Isolated session worktrees are separate and follow `ECO_WORKTREE_ROOT` (or
  the repository-sibling default) as described above.
- **Default (no project registered):** `_output_root()` —
  `HARNESS_OUTPUT_ROOT` (default `<repo>/output` on a dev checkout,
  `$ECO_HOME/output` installed) + `proj-<thread8>`. A fresh sub-directory
  is created for each WebSocket session/thread, so concurrent chats never
  share a tree.
- **Any folder on the API host:** the project picker browses the server's
  filesystem without an allowlist. Selecting a folder outside the built-in
  roots (`$HOME`, `HARNESS_OUTPUT_ROOT`, `HARNESS_ALLOWED_ROOTS`) shows a
  grant warning; confirming persists the path in `trusted_paths` in
  `<output_root>/.harness-registry.json`. Every session of that project can
  then use it as `project_dir` without restarting the API. Trust is sticky —
  removing the project from the panel does not revoke it. Filesystem roots
  and OS system trees (POSIX `/`, Windows drive roots and `C:\Windows`, etc.)
  are refused as project folders.
  In the dev Compose stack the monorepo is mounted at `/app`, so host folders
  under the `Eco.AI` tree are visible and selectable as `/app/...`; host
  folders outside the mounts need one bind mount (a container cannot see
  unmounted host paths). File listing (`/api/fs/browse?files=1`), attachments
  and file search stay bounded to allowed + trusted roots.
- **Worktree (isolated):** enable **Worktree** in the UI (or `--worktree` on
  the CLI). The harness creates a detached Git worktree outside the primary
  checkout — under `ECO_WORKTREE_ROOT` — and uses the matching project
  subdirectory as `project_dir`. An entirely untracked/ignored project (such
  as the dev `output/proj-*` tree) is snapshot-copied into the worktree;
  tracked projects start at `HEAD`. The primary checkout is never modified.
  The selected folder must be inside a Git repository; there is no fallback to
  an unrelated default project.

All file tools are **sandboxed to `project_dir`** for writes: the coder's
`write_file` / `build` / `runtime` can only touch `project_dir`, while
`read` / `glob` / `grep` / `read_file` / `list_dir` may also read the
read-only `marketplace_cache`. UI role/model/language selections and the
permission policy are persisted in `.eco-harness/workspace.yaml` (see
[Settings panel](#settings-panel)).

### Per-agent space limits (budgets)

Each role's limits come from `config/roles.yaml` →
`roles.<role>.budgets` and are applied identically to every sub-agent
(architect, coder, tester, reviewer):

| Budget | Effect |
| --- | --- |
| `per_query_tokens` | Sent as the model `max_tokens`; a context-window-aware clamp in `eco_harness/agent/pi_ai/providers/openai_completions.py` caps it so the system prompt fits (prevents HTTP 400). |
| `max_output_tokens` | Optional positive internal-agent role ceiling on completion tokens, including hidden reasoning and tool arguments. Applied even when a selected profile sets a larger `max_tokens`; the reviewer default is 8192 with `reasoning: high`, and it is forced to report at 75% of that cap (`HARNESS_REVIEWER_REPORT_AFTER_OUTPUT_TOKENS` overrides) so the verdict is delivered before the provider truncates it. Explicit model/effort selections remain authoritative. External CLIs retain their own token controls. |
| `per_query_usd` / `per_day_usd` | Cost ceilings for a single query / per day. |
| `max_iters` | Hard cap on the agent's tool-call loop iterations. |
| `max_wall_s` | Wall-clock timeout for the agent. |

Global guards: `HARNESS_MAX_HOPS` (default `8`) bounds orchestrator
handoffs. A positive `AGENT_MAX_ITERATIONS` replaces ALL role budgets on
CLI and websocket paths. The shipped environment leaves it empty so
`config/roles.yaml` supplies architect=40, coder=60, reviewer=30, tester=20.
An explicit shell/container override still wins; restart/recreate the service
after changing its environment. A **user-initiated** retry/checkpoint resume
starts a fresh `EcoAgent.run` iteration and wall budget. An **automatic**
orchestrator re-entry (review round, fix verification, escalation back to the
same role) carries the role's already-spent turns and wall time instead, so
`max_iters` / `max_wall_s` are cumulative for that logical role session and a
review loop cannot renew them by re-entering. That logical session gets at most
one iteration-budget grace turn and one wall-grace turn in total. File-tool
results are also
size-capped (`read` line ranges with a 32 KB whole-file short-circuit and a
200 KB cap / 2 KB per line, `bytes_seek` 32 KB default / 200 KB max,
`read_file` 256 KB, `grep` 100 matches, `glob` 500 entries) so a single call
can't blow the context budget.

Code-review seeds append bounded plan contracts/static criteria, observed public
header declarations, the build record, and source byte sizes without expanding
read permissions. Resumed fix rounds refresh build/sizes without repeating static
contracts. Commands and link flags remain quoted from the coder card because
`last-build.json` does not store them. Library handoff checks inspect archive
declarations only in artifact/link sections, not prose; source-path gates share
annotation-aware parsing and name the exact failed paths.

### Context window resolution

The model's context window is **not** a fixed harness constant. It is resolved
once per agent (`eco_harness/agent/pi_ai/context_window.py`) and every budget
decision reads that one value: history elision (40% of the window), full-history
compression (60%), the `max_tokens` clamp in the OpenAI-completions provider,
and the session context-load gauge.

Resolution order — **first match wins**:

| # | Source | Notes |
| --- | --- | --- |
| 1 | `HARNESS_CONTEXT_WINDOW` env var | Explicit operator override. Beats everything, including live provider data. |
| 2 | Local registry (`pi_ai/models.py`) | Instant, no network. Only consulted for a registered id. |
| 3 | **Live provider query** | `GET https://openrouter.ai/api/v1/models`, `context_length` per id. Cached on disk at `$ECO_HARNESS/data/model_context_windows.json` with a TTL (`HARNESS_CONTEXT_CACHE_TTL`, default 24 h). The stale cache is still used when the network is down. |
| 4 | `FALLBACK_CONTEXT_WINDOW` (262 144) | Only when the override is unset **and** neither the registry nor a live/stale provider answer is available. |

**`HARNESS_CONTEXT_WINDOW` should normally be unset.** Leave it unset and the
window tracks whatever the provider reports, so a model that gains or loses
context between releases is handled without a code change. Set it only when you
want a deliberate, fixed budget — for example to make runs reproducible, or to
cap a model whose reported window is far larger than the hardware behind it.

If you do set it, note that the failure modes are **not symmetric**:

- **Under-claiming is safe.** Setting `250000` on a 1M model just compresses
  earlier than necessary. You lose some history, not correctness.
- **Over-claiming is not.** Setting a value *larger* than the real window means
  elision and compression fire too late, and the `max_tokens` clamp stops
  biting in time — the request goes out oversized and the provider answers
  HTTP 400 "maximum context length exceeded".

  The harness therefore **warns at startup** when `HARNESS_CONTEXT_WINDOW`
  exceeds what the provider reports. It warns and still honours your value; it
  does not silently clamp it.

Related knobs:

| Variable | Default | Effect |
| --- | --- | --- |
| `HARNESS_CONTEXT_LOOKUP_NETWORK` | `1` | Set `0` to forbid the live provider query. The disk cache is still consulted. |
| `HARNESS_CONTEXT_CACHE_TTL` | `86400` | Seconds a cached provider answer stays fresh. |

Startup logs the resolved value **and its source**, because a wrong window is
otherwise invisible:

```
[INFO] Effective model context window: 1048576 tokens (source: provider, provider[deepseek/deepseek-v4.1-flash-1017])
```

### Reasoning effort resolution

The reasoning selector is **per model**, not one hard-coded ladder: DeepSeek
V4.1 speaks `low`, `high`, and `max`, hy3 tops out at `high`, and the OpenRouter
gateway accepts `minimal … max`. The same list drives the settings panel and
the value written into the request body — `pi_ai/reasoning_levels.py` resolves
it, `pi_ai/providers/simple_options.py` clamps onto it — so the two can no
longer disagree.

Resolution order — **first match wins**:

| # | Source | Notes |
| --- | --- | --- |
| 1 | `reasoning_efforts` on the model profile (Models tab / `workspace.yaml`) | Operator declaration, e.g. `reasoning_efforts: [low, high, max]`. Use it for an endpoint that publishes no vocabulary the harness can read (for example a local alias) or to override the catalogue. A pin outranks the live catalogue and the registry; pinning only `high, max` keeps `low` unavailable. |
| 2 | **Live provider query** | `GET <provider>/models`: OpenRouter's `reasoning.supported_efforts`, OpenCode Go's `capabilities.reasoning.effort`, or api.deepseek.com's top-level `effort.supported_levels`. Cached on disk at `$ECO_HARNESS/data/model_reasoning_levels.json` with a TTL (`HARNESS_REASONING_LEVELS_CACHE_TTL`, default 24 h); the stale cache is still used when the network is down. |
| 3 | Local registry (`pi_ai/models.py`) | The value the entry was verified with — the offline answer, and what an agent's request path reads (it never blocks on a fetch). |
| 4 | Dialect default | OpenRouter-style endpoints: `low, medium, high, xhigh, max` (the gateway maps what the model lacks). Plain OpenAI-compatible endpoints: `low, medium, high` until they say otherwise. |

Whatever the source, a configured level is **clamped onto** that list before it
is sent (`simple_options.clamp_effort`): ties clamp *up* (`xhigh` on a
`high`/`max` model becomes `max` — you asked for more reasoning, not less), and
a level the harness does not recognise clamps *down* to the lowest supported
one. The model factory logs the resolved vocabulary, and the role prompt's
`ROLE CONFIGURATION` block reports the effort actually sent (e.g.
`reasoning=max` for a configured `xhigh`):

```
[INFO] Reasoning efforts: low, high, max (source: registry, registry[deepseek/deepseek-v4.1-flash])
```

If the provider says the model **mandates** reasoning (`reasoning.mandatory`),
`minimal` is no longer offered for new selections; a configured `minimal`
stays visible as `minimal → <lowest>`. The profile's **Model requires
reasoning** checkbox (or `reasoning_mandatory: true` in `workspace.yaml`)
overrides the catalogue's answer; a configured `minimal` is then sent as the
model's lowest supported effort instead of `enabled: false`.

Related knobs:

| Variable | Default | Effect |
| --- | --- | --- |
| `HARNESS_REASONING_LEVELS_NETWORK` | `1` | Set `0` to forbid the live catalogue query. The disk cache is still consulted. |
| `HARNESS_REASONING_LEVELS_CACHE_TTL` | `86400` | Seconds a cached provider answer stays fresh. |

`GET /api/models/reasoning-levels?profile=<name>` (or `?id=<model-id>&provider=<p>`)
serves this resolution to the settings panel. When the Models tab is editing an
unsaved profile it adds `id`/`provider` to `profile`, so the response describes
the edited model while the profile's declaration is still applied client-side.

## Troubleshooting

### Install, launch, and usage

1. **`eco-harness` is not found after install**
   - Open a new terminal so the updated PATH is loaded.
   - Linux/macOS: add `~/.local/bin` to `PATH` if the installer reported it
     missing.
   - Windows: the shim is in your user PATH; open a new PowerShell/cmd window.
   - For a full health report, run `eco-harness doctor` (or the installed
     venv's Python:
     `"$HOME/ecoos/toolchain/eco-harness/venv/bin/python" -m eco_harness doctor`;
     Windows: `%USERPROFILE%\ecoos\toolchain\eco-harness\venv\Scripts\python.exe -m eco_harness doctor`).
   - If `eco-harness pipeline` prints `serve` usage or rejects the subcommand,
     the PATH shim is from a pre-CLI release; use the venv command instead or
     refresh the shims with the current installer/update.

2. **The UI starts but model calls fail or setup is incomplete**
   - Open `http://localhost:8000/setup` and add an OpenRouter key, or set
     `OPENROUTER_API_KEY` in `$ECO_HARNESS/.env` and restart.
   - Updates, RAG search, and local tools still work in degraded mode; model
     calls need a provider key.

3. **Port 8000 is already in use**
   - Bare `eco-harness` and legacy serve flags map to `serve`, so use
     `eco-harness serve --port 8080` (or legacy `eco-harness --port 8080`
     through the shim; source checkout: `python -m eco_harness serve --port 8080`),
     then open `http://localhost:8080`. If you also run the headless CLI
     against a custom port, pass `--url ws://127.0.0.1:8080/ws/chat` or set
     `ECO_HARNESS_WS`; the production default is
     `ws://127.0.0.1:8000/ws/chat`.

4. **No update notification / Install Update is missing**
   - Set `CHECK_UPDATES=true` in `$ECO_HARNESS/.env`, or use the
     **Harness updates** card at the top of **Settings** → **Check for
     Updates** (manual checks work without the flag).
   - Docker installs cannot self-update; run
     `docker compose -f ~/ecoos/toolchain/eco-harness/docker-compose.yml pull`
     then `... up -d`.

5. **Web search or fetch is missing**
   - Enable it in **Settings → Web**, save, and send a new message.
   - The Architect must use an internal backend. Web tools are Architect-only
     by default, and `web_search` / `fetch` must be enabled in
     **Settings → Access**.
   - DeepSeek search/fetch needs `DEEPSEEK_API_KEY`; OpenRouter uses the normal
     `OPENROUTER_API_KEY` / `OPENROUTER_URL`.

6. **Worktree toggle is disabled, or the worktree is empty**
   - The selected project must be inside a Git repository.
   - Ignored project paths are snapshot-copied; tracked projects start from
     `HEAD`, so commit local edits first.
   - Harness-generated projects under `$ECO_HARNESS/output` are not Git
     repositories by default. See [Worktree isolation](#worktree-isolation).

7. **An agent reports a permission/scope error**
   - With `ESCALATE_ON_PERMISSION_ERRORS=1`, use the **Allow once / Allow for
     session / Deny** card in chat.
   - Otherwise register the folder as a trusted project or adjust the role's
     matrix in **Settings → Access**.

8. **HTTP 404 "No endpoints found"**
   - The model profile's `provider_pin` must name a provider that serves that
     model. Remove the pin or set `OPENROUTER_ALLOW_FALLBACKS=true` to let
     OpenRouter route to another provider.

9. **HTTP 400 "maximum context length exceeded"**
   - Leave `HARNESS_CONTEXT_WINDOW` unset so the provider-reported window is
     used; if you set it, never claim more than the real model window. See
     [Context window resolution](#context-window-resolution).

10. **Headless CLI connection or artifact errors**
    - Exit 5 usually means the server is not running or the endpoint is wrong:
      check `eco-harness` / `http://localhost:8000/health`, then pass `--url`
      or set `ECO_HARNESS_WS` / `HARNESS_WS_URL` for a custom host/port.
    - Exit 6 from `artifacts collect` means an output/source path problem; for
      "no project path", pass `--project-dir` or the final `--summary-file`.

## For contributors

Build, release, CI, and internal architecture documentation lives in the
source repository:
[Eco.Toolchain/Eco.AI.Assembly1/README.md](https://github.com/peerf-eco/Eco.AI/blob/main/Eco.Toolchain/Eco.AI.Assembly1/README.md).
