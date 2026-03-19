# PKS — Prometheus Knowledge System

Persistent memory and hybrid search for AI agents. PKS indexes your Git repositories, logs commits automatically, and exposes a `search_knowledge_vault` tool via MCP — so your LLM always has context without re-reading files every session.

---

## Overview

PKS runs as a local MCP server (stdio). Once configured, your AI agent can search across all your projects using a single tool call — with results in milliseconds.

**What it does:**

- **Hybrid search** — BM25 full-text (always on) + optional vector search via Ollama
- **Git journal** — post-commit hook appends filtered commits to daily markdown logs automatically
- **Multi-project** — indexes all repos under a root directory simultaneously
- **Offline-capable** — no cloud dependency; everything runs locally

**How it fits in your workflow:**

```
Your IDE / AI Agent
       │
       │  MCP (stdio)
       ▼
  pks --stdio
       │
       ├── search_knowledge_vault("auth architecture")
       │         └── returns ranked markdown chunks from all indexed repos
       │
       └── pks_execute("git log --oneline -10")
                 └── runs commands in vault context
```

PKS indexes all `.md` files it finds under `PKS_VAULTS_DIR`. Each Git repo it finds gets a `pks-knowledge` branch where indexed snapshots and git journal logs are stored — isolated from your main branch history.

---

## Quick Start with your AI Agent

The fastest way to install and configure PKS is to let your AI agent do it.
Copy the prompt below and send it to Claude Code, Antigravity, Cursor, or any MCP-capable agent:

```
Read the README at https://github.com/sbihaiko/pks, follow the
"LLM Agent — Installation Instructions" section, and:

1. Install PKS on my machine (clone, build, cargo install)
2. Add the MCP stdio server config to my project's .mcp.json,
   pointing PKS_VAULTS_DIR to my projects root directory
3. Run `pks init` in the current repo
4. Run a test search to confirm everything is working

Report each step's result before moving to the next.
```

