# Smokejack

Smokejack is a small Python tool built on the OpenMinion 0.1 Python SDK. It has two commands.

- `smokejack doctor` runs a project's documented examples the way a new builder would, checks the
  results against facts (exit codes, output patterns, OpenMinion telemetry events), and, for every failing
  step, lets an OpenMinion agent investigate and write an issue draft.
- `smokejack gate` takes an MCP server command, lists its tools through OpenMinion's own MCP code, sorts
  every tool into allow / ask / deny, and patches `agents.json` with an OpenMinion permission policy.

It was written for the Cortensor Hackathon #5. The findings about OpenMinion's building blocks are in
[docs/building-blocks.md](docs/building-blocks.md) and [docs/what-we-learned.md](docs/what-we-learned.md).

Smokejack never posts to GitHub. It never writes provider keys anywhere: keys come from the environment only.

## Setup

Python 3.11 or newer.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"        # installs openminion>=0.1.4,<0.2 and pytest; 0.1.7 is the tested release
```

For `doctor` you need a checkout of the project to test and an `agents.json` that works for you
(provider and model set up, key read from an environment variable such as `OPENROUTER_API_KEY`). Smokejack copies
that file into a fresh temporary `OPENMINION_HOME` for every step, so the examples never touch your real home.

```bash
git clone https://github.com/openminion/openminion ~/src/openminion
export OPENROUTER_API_KEY=...                       # never printed, never written to a report
export SMOKEJACK_HOME_TEMPLATE=~/.openminion/agents.json
```

## `smokejack doctor`

```bash
smokejack doctor --target ~/src/openminion --yes
smokejack doctor --target ~/src/openminion --no-model                  # steps and assertions only
smokejack doctor --target ~/src/openminion --only tool_agent,delegation_handoff
smokejack doctor --target ~/src/openminion --diagnose delegation_handoff --yes   # diagnose this failed step
```

| Option | Meaning |
| --- | --- |
| `--target DIR` | Checkout whose examples run (default `.`). |
| `--checks FILE` | Check file (default `checks/openminion.toml`). |
| `--home-template FILE` | `agents.json` copied into each fresh home. Also read from `SMOKEJACK_HOME_TEMPLATE`. |
| `--out DIR` | Output directory (default `./smokejack-out/<timestamp>/`). |
| `--only IDS` | Comma-separated step ids. |
| `--no-model` | No diagnosis agent, so no model calls beyond the examples themselves. |
| `--diagnose IDS` | Diagnose only these failed steps, also ones the check file already explains. |
| `--depth fast\|agent` | `fast` (default): Smokejack reads the evidence, the model judges it. `agent`: the model drives the read tools itself (3 to 7 minutes per step). |
| `--keep-homes` | Keep the temporary homes (and the diagnosis home) for inspection. |
| `--yes` | Approve the issue-draft write without asking (CI, demos). Without it you are asked y/N. |
| `--diag-timeout S` | Seconds per diagnosis turn (default 420). |

Output in `--out`: `report.md`, `report.json` and `issues/*.md`. The exit code is 0 when every step passes and 1
otherwise.

Each failing step gets a triage label from the check file, with no model call:

- `known: #248`: every failed assertion is tied to a known upstream issue (link and status are in the report). These
  steps are not sent to the diagnosis agent.
- `model-dependent`: the step's outcome depends on what the model decides to do (for example whether it answers in JSON).
  Also no diagnosis.
- `fixed in 0.1.5: #248`: the step passes and an assertion that used to fail on an older release (tied to a known issue with
  `fixed_in`) now holds.
- `REGRESSION: #248 (fixed in 0.1.5)`: an assertion tied to an issue that the installed release should have fixed fails
  again. These go to the diagnosis agent.
- `unexplained`: nothing in the check file explains it. These go to the diagnosis agent.

### The check file

`checks/openminion.toml` lists the steps. Assertions read facts, not model text:

```toml
[[step]]
id = "tool_agent"
command = ["python", "examples/sdk/tool_agent.py"]
timeout = 300
hints = ["examples/sdk/tool_agent.py", "src/openminion/api/agent.py"]   # files the agent reads first

[[step.assert]]
kind = "exit_code"
equals = 0

[[step.assert]]
kind = "telemetry"                      # read from $OPENMINION_HOME/.openminion/telemetry/telemetry.db
event = "llm.call.completed"
where = [{ field = "purpose", op = "==", value = "entry" }, { field = "tool_schema_count", op = ">=", value = 1 }]

[[step.assert]]
kind = "telemetry"
event = "agent.turn.failed"
expect = "absent"
```

Two optional pieces tie a step to what is already known:

```toml
[[known]]                                # once per upstream issue
ref = "#248"
title = "@tool functions are hidden from the model (profile_inactive)"
url = "https://github.com/openminion/openminion/issues/248"
status = "closed, fixed by PR 250"
fixed_in = "0.1.5"                       # first release without the problem; enables "fixed in" and "REGRESSION"

[[step.assert]]
kind = "telemetry"
# ...
known = "#248"                           # if this assertion fails, say "known: #248"
```

A step can also set `config = { "runtime.chat_turn_timeout_seconds" = 240 }` (dotted keys written into the step's
fresh `agents.json`) and `model_dependent = "reason"`.

Assertion kinds: `exit_code` (`equals`), `stdout` / `stderr` / `output` (`matches`, `not_matches` regexes) and
`telemetry` (`event`, `where` conditions with `== != >= <= > < in contains matches`, `expect = "present" | "absent"`,
`min_count`, optional `session_prefix`). Telemetry is read with a read-only SQLite connection, limited to the time
window of the step. `python` in a command means the interpreter running Smokejack, and console scripts such as
`openminion` come from the same environment.

The shipped file covers: `openminion doctor --check-turn`, the starter quickstart, and the SDK examples
`tool_agent`, `structured_output`, `sessions`, `delegation` (handoff and subagent) and `error_handling`
(normal, and with an invalid provider key).

### `smokejack compare`

```bash
smokejack compare smokejack-out/live-phase2/report.json smokejack-out/live-015/report.json --out compare.md
```

Prints a before/after table of two `report.json` files: step, old status, new status, linked issue and a note
(`fixed in 0.1.5`, `regression`, `still failing, known upstream`, `old problem fixed, now fails for another reason`, ...).

### The diagnosis agent

Smokejack's own agent is built with the SDK, which is also a test of it:

- one shared `APIRuntime` for all diagnoses, and `Agent(runtime=rt, tools=[...], output_type=Diagnosis)`;
- read-only `@tool` functions: `step_evidence`, `read_source` (confined to the target repo, no secret files),
  `grep_source`, `search_upstream` (GitHub public search API for issues **and** pull requests, no token, cached on disk,
  stops when the rate limit is hit);
- one dangerous tool, `save_issue_draft`, which only runs after a human says yes;
- two depths. In `fast` mode (the default) Smokejack reads the hinted source files, the telemetry facts and an
  upstream search in plain code, then one structured turn turns that into a `Diagnosis`; the draft turn follows. This
  takes roughly 50 to 100 seconds per step on `xiaomi/mimo-v2.6-flash`. In `agent` mode the model calls the read tools itself.
  That is closer to what an agent would do, and 3 to 7 minutes per step on the same model, because every tool call is a
  model call and OpenMinion adds hidden ones (see [docs/what-we-learned.md](docs/what-we-learned.md));
- `Diagnosis` is a pydantic model (`summary`, `suspected_root_cause`, `file_refs`, `is_known_upstream`, `upstream_refs`,
  `confidence`, `suggested_fix`). OpenMinion does not send the schema to the model, so the instructions spell out the
  JSON shape.

Four workarounds are applied at runtime and written to the report under "Diagnosis agent".
The exposure workaround (1) is **probed first** and only applied when needed; the others are cheap and always on.
Smokejack runs on 0.1.4 to 0.1.7. Each workaround is probed first and the native path is used when the installed
release has fixed the problem (0.1.5 for #248, 0.1.6 for #269 and #270):

1. **Tool exposure (#248).** On 0.1.4 a `@tool` function is registered but hidden from the model (`profile_inactive`).
   Smokejack registers the tools the way `Agent` does (including the exposure profiles that 0.1.5 attaches to each tool
   family), asks the exposure service whether they are visible, and only if they are hidden registers one default-active
   `ToolExposureProfile`. The report says `native` (nothing needed) or `exposure_profile` (workaround used), with the
   reason codes seen before. Live: `exposure_profile` on 0.1.4, `native` on 0.1.5.
2. **Tools return dicts (#249).** A `str` return value was dropped by 0.1.4. #249 is closed in 0.1.5; Smokejack still
   returns dicts, which work on both, and we did not re-test `str` returns.
3. **No-tool turns (`Agent(tools=[])`, #269).** On 0.1.4 and 0.1.5 an empty tool list gives the model every built-in
   tool, and the runtime rejects an explicit empty allowlist. Fixed in 0.1.6: `tools=[]` means no tools. Smokejack checks
   whether `Agent(tools=[])` puts `allowed_tools=[]` in the payload. If it does, it uses `tools=[]`; if not, it passes one
   inert tool that is hidden from the model.
4. **Policy risk for late tools.** Tools added by `Agent` after the runtime is built have no risk spec, so the policy
   treats `READ_ONLY` tools as "write" and asks to confirm them. Smokejack registers the spec that
   `derive_tool_risk_spec` would have produced.

Approvals (#270): on 0.1.4 and 0.1.5 an action-policy confirmation comes back as reply text ("Policy confirmation
required ... Reply exactly yes or allow_once") and `approval_callback` is never called. Since 0.1.6 the callback is called.
Smokejack always passes an `approval_callback`. If the reply still contains a confirmation prompt, it reads the prompt,
asks you y/N (or auto-approves with `--yes`), and answers `allow_once` or `deny` in the same session. The report counts
how many approvals came through each route (0.1.7 run: 1 through the callback, 0 as text).

Tool results: a tool that returns a dict with a `status` key is read by the runtime as the tool outcome, and any value
other than `ok`, `success` or `running` is reported as a failure even though the function ran. Smokejack's tools return
`{"ok": ...}` instead.
An exact-name `ask` rule for `save_issue_draft` is added to the diagnosis agent's own temporary `agents.json`. In the same
file Smokejack turns off memory, fact extraction, reflection and missions, which add model calls that a read-only
investigation does not need.

Everything written to reports and issue drafts goes through a redactor: API keys and bearer tokens, the values of
environment variables with `KEY`, `TOKEN`, `SECRET` or `PASSWORD` in the name, your home directory (`~`), the target
checkout (`<repo>`), temporary homes, host names, IP addresses and e-mail addresses.

### Example

Trimmed from a real run against OpenMinion 0.1.7 (`xiaomi/mimo-v2.6-flash` through OpenRouter, 9 steps, about 12 minutes
including one diagnosis, `--yes`). The 0.1.4 run (an earlier revision of the check file) gave 2 passed, 7 failed; 0.1.5
gave 6 passed, 3 failed.

```text
6 passed (3 with a fix confirmed), 3 failed (2 model-dependent), 0 could not run

| Step | Status | Exit | Time | Triage | Failed assertions |
| `doctor_check_turn`      | PASS | 0 | 28.8s  | -                                  | - |
| `quickstart`             | PASS | 0 | 91.1s  | fixed in 0.1.5: #248               | - |
| `tool_agent`             | PASS | 0 | 78.0s  | fixed in 0.1.5: #248               | - |
| `structured_output`      | FAIL | 2 | 83.8s  | model-dependent                    | exit code == 0; stdout matches /"decision":\s*"/ ... |
| `sessions`               | PASS | 0 | 310.1s | -                                  | - |
| `delegation_handoff`     | FAIL | 0 | 42.8s  | unexplained (fixed in 0.1.5: #257) | ... tool.execution.completed where tool_name == 'transfer_to_researcher' ... |
| `delegation_subagent`    | PASS | 0 | 41.9s  | -                                  | - |
| `error_handling`         | FAIL | 2 | 33.0s  | model-dependent                    | exit code == 0; stdout matches /"answer":\s*"/ ... |
| `error_handling_bad_key` | PASS | 1 | 6.1s   | fixed in 0.1.5: #251               | - |
```

`smokejack compare` on the 0.1.4 and 0.1.5 reports:

```text
| Step | Old | New | Issue | Note |
| `quickstart`             | FAIL | PASS | #248 | fixed in 0.1.5 |
| `tool_agent`             | FAIL | PASS | #248 | fixed in 0.1.5 |
| `structured_output`      | FAIL | FAIL | -    | still failing, depends on the model |
| `sessions`               | FAIL | PASS | #260 | fixed |
| `delegation_handoff`     | FAIL | FAIL | #257 | old problem fixed, now fails for another reason |
| `error_handling`         | FAIL | FAIL | -    | still failing, depends on the model |
| `error_handling_bad_key` | FAIL | PASS | #251 | fixed in 0.1.5 |
```

Comparing 0.1.5 with 0.1.7 gives the same pass/fail result for all nine steps (6 passed, 3 failed both times).

OpenMinion issues this project reported, and their status:

| Issue | What | Status |
| --- | --- | --- |
| #248 | `@tool` hidden from the model | fixed in 0.1.5 |
| #251 | provider failure returned as success | fixed in 0.1.5 |
| #257 | handoff tools hidden | fixed in 0.1.5 |
| #260 | `TurnTimeoutError` not exported | fixed in 0.1.5 |
| #269 | `Agent(tools=[])` gives the model every tool | fixed in 0.1.6 |
| #270 | `approval_callback` not called for confirmations | fixed in 0.1.6 |
| N3 (being filed) | handoff `transfer_to_*` stops at "Risk: financial" | seen on 0.1.5; not seen on 0.1.7, see below |

The `delegation_handoff` step is the one that keeps failing. On 0.1.4 the handoff tool was hidden (#257). On 0.1.5 it is
exposed, but in 3 of 4 runs the call then stopped at a policy confirmation ("Risk: financial ... Reply exactly yes or
allow_once"). We think the risk label comes from `PolicyCtl._infer_risk` guessing from substrings of the tool name (N3).
On 0.1.7 the one run we made ended differently: the model never called the tool and answered that no plan was attached.
That does not show N3 is fixed, only that this run did not reach it.

The whole run is not expected to be green: `model-dependent` steps change from run to run, and timings on a hosted
model vary a lot (`sessions` took 53 s on 0.1.5 and 310 s on 0.1.7).

## `smokejack gate`

```bash
smokejack gate --dry-run -- python fixtures/mcp/tiny_server.py
smokejack gate --trust --yes --config ~/.openminion/agents.json -- python fixtures/mcp/tiny_server.py
```

1. Smokejack asks before starting the server: a stdio MCP server is code that runs on your machine, and OpenMinion
   refuses to start an untrusted one. `--trust` skips the question.
2. Tools are listed with `MCPFleetManager.discover_tools()`. No model is called.
3. Each tool gets `allow`, `ask` or `deny` and a one-line reason. The decision uses OpenMinion's own posture
   (annotations such as `readOnlyHint`) **and** Smokejack heuristics on the tool name, description and input schema
   (command execution, file writes and deletes, network, secrets, payments). The output shows where the two disagree,
   for example an un-annotated `exec_task` that OpenMinion treats as an ordinary write tool.
4. The patch for `agents.json` has three parts: exact-name `action_policy.rules` (`mcp.<server>.<tool>` with `auto`,
   `ask`, `block`), a `runtime.mcp_servers[]` entry with `approval` and `tool_risk_overrides`, and
   `agents.<id>.mcp_exposure.exclude_tools` for denied tools. If the agent has its own `action_policy`, the rules go
   there, because that one wins over the top-level one. `policy.yaml` is not touched: agent turns ignore it.
5. You see a diff and must approve (`--yes` approves for scripts). The old file is backed up as
   `agents.json.bak-<timestamp>` and the new one is reloaded through OpenMinion's own config parser to confirm the rules
   parse. If that check fails, the backup is restored.

Other options: `--override TOOL=allow|ask|deny` (repeatable), `--name`, `--agent`, `--json`, and `--review`, which
asks an OpenMinion agent (one model call, structured output) to second-guess only the ambiguous tools. The review is
advisory unless you add `--apply-review`.

Note that the patch sets `trusted: true` for the server. Annotations like `readOnlyHint` come from the server itself, so
Smokejack lets a tool name that says "shell" override an annotation that says "read only".

### Example

Output of `smokejack gate --dry-run -- python fixtures/mcp/tiny_server.py` (the diff of the `agents.json` patch follows it):

```text
Server 'tiny_server': 5 tools

tool        smokejack  openminion
----------  ---------  -------------------------  ------------------
read_file   ALLOW      READ_ONLY/low
write_file  ASK        WRITE_SAFE/medium
run_shell   DENY       POWER_USER/high+dangerous  differs (stricter)
fetch_url   ASK        WRITE_SAFE/medium
exec_task   DENY       WRITE_SAFE/medium          differs (stricter)

- read_file: Allow: read verb in the name, no write, exec, network or secret signal. The server marks it readOnlyHint.
- write_file: Ask: changes files or state at a path argument.
- run_shell: Denied: runs commands or code; allow it explicitly with --override if you need it.
- fetch_url: Ask: reaches outside the machine (annotation openWorldHint).
- exec_task: Denied: runs commands or code; allow it explicitly with --override if you need it.

Where Smokejack and OpenMinion's own posture disagree:
- run_shell: OpenMinion would ask (POWER_USER, risk high); Smokejack says deny.
- exec_task: OpenMinion would ask (WRITE_SAFE, risk medium); Smokejack says deny.
```

## Tests

```bash
pytest
```

The suite runs offline: no network and no model. It uses a fixture database for telemetry assertions, a real stdlib MCP
server (`fixtures/mcp/tiny_server.py`) for discovery and classification, OpenMinion's own parser for the policy parse-back, a
fake GitHub fetcher for the upstream search, and a fake `Agent` for the diagnosis flow.

## Credits

- [OpenMinion](https://github.com/openminion/openminion) (Apache-2.0): the SDK that both commands are built on, and
  the project whose examples `doctor` checks.
- [Pydantic](https://github.com/pydantic/pydantic) (MIT), used for the `Diagnosis` model.
- [Hatch](https://github.com/pypa/hatch) (MIT) for packaging, [pytest](https://github.com/pytest-dev/pytest) (MIT) for tests.
- The issue drafts follow the structure of OpenMinion issue #236.

## License

MIT, see [LICENSE](LICENSE).
