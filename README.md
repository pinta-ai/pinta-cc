# pinta-cc — Generic OTLP forwarder for Claude Code hook events

Masking is done by the Pinta manager. If you point the OTLP endpoint somewhere else without the manager, the original text is sent as-is.

Converts Claude Code hook events into OTLP/HTTP spans and forwards them to any OpenTelemetry-compatible collector. No Pinta CLI dependency. No identity check at plugin time. Vendor-neutral.

## Features

- **OTLP transport**: converts 12 hook event types into OTLP/HTTP `resourceSpans` and sends them via `POST {endpoint}/traces`
- **Bronze flattening**: every top-level field of a hook event is flattened into `cc.<key>` span attributes
- **ULID per-turn traceId**: `UserPromptSubmit` starts a new ULID-based trace; all subsequent hooks in the same turn share it
- **Retry queue**: DENY and transport-failure spans are persisted to `.plugin-data/failed-spans.jsonl` (cap 1000) and flushed by a later eligible telemetry hook
- **Vendor-neutral**: any OTel-compatible collector works. Pinta Manager auto-configures the endpoint and token
- **Identity at relay**: `member.identity.*` attributes are no longer attached at plugin time. Pinta Manager (or your own pipeline) attaches identity at the forwarding layer
- **Optional guard enforcement**: denies tool input at `PreToolUse` and `PermissionRequest`; masks or withholds denied output at `PostToolUse` (session keeps going, the model gets the policy message). `PostToolBatch` results are evaluated and recorded but never block: a batch block ends the user's turn in Claude Code

## Channels

| Channel | Install path | Auto-update |
|---------|-------------|-------------|
| **Pinta Manager v0.2+** | Manager installs and configures automatically | Yes — on manager reconcile |
| **Marketplace `pinta-cc@pinta-ai`** | `/plugin marketplace add pinta-ai/pinta-cc` then `/plugin install pinta-cc@pinta-ai` | Yes — on Claude Code startup |

Prerelease tags publish to npm `next` (Skax prereleases to `skax`,
`*-hold.*` to isolated `high-risk`); stable tags publish to `latest`.
Stage-only changes must stay on a separate release branch:
Marketplace users automatically consume `main`. A package dist-tag does not
change an installed Manager's selected catalog or update its adaptor.

Manager catalog resolution prefers eligible stable releases over prereleases.
This prerelease therefore does not replace the stable adaptor automatically,
even when its manifest is available in a separate catalog branch. Production
selection rules and active device settings are not changed for this release.

The bundled Acorn parser's required MIT notice is included in `LICENSE-ACORN`.

From a source checkout, `npm run smoke:credentials` exercises the built CJS and ESM hook entrypoints via
stdin, using isolated homes and a loopback collector/ALLOW fixture. It verifies
Fetch mode options, genuine/unknown candidates and value-free producer match
provenance without executing the supplied JavaScript. An optional argument to
`scripts/smoke-credentials.mjs` selects an unpacked published `dist` directory.

## Installation

### Pinta Manager (recommended for enterprise)

Pinta Manager v0.2+ handles installation and configuration automatically. No manual steps required.

### Marketplace

```bash
/plugin marketplace add pinta-ai/pinta-cc
/plugin install pinta-cc@pinta-ai
```

After installation, Claude Code automatically pulls new versions from the marketplace on every startup.

### Direct from GitHub

```bash
claude plugin install github:pinta-ai/pinta-cc
```

### Local development

```bash
git clone https://github.com/pinta-ai/pinta-cc.git
cd pinta-cc
npm install && npm run build
claude --plugin-dir .
```

## Configuration

### userConfig (Claude Code plugin settings)

| Setting | Description | Required |
|---------|-------------|----------|
| `endpoint` | OTLP/HTTP traces endpoint. Pinta Manager auto-fills. OSS: any OTel collector URL | Yes |
| `api_key` | Token sent as `x-pinta-relay-token` header. Pinta Manager auto-fills | Conditional |

### Pinta Manager scenario

Pinta Manager v0.2+ injects `CLAUDE_PLUGIN_OPTION_ENDPOINT` and `CLAUDE_PLUGIN_OPTION_API_KEY` automatically via Claude Code's `settings.json`. No manual configuration needed.

### OSS / direct scenario

Set `endpoint` to your OTLP collector URL (e.g. `http://localhost:4318`) and `api_key` to whatever token your collector expects. The token is sent as `x-pinta-relay-token`.

