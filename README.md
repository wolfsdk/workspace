# WolfSuite Workspace

WolfSuite Workspace is a browser Office suite for teams and AI agents. Edit Word, Excel (with working formulas, pivot tables, and workbook-local `.xlsm` macros), PowerPoint, and PDF files together with familiar Office ribbons and live co-editing, bring any AI model (built-in assistant or Claude, ChatGPT, Cursor, Codex, and open models over MCP), and review every proposed edit side-by-side before saving, without breaking your templates or locking your files in an AI vendor's cloud.

[![License: Apache-2.0 / MIT](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-blue)](LICENSE)
[![npm @wolfsdk/workspace](https://img.shields.io/npm/v/%40wolfsdk%2Fworkspace?label=%40wolfsdk%2Fworkspace)](https://www.npmjs.com/package/@wolfsdk/workspace)
[![npm @wolfsdk/review](https://img.shields.io/npm/v/%40wolfsdk%2Freview?label=%40wolfsdk%2Freview)](https://www.npmjs.com/package/@wolfsdk/review)
[![Docker ghcr.io/wolfsdk/workspace](https://img.shields.io/badge/docker-ghcr.io%2Fwolfsdk%2Fworkspace-2496ED?logo=docker&logoColor=white)](#quick-start-with-docker)

[Try Live Sandbox (no sign-up)](https://sandbox.workspace.wolfsdk.com) · [Start 14-Day Free Trial](https://workspace.wolfsdk.com/-/sign-up) · [Docs](https://wolfsdk.com/docs) · [Self-Hosting Guide](https://wolfsdk.com/workspace/self-hosted) · [Compare vs. Claude Office](https://wolfsdk.com/compare/claude-office)

![WolfSuite Workspace reviewing an AI agent proposal on Memo.docx with inline diff and part-level verification](docs/media/workspace-review.png)

*Reviewing an AI agent proposal in the [live sandbox](https://sandbox.workspace.wolfsdk.com): inline diff, part-level verification, and one-click Approve/Reject.*

## Why WolfSuite Workspace

- **Familiar Office editing in the browser**: Work on DOCX, XLSX, XLSM, PPTX, and PDF files in shared rooms with Office ribbons, live co-editing, comments, version history, and PDF comparison/printing.
- **Human-in-the-loop AI review**: AI agents propose changes against a document revision and can never approve their own edits. People inspect the visual diff and approve or reject each proposal before it becomes a saved revision.
- **Model-agnostic via MCP or built-in assistant**: Connect Claude, ChatGPT, Cursor, Codex, or your own agent over Streamable HTTP MCP, or enable the built-in assistant against any OpenAI-compatible `/chat/completions` endpoint.
- **Byte-preserving Office engine**: Untouched styles, formulas, charts, slide masters, and VBA projects remain intact across agent and human edits.

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/workspace-excel.png" alt="WolfSuite Workspace spreadsheet view showing Model.xlsx with Office ribbon, live co-editing presence, summary tables, and a Revenue Trajectory bar chart" />
    </td>
    <td width="50%">
      <img src="docs/media/workspace-powerpoint.png" alt="WolfSuite Workspace presentation view showing Product-Launch-2026.pptx with slide strip, Office ribbon, architecture slide canvas, and speaker notes" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub><strong>Excel</strong>: formulas, charts, live co-editing, and workbook-local <code>.xlsm</code> macros.</sub></td>
    <td align="center"><sub><strong>PowerPoint</strong>: slide master fidelity, ribbon editing, and speaker notes.</sub></td>
  </tr>
</table>

## Quick start with Docker

Start a local self-hosted Workspace on your machine:

```sh
git clone https://github.com/wolfsdk/workspace.git
cd workspace
docker compose up -d
docker compose logs workspace     # prints the address to sign in at
```

Open the printed address, create a room, and drop a DOCX, XLSX, PPTX, or PDF file into it.

> **Hosted sandbox vs. pinned container image:** The [live sandbox](https://sandbox.workspace.wolfsdk.com) and [WolfSuite Cloud](https://workspace.wolfsdk.com) run the latest Workspace build. The prebuilt `ghcr.io/wolfsdk/workspace:0.1.0-2` image in [`compose.yaml`](compose.yaml) pins Wolf engine `0.2.25` and predates some newer UI and source-build features below. Use `docker compose up -d --build` to build the container from your checkout.

### How the container works

The container image (`ghcr.io/wolfsdk/workspace:0.1.0-2`) is built for `linux/amd64` and `linux/arm64` and contains only this repository's open-source code. On first start, the container:

- Installs the pinned Wolf engine (`0.2.25`) from `https://wolfsdk.com/install` into the `workspace-data` volume under the Wolf Community Self-Host licence (`bin/wolf-licenses/0.2.25/LICENSE-WOLF-COMMUNITY-SELFHOST.txt` in the volume). Subsequent starts reuse it, or you can mount your own `wolf` binary and point `WOLF_ENGINE` at it.
- Creates one initial user, `Owner`, and prints that user's sign-in URL to the logs.

On Apple Silicon Macs, Docker pulls the `linux/arm64` image and installs the arm64 Linux engine build, so neither the server nor the engine requires Rosetta or x86-64 emulation. (If an existing `workspace-data` volume was populated by `0.1.0-1` with an x86-64 binary on an arm64 host, `0.1.0-2` automatically replaces it with the arm64 build on first start.)

When the server exits or fails three consecutive health probes (10 s apart), the container exits and Docker restarts it. Rooms, document blobs, the installed engine, and the actor table (`actors.json`, mapping bearer tokens to actors) are persisted in `workspace-data`. Browsers fetch the engine's WebAssembly module (`wolf_web.wasm`) from `https://wolfsdk.com/download/wolf`, so browser clients need network access to that host.

Port `8787` binds to `127.0.0.1` by default. When running on a remote host, forward the port over SSH or place TLS in front before setting `WOLF_WORKSPACE_BIND=0.0.0.0`, because bearer tokens travel in plaintext over plain HTTP:

```sh
ssh -N -L 8787:127.0.0.1:8787 user@your-server
```

<details>
<summary>Source build: opt-in live Excel cells and live PowerPoint slide text</summary>

#### Live Excel cells (source build)

Open the same `.xlsx` as two workspace members and choose **Live cells** to see each other's selections. On an approved workbook, enter a value or formula and press Enter to save it. Two people can save changes to different cells from the same workbook revision. If they edit the same cell, the second person keeps their draft and chooses which value to use. Formulas are saved as whole expressions.

**Uploaded workbooks are read-only in Live cells by default.** Wolf `0.2.25` does not report sheet protection or every special formula type. An operator can review a workbook for unprotected, ordinary scalar cells and formulas, then start `serve` with `--live-cells-attest <sha256>` for those exact bytes. Do not approve a workbook based just on its name or who uploaded it. See the [two-browser Excel check](CONTRIBUTING.md#two-browser-excel-check) for a reviewed sample. The pinned `0.1.0-2` container image predates this feature.

Use numbers, text, booleans, blank cells, or arithmetic formulas such as `=B3*2`. For new formulas, use numbers and same-sheet cell references; functions, ranges, and cross-sheet references are outside this first editing mode. After a server restart or an edit made outside Live cells, the current workbook may need operator review again.

#### Edit text together in PowerPoint (source build)

Open a `.pptx` as a room member and choose **Live slide text**. Pick a shape and edit one text run at a time. Two members can edit different runs of the same shape from the same revision, keeping each run's formatting. If both change the same run, compare the saved text with your draft before starting a fresh edit. Moving, resizing, and deleting shapes are outside this mode.

Enter a single nonempty line of up to 4,096 UTF-16 code units per run. Use the proposal editor for edits that span runs or change the slide structure.

Uploaded decks are read-only in this mode by default. To allow edits, review the exact deck for ordinary text shapes and runs with unambiguous addresses, without fields or hyperlinks. Pass its digest to `serve` with `--live-slide-text-attest <sha256>`. See the [two-browser PowerPoint check](CONTRIBUTING.md#two-browser-powerpoint-check).

After a server restart or an edit outside Live slide text, review the new deck digest before enabling writes again.

</details>

## Connect an AI agent (MCP) or built-in assistant

### Add an agent over MCP

Everyone who connects (person or agent) is an entry in `actors.json`. To add an agent with a fresh token and restart:

```sh
docker compose exec -T workspace bun -e '
const file = "/data/actors.json";
const actors = JSON.parse(await Bun.file(file).text());
const token = crypto.randomUUID().replaceAll("-", "") + crypto.randomUUID().replaceAll("-", "");
actors[token] = { kind: "agent", id: "analyst", name: "Analyst", operator: { id: "owner", name: "Owner" } };
await Bun.write(file, JSON.stringify(actors, null, 2) + "\n");
console.log(token);
'
docker compose restart workspace
```

An agent with an `operator` works on that person's seat instead of consuming a separate seat. A person is the same kind of entry with `"kind": "user"` and no `operator`, and signs in at `http://127.0.0.1:8787/?token=<their token>`.

Point an MCP client at `http://127.0.0.1:8787/mcp?room=<room>` (Streamable HTTP) and send `Authorization: Bearer <token>`. To verify the connection:

```sh
curl -s "http://127.0.0.1:8787/mcp?room=<room>" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"check","version":"0"}}}'
```

The MCP server exposes eight workspace tools (see [`packages/mcp`](packages/mcp)). When a room or document is in `propose` mode, `doc_edit` proposals wait in the room's Proposals panel until a person approves or rejects them. An agent can never approve a proposal.

### Enable the built-in assistant

Set `WOLFSDK_ASSISTANT_URL` (an OpenAI-compatible `/chat/completions` endpoint), `WOLFSDK_ASSISTANT_MODEL`, `WOLFSDK_ASSISTANT_API_KEY`, and optionally `WOLFSDK_ASSISTANT_ALLOWANCE` in the host environment before running `docker compose up -d`. [`compose.yaml`](compose.yaml) forwards those settings to `serve` without baking secrets into the file or image. See [`packages/assistant`](packages/assistant) for protocol details.

## Run without Docker

With [Bun](https://bun.sh) 1.4 or later on Linux x86-64:

```sh
curl -fsSL https://wolfsdk.com/install | sh
mkdir -p blobs
TOKEN=$(openssl rand -hex 32)
printf '{"%s": {"kind": "user", "id": "owner", "name": "Owner"}}\n' "$TOKEN" > actors.json
echo "Sign in at http://127.0.0.1:8787/?token=$TOKEN"
bunx @wolfsdk/workspace@0.1.0 serve --db rooms.sqlite --blobs blobs --engine ~/.local/bin/wolf --actors actors.json
```

## What is open source and what is not

WolfSuite Workspace is not open source as a whole. The workspace app, server, MCP server, pack engine, CLI, and `<wolf-review>` web component in this repository are open source. The Wolf engine that opens, edits, renders, and saves every document is a closed binary.

| Part | Licence |
|---|---|
| This repository: the room server, browser workspace, MCP server, pack engine, assistant layer, CLI, and container image | Apache-2.0 |
| `@wolfsdk/protocol` and `@wolfsdk/review` | MIT |
| The Wolf engine: the `wolf` executable on the server and the `wolf_web` WebAssembly module in the browser | Closed source. Neither is in this repository or in the container image. |

The Wolf engine is free of charge under the Community Self-Host grant: one workspace with up to five signed-in seats, on your own infrastructure, with no licence key. Larger deployments require a `WOLF_LICENSE_KEY`. See the [pricing and licensing overview](https://wolfsdk.com/workspace/self-hosted) for Commercial Self-Host and WolfSuite Cloud plans.

## Packages

| Path | Package | What it is |
|---|---|---|
| [`packages/protocol`](packages/protocol) | `@wolfsdk/protocol` | Engine request/reply types, operations, room messages, the review session record (`wolfsdk.review-session.v1`), JSON schemas, and validators. MIT; no runtime dependencies. |
| [`packages/runtime`](packages/runtime) | `@wolfsdk/runtime` | Reactor client (Web Worker in the browser, in-process in Node/Bun), release-channel module loader with SHA-256 verification, and sealed-page helpers. Apache-2.0. |
| [`packages/review`](packages/review) | `@wolfsdk/review` | The `<wolf-review>` custom element that opens, renders, and edits DOCX, XLSX, and PPTX through the engine, with an auto-registering entry, a React wrapper, and styles. Published to npm under MIT. |
| [`packages/server`](packages/server) | `@wolfsdk/server` | Multi-party workspace rooms, SQLite append-only op log, content-addressed blob store, seat enforcement, and `wolf reactor-serve` worker pool. Apache-2.0. |
| [`packages/mcp`](packages/mcp) | `@wolfsdk/mcp` | Model Context Protocol server (stdio and Streamable HTTP) exposing the 8 workspace tools and `wolf://workspace/{id}` resources. Apache-2.0. |
| [`packages/packs`](packages/packs) | `@wolfsdk/packs` | `pack.wolf.json` freshness check and refresh across DOCX bookmarks/tables and PPTX tables, headlines, and chart series from XLSX, CSV, and SQL snapshots. Apache-2.0. |
| [`packages/assistant`](packages/assistant) | `@wolfsdk/assistant` | Built-in workspace assistant prompt layer operating through the 8 MCP tools against an OpenAI-compatible endpoint. Apache-2.0. |
| [`packages/workspace-cli`](packages/workspace-cli) | `@wolfsdk/workspace` | The `wolfsdk-workspace` CLI (`check`, `refresh`, `serve`, `actors`, `seats`, `backup`, `restore`) over the room server and pack engine. Apache-2.0. |
| [`apps/workspace`](apps/workspace) | `@wolfsdk/workspace-app` | The browser workspace UI shipped by `serve` and the container image: rooms, documents, Office editors, proposals, comments, and history. Apache-2.0. Carried inside `@wolfsdk/workspace`. |
| [`apps/playground`](apps/playground) | `@wolfsdk/playground` | Local page mounting `<wolf-review>` beside inspection modes. Never published. |

Nothing in these packages reimplements Office file format logic: the browser element and the server both delegate to the Wolf engine. `@wolfsdk/review` bundles what it needs from `@wolfsdk/protocol` and `@wolfsdk/runtime` and publishes from `packages/review/dist`.

`@wolfsdk/protocol`, `@wolfsdk/server`, `@wolfsdk/mcp`, `@wolfsdk/packs`, and `@wolfsdk/workspace` publish to npm as TypeScript source for Bun 1.4 or later; `@wolfsdk/workspace` carries the compiled browser UI. `bun run pack` stages them with their publish manifests and writes tarballs and `SHA256SUMS` to `pack/`; `bun run pack:check` installs them into an empty project and verifies every export loads, declarations compile, and the CLI starts.

## Development and commands

To work on the editor, start with [the contributor guide](CONTRIBUTING.md) for a local room server, a live browser UI, a sample document, and the pull request workflow.

Run from the repository root with [Bun](https://bun.sh) 1.4 or later.

```sh
bun install
bun run typecheck      # tsc for every package and app
bun test               # unit tests for every package and app
bun run build          # build @wolfsdk/review and apps/workspace
bun run check          # typecheck, tests, and @wolfsdk/review package check
bun run gate           # frozen install, then check (used in CI)
```

Two commands need an engine WebAssembly module (see below):

```sh
bun run --cwd packages/runtime smoke    # open, edit, save, and export a session for DOCX, XLSX, PPTX
bun run --cwd apps/playground dev       # local playground at http://localhost:5410
```

The package check (`packages/review/scripts/check.ts`) builds and packs the `@wolfsdk/review` tarball, then verifies that it carries the MIT licence, contains no `.wasm`, source map, or source file, defaults to the release channel, and compiles cleanly in a consumer project.

### The engine module

`@wolfsdk/review` never bundles the engine. At run time it fetches `wolf_web.wasm` from the release channel (`https://wolfsdk.com/download/wolf` by default), or from an explicit URL with its SHA-256, and verifies the bytes before compiling them. The module's licence is separate from this repository's licences.

For local work, put a module at `vendor/wolf_web.wasm`. The directory is ignored by Git: the module is tens of megabytes and is never committed or packed.

The smoke script and the playground dev server read `vendor/wolf_web.wasm`; unit tests need no module. A module that lacks an optional command answers `unsupported`; `<wolf-review>` reports the refusal and disables the control that issued it for the rest of the session.

### Fixtures

`fixtures/` holds small sample files per format for the smoke script. Tests that need recorded engine replies store them beside the test.

## WolfSuite & WolfSDK ecosystem

- [WolfSuite & WolfSDK](https://wolfsdk.com) — hosted WolfSuite Cloud, `wolf` CLI installer, and platform documentation
- [`SynthGL/wolfxl-oss`](https://github.com/SynthGL/wolfxl-oss) — MIT-licensed Python/Rust Excel library (`openpyxl` alternative)
- [`wolfiesch/wolfppt-oss`](https://github.com/wolfiesch/wolfppt-oss) — MIT-licensed Python/Rust PowerPoint library (`python-pptx` alternative)
- [`wolfiesch/wolfdocx-oss`](https://github.com/wolfiesch/wolfdocx-oss) — MIT-licensed pure-Python Word library (`python-docx` alternative)

## Support and security

- **Documentation**: [WolfSuite Docs](https://wolfsdk.com/docs) · [MCP Setup Guide](https://wolfsdk.com/mcp) · [Self-Hosting Guide](https://wolfsdk.com/workspace/self-hosted)
- **Bugs and feature requests**: [GitHub Issues](https://github.com/wolfsdk/workspace/issues)
- **Commercial licensing and support**: `wolfgang@synthgl.com`
- **Security vulnerabilities**: Please report security issues privately via [GitHub Private Vulnerability Reporting](https://github.com/wolfsdk/workspace/security/advisories/new) or `security@wolfie.gg` instead of opening a public issue. See [SECURITY.md](SECURITY.md) for scope and response targets.