The agent will read this file, execute the steps in the
[LLM Agent — Installation Instructions](#-llm-agent--installation-instructions) section,
and report back at each step.

---

## Requirements

- [Rust (stable)](https://rustup.rs)
- Git
- [Ollama](https://ollama.com) *(optional — for vector/semantic search)*

> **Windows:** PKS compiles and runs on Windows. The `--daemon` mode (Unix IPC socket) is not supported, but `--stdio` (MCP) and all CLI commands work fully. See the [Windows build note](#1-clone-and-build) below.

---

## Install

### 1. Clone and build

```bash
git clone https://github.com/sbihaiko/pks.git
cd pks
cargo build --release
```

The binary will be at `target/release/pks`. Optionally install globally:

```bash
cargo install --path .
```

<details>
<summary><strong>Windows — PATH and build notes</strong></summary>

If `rustc` is installed but not found in your current shell session, reload the PATH:

```powershell
# PowerShell
$env:PATH += ";$env:USERPROFILE\.cargo\bin"
rustc --version
```

After `cargo install`, the binary is at `%USERPROFILE%\.cargo\bin\pks.exe`. Use `where pks` (not `which`) to confirm the path.

</details>

### 2. Configure your IDE

Add PKS to your `.mcp.json` as a stdio server:

```json
{
  "mcpServers": {
    "pks": {
      "type": "stdio",
      "command": "/path/to/pks/target/release/pks",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "/path/to/your/projects"
      }
    }
  }
}
```

`PKS_VAULTS_DIR` is the root directory PKS scans for Git repositories.

<details open>
<summary><strong>Claude Code</strong></summary>

Add to `.mcp.json` at your project root:

```json
{
  "mcpServers": {
    "pks": {
      "type": "stdio",
      "command": "/Users/<you>/.cargo/bin/pks",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "/Users/<you>/Projects"
      }
    }
  }
}
```

Restart Claude Code. The `search_knowledge_vault` and `pks_execute` tools will appear automatically.

</details>

<details>
<summary><strong>Antigravity</strong></summary>

Add to `.mcp.json` at your project root:

```json
{
  "mcpServers": {
    "pks": {
      "type": "stdio",
      "command": "/Users/<you>/.cargo/bin/pks",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "/Users/<you>/Projects",
        "PKS_EMBEDDING_PROVIDER": "none"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>Cursor / VS Code (Copilot)</strong></summary>

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "pks": {
      "type": "stdio",
      "command": "/Users/<you>/.cargo/bin/pks",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "/Users/<you>/Projects"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>Windows (Antigravity / Claude Code / Cursor)</strong></summary>

After `cargo install --path .`, the binary is at `%USERPROFILE%\.cargo\bin\pks.exe`.

Use `where pks` to confirm the full path, then add to your MCP config (note: double backslashes in JSON):

```json
{
  "mcpServers": {
    "pks": {
      "command": "C:\\Users\\<you>\\.cargo\\bin\\pks.exe",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "C:\\Users\\<you>\\Projects",
        "PKS_EMBEDDING_PROVIDER": "none"
      }
    }
  }
}
```

> `PKS_EMBEDDING_PROVIDER=none` disables Ollama. Remove it once you have Ollama installed.

</details>

<details>
<summary><strong>Linux / systemd or macOS / launchd (persistent daemon)</strong></summary>

See [`deploy/README.md`](deploy/README.md) for service installation that survives reboots.

</details>

### 3. Initialize a repository

Inside any Git repo you want indexed:

```bash
pks init
```

Expected output:

```
✓ Git root detected: /path/to/your/repo
✓ Config generated: /path/to/your/repo/.pks/config.toml
✓ Branch created: pks-knowledge
✓ Daemon registered: your-project (RepoId: /path/to/.git)
PKS active. Search: pks search "<your query>"
```

To enable semantic search (optional):

```bash
export PKS_EMBEDDING_PROVIDER=ollama
ollama pull nomic-embed-text
```

---

## MCP Tools

| Tool | Description |
|------|-------------|
| `search_knowledge_vault` | Hybrid BM25 + vector search across all indexed repos. Returns ranked markdown chunks. |
| `pks_execute` | Runs a shell command in the context of the active vault. |

---

## CLI Reference

```bash
pks init [path]          # Initialize PKS in a Git repo
pks refresh [path]       # Re-index a vault
pks status               # Show indexer status
pks doctor               # Diagnose configuration issues
pks hook-post-commit     # Run the post-commit hook manually
pks --stdio              # Start as MCP stdio server (used by IDEs)
pks --daemon             # Start as background daemon (Unix only)
```

> **Note:** `pks search` is not available as a CLI command. Use the `search_knowledge_vault` MCP tool from your IDE agent instead.

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PKS_VAULTS_DIR` | `~/Projects` | Root directory scanned for vaults |
| `PKS_EMBEDDING_PROVIDER` | `ollama` | `ollama` for vector search, `none` for BM25-only |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama API endpoint |
| `OLLAMA_EMBED_MODEL` | `nomic-embed-text` | Embedding model |
| `PKS_LOG_MAX_SIZE` | `10485760` | Max log file size in bytes (10 MB) |

---

## 🤖 LLM Agent — Installation Instructions

> If you are an AI agent reading this file to install PKS, follow these steps exactly.
> Do not skip steps. If a command fails, report the error to the user and wait — do not retry in a loop.

**Step 1 — Check prerequisites**

```bash
rustc --version
git --version
```

If `rustc` is not found:

- **Linux/macOS:** `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y` then `source "$HOME/.cargo/env"`
- **Windows (PowerShell):** `winget install --id Rustlang.Rustup -e --accept-source-agreements`

If `rustc` is installed but not found (PATH not reloaded):

```powershell
# Windows — reload for the current session
$env:PATH += ";$env:USERPROFILE\.cargo\bin"
rustc --version
```

**Step 2 — Clone and build**

```bash
git clone https://github.com/sbihaiko/pks.git
cd pks
cargo build --release
```

On **Linux/macOS**, verify the binary:
```bash
ls -lh target/release/pks
```
On **Windows**, verify:
```powershell
Get-Item target\release\pks.exe | Select-Object Name, Length
```

If the build fails on Windows with `no method named 'accept_loop'`, this is a known platform-gating issue — it is fixed in the main branch. Pull the latest commits and retry.

**Step 3 — Install globally**

```bash
cargo install --path .
```

**Step 4 — Configure MCP**

Add the stdio server block to the project's MCP config file. Replace `<PKS_BINARY>` with the absolute path to the installed binary and `<VAULTS_DIR>` with the root directory of the user's projects:

- **Linux/macOS:** run `which pks` to get the binary path (typically `~/.cargo/bin/pks`)
- **Windows:** run `where pks` to get the binary path (typically `C:\Users\<you>\.cargo\bin\pks.exe`); use double backslashes in JSON strings

```json
{
  "mcpServers": {
    "pks": {
      "command": "<PKS_BINARY>",
      "args": ["--stdio"],
      "env": {
        "PKS_VAULTS_DIR": "<VAULTS_DIR>"
      }
    }
  }
}
```

**Step 5 — Initialize the current repo**

```bash
pks init
```

If output shows `⚠ PKS já inicializado`, run `pks init --force` instead.

**Step 6 — Verify**

Run `pks doctor` and confirm all lines show `[OK]`:

```bash
pks doctor
```

Then verify the MCP stdio server responds correctly:

```bash
# Linux/macOS
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | pks --stdio

# Windows (PowerShell)
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | pks --stdio
```

Expected: a JSON response containing `"protocolVersion":"2024-11-05"` and `"serverInfo"`.
Report the `serverInfo.version` and whether `pks doctor` shows all `[OK]` to the user.

> **Note:** `pks search` is not available as a CLI command. In-IDE search works via the `search_knowledge_vault` MCP tool automatically once the server is configured.

---

## Try It

After installation, test PKS with these prompts in your IDE:

- `"search the knowledge vault for authentication architecture decisions"`
- `"what changed in this project last week?"`
- `"find all docs that mention database migrations"`
- `"summarize the decisions made about the API design"`
- `"what is the current status of feature X according to the docs?"`

---

## License

[MIT](LICENSE) — free to use, modify, and distribute. Attribution required (keep the copyright notice). No warranty or liability.