For collectors that need a different auth header, set `OTEL_EXPORTER_OTLP_HEADERS` directly in your environment — this overrides the `api_key` userConfig:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=https://collector.example.com
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer <token>"
```

### OTel env var precedence

The plugin reads OTel env vars directly. `CLAUDE_PLUGIN_OPTION_*` env vars (set by Claude Code from userConfig) are bridged to their `OTEL_EXPORTER_OTLP_*` equivalents **only when the OTel var is not already set**. Explicit `OTEL_EXPORTER_OTLP_*` always win.

| Plugin userConfig | Bridged to |
|------------------|-|
| `CLAUDE_PLUGIN_OPTION_ENDPOINT` | `OTEL_EXPORTER_OTLP_ENDPOINT` |
| `CLAUDE_PLUGIN_OPTION_API_KEY` | `OTEL_EXPORTER_OTLP_HEADERS=x-pinta-relay-token=<key>` |

## Opt-in pre-tool high-risk protection

The `high-risk` prerelease adds `PINTA_GUARD_FAILURE_MODE=hold` to
**PreToolUse only**. Configure `PINTA_GUARD_ENDPOINT` and the compatible
Manager `hold-v1` implementation first. Set `PINTA_GUARD_REQUIRED_RULES` to
the comma-separated list returned by the organization's protected-read
profile API, including its generated rule name. Without an explicit list,
the required names are `deny_credentials,deny_create_system_path`; those
baseline rules alone do not prohibit credential-file reads.

An unavailable, disabled, stale, unsupported or failed inspection yields the
native `permissionDecision: "deny"` response, with an inspection-unavailable
message and **no matched policy rule**. An older Manager without `hold-v1`
also holds. A valid policy assessment preserves ALLOW/REVIEW/DENY; REVIEW
is not redefined. Normal installations remain fail-open.

Saving a backend profile or installing this package does not activate the
setting, prove the device received its rules, or prove host enforcement.
Validate the actual host's response and model-facing tool result with a
non-secret fixture. Post-tool inspection cannot undo an executed read.
For recovery, restore the required rules and Manager connection, then retry.
Turning off the opt-in setting returns to ordinary fail-open behavior; it
must not be described as restored high-risk protection. The host can still
ignore or remove hooks, and this is not an OS sandbox.

## Tool-output guard and recovery

When `PINTA_GUARD_ENDPOINT` is configured, `PostToolUse` and
`PostToolUseFailure` events are evaluated through the same guard as `PreToolUse`.
The adapter first builds the normal redaction-aware OTLP span, including native
`tool_response` or the failure's `error`, and sends
that original payload to the guard. It attaches the verdict to the same span
before delivery or local deferral, preserving its `traceId`, `spanId`, input and output evidence.
Every non-null after-tool verdict adds `pinta.guard.target = "tool_output"`:
denial concerns the output, not whether the completed tool executed.

Roll out telemetry-reader support for output-target verdicts before activating
this adapter in managed installations. Older readers can interpret every guard
denial as a prevented tool call rather than a completed tool with denied output.
The target is retained as original extension metadata.

**Each tool result is judged once.** A successful result is judged at
`PostToolUse` and a failed one at `PostToolUseFailure`. Native Claude Code
ignores a parsed hook decision on `PostToolUseFailure` (measured on 2.1.267),
so a failed result's verdict is recorded but never answered: the next model
request still receives that error. Its `error` is the same text the batch
carries for that call (measured on 2.1.296).

`PostToolBatch` runs before the next model call and carries the model-facing
results of every call, with no flag telling a failed call from a successful
one. Its `decision: "block"` is a run stop, not a reason the model reads (see
below), so it has not been answered since 1.11.2, and since 1.11.6-rc.5 it is
not sent to the guard either: every result in it was already judged per tool,
and judging it again counted one detection twice.

The plugin still registers `PostToolBatch` and records it as a span.
Managed/direct installations must also register this hook, and the Manager must
mask `cc.tool_calls[].tool_response` as **output** before storage, not
interpret the batch's tool inputs as new commands.
inputs as new commands.

### What the model receives on an output `DENY`

On an output `DENY`, the hook exits successfully and emits exactly one JSON
object before best-effort local persistence. **The session is not stopped.**
The tool already ran, so instead of ending the run the hook replaces the
denied result and tells the model what happened, using the policy's own
message (the manager's `userMessage`, with its `evaluationId` when the manager
sends one) plus a fixed recovery hint. The denied content itself is never
delivered unmasked. Two outcomes exist, chosen by the manager:

**Mask** — the manager (0.1.16+) answered `outputAction: "mask"` with the
detected values (`redactions`), because every signal the matched rule read
carried a concrete value (a credential, a phone number, ...). The model gets
the original output with only those values replaced by
`[REDACTED:<category>]`, through Claude Code's
[`updatedToolOutput`](https://code.claude.com/docs/en/hooks#json-output)
replacement channel, and the notice + guidance as `additionalContext`. No
`decision` is set, so the turn simply continues.

> **Measured host limitation (1.11.1).** Claude Code 2.1.286 and 2.1.296 were
> observed to ignore `hookSpecificOutput.updatedToolOutput` for built-in tools
> (Read, Bash): the `additionalContext` reached the model but the original,
> unmasked result did too, in both interactive and `claude -p` sessions and with
> the field at either level. Until Claude Code applies the replacement, a mask
> DENY therefore means *notice + original output*. The Claude Code-specific
> guidance accounts for that: it names the finding, tells the model to treat
> the values as sensitive (do not repeat, store or send them) and to continue
> without them, instead of claiming a replacement the host may not have made.
> The `updatedToolOutput` field is still emitted so a fixed host picks it up
> without an adaptor change.

```json
{"hookSpecificOutput":{"hookEventName":"PostToolUse","updatedToolOutput":"<output with [REDACTED:CREDENTIAL]>","additionalContext":"<policy userMessage> (evaluation <id>)\nPinta flagged 1 credential or personal-data value(s) in this output. If the host did not replace the output and you still see them, treat them as sensitive: do not repeat, store or send them anywhere, and continue the task without them. ..."}}
```

**Withhold** — everything else: an older manager (< 0.1.16, no
`outputAction`), an explicit `outputAction: "withhold"` (the rule fired on a
value-less signal such as prompt injection, or a package deny), or a mask whose
values do not occur in the returned text. The result is replaced by a single
withheld line and the notice is put in front of the model as the block reason:

```json
{"decision":"block","reason":"<policy userMessage> (evaluation <id>)","hookSpecificOutput":{"hookEventName":"PostToolUse","updatedToolOutput":"[Pinta withheld this tool output — <policy userMessage> (evaluation <id>)]","additionalContext":"Pinta withheld this tool output because its content matched a blocking policy that cannot be masked. The tool already ran; do not retry it to bypass the block ..."}}
```

When the manager sends no `userMessage` the notice is
`Pinta blocked this tool output under your organization's security policy.`.
The notice never quotes the tool output: manager 0.1.16+ stops copying matched
text into `userMessage` for output inspections, and the detected values travel
only in the synchronous loopback response — they are never written to the span,
the retry queue or stderr.

`PostToolBatch` has no replacement channel, and its `decision: "block"` does
not merely feed the model a reason — Claude Code ends the whole turn
(`PostToolBatch hook stopped continuation`, measured on 2.1.286 and 2.1.296)
and the user has to prompt again. Every prompt-injection false positive would
pay that cost, so since 1.11.2 **a batch never produces a native response**,
and since 1.11.6-rc.5 it is not judged at all: its results were already judged
at `PostToolUse` or `PostToolUseFailure`. The turn continues with the per-tool
notice and guidance the model already received. Containment of a denied output
on Claude Code therefore rests on the `PostToolUse` response and on the
`PreToolUse` guard catching whatever the model attempts next; it is not a turn
stop. A denied *failed* result cannot be replaced or withheld: Claude Code
ignores the hook's answer on `PostToolUseFailure`, so only the evidence is kept.

**Host requirements.** `updatedToolOutput` requires **Claude Code ≥ 2.1.265**,
works for **built-in tools only** (MCP tool results are not replaced; for those
the withhold `decision: "block"` and the mask `additionalContext` still reach
the model, but the original MCP result is not altered — the mcp-logger adaptor
covers that path), and is capped at **10,000 characters**. A masked output
longer than that is cut at 9,900 characters and ends with
` …[truncated by Pinta: <n> more characters]`, so the model sees that it holds a
partial result rather than a silently shortened one. On an older Claude Code
the `hookSpecificOutput` fields are ignored; the withhold `decision: "block"`
still applies, while a mask response then leaves the original output in place.
The model-facing text is recovered from the native `tool_response` shape:
Bash `stdout` + `stderr`, Read `file.content`, `content[].text` blocks joined
with newlines, a plain string, or the JSON of anything else.

**Decided DENYs never wait for collector network IO.** `PreToolUse`,
`PermissionRequest`, `PostToolUse` and `PostToolUseFailure` write their native
response (none for a failed result), attach the guard metadata,
persist the original redacted span using the existing `DiskRetryQueue`, and
return without flushing or sending telemetry. Printing JSON first is not
sufficient: a host timeout while waiting for a collector can invalidate that
decision. The queued evidence retains the original input/output and span IDs,
not replacement warning text.

When telemetry is configured, evidence persists locally in
`${CLAUDE_PLUGIN_DATA}/failed-spans.jsonl` (default:
`${CLAUDE_PLUGIN_ROOT}/.plugin-data/failed-spans.jsonl`).
**Backend visibility is delayed** until a later eligible telemetry hook
successfully flushes the queue, including a hook in a new session. No queue is
created or appended to in guard-only/telemetry-disabled mode. Local persistence
uses the existing redaction, payload-size and 1000-entry retention limits.
Queue write failures, oversized drops and oldest-entry eviction are diagnosed
on stderr; they do not suppress the response or trigger a network fallback.

**What an output denial does not do.** The tool already ran: the hook does not
undo its effects. It replaces what the model receives for that result; it does
not rewrite earlier transcript content, clear context, or lock the session.
The guidance text asks the model to tell the user what was masked or withheld,
not to retry the tool to get around the block, and to have the user report the
`evaluationId` when the detection looks wrong.

`ALLOW`, `REVIEW`, inactive guarding and existing guard fail-open paths emit
nothing. `PermissionRequest` now evaluates the original permission span
and emits `hookSpecificOutput.decision = {behavior: "deny", message: ...}` on
DENY. Other decisions emit nothing: they do not automatically approve a
native permission request. `PermissionDenied`, session, lifecycle and internal
events keep their existing observation behavior, as does the `PreToolUse`
permission-denial response.

Enforcement requires synchronous hooks and a Claude Code host honoring the
documented `PostToolUse` decision/`updatedToolOutput` contract. The hook must finish within its host
timeout: Claude Code [discards timed-out hook output](https://code.claude.com/docs/en/hooks#timeouts).
Guard evaluation and local storage must still fit that deadline; removing
collector IO from decided DENYs does not make those operations instantaneous.
The native batch and permission contracts were verified with Claude Code
2.1.267 using an isolated HOME, a loopback-only provider, and harmless
read/failed-command fixtures. This is not a minimum-version claim or proof
of live policy reachability; that additionally requires the corresponding
Manager projection, registration and enabled policy.

## Span attribute conventions

### Resource attributes

| Attribute | Value |
|-----------|-------|
| `service.name` | `"claude-code"` |
| `service.version` | Claude Code CLI version |
| `telemetry.sdk.name` | `"pinta-cc"` |
| `telemetry.sdk.version` | Plugin version |
| `process.pid` | Hook process PID |
| `process.owner` | OS username |
| `host.name` | Machine hostname |
| `host.arch` | CPU architecture |

Note: `member.identity.*` attributes are **not** attached at plugin time (moved to relay layer).

#### Claude Code version discovery

`service.version` is the **Claude Code product version**, not the Pinta plugin
version. The hook prefers `CLAUDE_CODE_EXECPATH`, resolves symlinks, and reads
Claude's npm package metadata when available. For native installations it runs
that executable with `--version` (no shell, 2-second timeout, bounded output) and
accepts only output identifying Claude Code. Without `CLAUDE_CODE_EXECPATH`, it
searches absolute PATH entries, then `~/.local/bin/claude`. An invalid explicit
path never silently selects a different installed CLI.

Native probe results are cached in `claude-version.json` under
`CLAUDE_PLUGIN_DATA` (default: `${CLAUDE_PLUGIN_ROOT}/.plugin-data`), shared by
separate hook processes. The cache holds at most eight executables and
invalidates on resolved path or file metadata changes. Successful results
expire after 24 hours; failed probes retry after 30 seconds. A cache write
failure does not discard a discovered version.

If discovery fails, the hook sends `unknown` and writes a `[pinta-cc] CLI version:`
diagnostic to stderr without copying child output. Audit Log displays this as
an empty Version, rather than presenting a fabricated version. Check the hook's
executable path and cache directory permissions when troubleshooting. Old
records with missing versions are not backfilled. Version probes are skipped
when telemetry is disabled.

### Span attributes

| Attribute | Value |
|-----------|-------|
| `ingest.type` | `"cc"` (discriminator for aware-backend parser) |
| `cc.hook` | Hook event name (e.g. `PreToolUse`) |
| `cc.model` | Exact host-reported scalar model ID, when attributable |
| `cc.model_source` | Host provenance or adapter evidence (see below) |
| `cc.<key>` | All other top-level hook event fields (Bronze flattening) |

### Model attribution and its limits

An explicit hook `model` takes precedence: a string or a descriptor's `id`
(or `name` when no `id` field exists), not stringified JSON. The source preserves
the host's supplied `model_source` or defaults to `hook.model`.
In particular, a SessionStart model is a host-selected model,
**not proof of the routed response model**, and it is not cached for later
tool calls.

JSON-stringified objects/arrays (including `[object Object]`) are not IDs.
Provider and requested/response fields remain unchanged. If a transcript
replaces an unusable model, `model_source` describes that transcript evidence;
a previous host source is retained as `cc.model_original_source`.

For tool hooks without a usable model, the adapter reads the supplied
`transcript_path` and uses `message.model` only from an `assistant` record whose
`message.content` contains the exact `tool_use` ID from `tool_use_id`.
`cc.model_source=transcript.assistant.message` identifies this evidence.
The record's `sessionId` must match, its timestamp must not be in the future
relative to the hook (or processing time if no hook timestamp is supplied),
and its subagent identity must match. The agent is identified by `agent_id` or
a session-bound `<session_id>/subagents/agent-<id>.jsonl` path, never by agent
name. Sidechain/child records cannot supply a parent tool's model.

PreToolUse, PostToolUse, PostToolUseFailure and permission hooks can use this
lookup when they carry `tool_use_id`. Stop/lifecycle hooks without an explicit
model, missing or not-yet-flushed assistant records, unsupported transcript
formats, ambiguous/conflicting IDs, and records outside the read window remain
model-less. There is no "latest assistant" fallback, no session-wide
carry-forward, and no inference from global configuration, process/CLI
versions, agent names or user prose.

Blank, `unknown`, `undefined`, `null`, `n/a`, `none`, `auto` and `default` are
omitted case-insensitively. Non-ID objects, control characters and IDs longer
than 512 characters are also rejected. The input event is not mutated, and
all model attributes still use the existing redaction pipeline.

Model lookup is read-only and bounded to a 256 KiB prefix plus a 1 MiB tail
and 4,096 complete JSONL records, with no subprocess, directory scan or model
cache. Only absolute `.jsonl` regular files are opened; missing/unreadable
files, leaf symlinks, malformed records and invalid identities fail quietly,
and incomplete boundary lines are ignored. Transcript contents are never
logged or exported. Explicit models and missing tool IDs require no
model-lookup IO. Guard behavior and event counts are unchanged.

## Architecture

```
src/
├── index.ts              # Entry point: env-bridge → stdin parse → handler routing
├── core/
│   ├── env-bridge.ts     # CLAUDE_PLUGIN_OPTION_* → OTEL_EXPORTER_OTLP_* alias
│   ├── types.ts          # Hook event types, type guards, skip-list
│   ├── config.ts         # loadConfig() + hasOtlpEndpoint()
│   ├── otlp.ts           # OTLP payload builder + Bronze flattening + ULID→traceId
│   ├── transport.ts      # POST {endpoint}/traces (5s timeout, reads OTel env at call time)
│   ├── retry-queue.ts    # File-based JSONL queue (cap 1000, 30s stale lock TTL)
│   ├── trace.ts          # traceId management (ULID, file-based sharing)
│   ├── identity.ts       # Empty stub (identity attribution moved to relay)
│   └── redact.ts         # Tier-1 redaction + Tier-3 truncation
└── handlers/
    ├── pre-tool-use.ts   # build → guard → permission denial → defer DENY / send otherwise
    ├── post-tool-use.ts  # success/batch output: build → guard → run stop → defer DENY / send otherwise
    ├── user-prompt.ts    # flush → newTrace → buildOtlpPayload → send → exit 0
    ├── session.ts
    ├── subagent.ts
    ├── stop.ts
    ├── permission.ts
    └── default.ts        # Notification, TaskCreated, TaskCompleted → exit 0 immediately
```

## Event flow

```
UserPromptSubmit (newTrace() → POST /traces)
  → PreToolUse (currentTrace() → POST /traces)
  → PostToolUse (currentTrace() → POST /traces)
  → ...
UserPromptSubmit (next turn, new traceId)
  → ...
```

Each hook invocation spawns a fresh Node process. One hook = one OTLP span = one `resourceSpans` entry. Retry queue flush batches multiple spans into a single body.

## Captured events (11)

PreToolUse, PostToolUse, PostToolUseFailure, PostToolBatch, UserPromptSubmit, SessionStart, SessionEnd, PermissionRequest, PermissionDenied, SubagentStart, SubagentStop, Stop

## Skipped events (3, exit 0 immediately)

Notification, TaskCreated, TaskCompleted

## Development

```bash
npm install
npm run build         # tsc → dist/
npm test              # vitest run
npm run smoke:version # built CJS/ESM hooks -> local collector (after build)
npm run smoke:model   # model attribution -> isolated loopback collector
npm run smoke:guard   # output enforcement -> isolated loopback guard + collector
npm run mock-server   # Generic OTLP collector at http://localhost:3000
```

### Local integration test

`smoke:guard` exercises both built entrypoints with native `PostToolUse`,
`PostToolUseFailure`, `PostToolBatch`, `PreToolUse` and `PermissionRequest` stdin payloads and isolated
HOME/plugin data. It verifies real guard requests,
fixed/unchanged DENY JSON and zero collector calls with a 1-second hook deadline
and a 4-second collector ACK delay. Both deny paths retain masked original
spans in the existing retry queue; later hook processes flush the same IDs and
evidence. Queue failures are diagnosed without losing the response, and
guard-only mode never queues evidence. ALLOW/REVIEW/inactive/fail-open behavior,
collector failure and failed-tool/permission/lifecycle routing remain covered.
Only loopback fixture endpoints are contacted; no installed hooks or live
Claude session are modified.

`smoke:model` exercises fresh built CJS/ESM hooks with isolated HOME/plugin
data, no real Claude executable, and no manager/guard calls. Supplied, missing,
placeholder, correlated, cross-session/subagent, future, partial and oversized
transcript cases are verified. Results go to `.validation/model-smoke.json`.
Optionally pass `-- --baseline=<previous-built-index.js>` for paired hook
wall-time comparisons, including Node startup, local HTTP and scheduler noise.

`smoke:version` uses isolated plugin data and a loopback collector, not your real
configuration. On macOS/Linux it supplies an executable fixture by default.
To check a real native installation (required on Windows), run after building:

```bash
PINTA_TEST_CLAUDE_BINARY=/absolute/path/to/claude \
PINTA_TEST_CLAUDE_VERSION=2.1.278 \
npm run smoke:version
```

Set the expected version to the actual product version of that binary. The test
launches both built hook entrypoints with stdin payloads and inspects the
serialized resource attributes received over HTTP.

```bash
# Terminal 1: start the mock OTLP collector
npm run mock-server

# Terminal 2: run Claude Code with the plugin
CLAUDE_PLUGIN_OPTION_ENDPOINT=http://localhost:3000 \
CLAUDE_PLUGIN_OPTION_API_KEY=test-token \
claude --plugin-dir .
```

Open `http://localhost:3000` to inspect captured spans.

## BREAKING CHANGES from 1.1.x

| What changed | 1.1.x | 1.2.x | Migration |
|---|---|---|---|
| Pinta CLI dependency | Required (`pinta login`) | Removed | Nothing; Pinta Manager or direct OTel env |
| `endpoint` meaning | Pinta backend URL | Any OTLP collector URL | Update to your collector's `/v1/traces` or equivalent |
| `api_key` meaning | Pinta backend API key (`x-api-key` header) | Relay token (`x-pinta-relay-token` header) | Pinta Manager: automatic. Standalone: update token |
| Identity attributes | `member.identity.id/email` in resource attrs | Removed | Attach at your collector/forwarder layer |
| PreToolUse fail-close | Exit 2 (deny) when identity unresolved | Removed — always exit 0 | No action needed |
| `src/enterprise/` | Present | Removed | No action needed |

**Pinta Manager users:** No action required. Manager v0.2 auto-injects config on next reconcile.

**Marketplace users:** Auto-updated on next Claude Code startup. Update `endpoint` userConfig to your OTLP collector URL if you manage your own pipeline.

**Direct env var users:** Replace `CLAUDE_PLUGIN_OPTION_API_KEY` token semantics and ensure your collector accepts `x-pinta-relay-token`, or set `OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer <token>` directly.

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) — see [LICENSE](LICENSE).

Commercial use is **not permitted** under this license. Noncommercial use (personal projects, research, educational institutions, nonprofits, government) is allowed. For a commercial license, please contact Pinta AI.
