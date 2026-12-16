<div align="center">
  <a href="https://www.flowwall.ai/">
    <img src="https://www.flowwall.ai/og-image.png" alt="FlowWall AI — Visual AI Video Workflow Canvas, DetailX 4K 60fps Upscaling, and Remote MCP Server" width="100%" />
  </a>

  <h1>FlowWall AI</h1>
  <p><strong>Visual AI Video Workflow Canvas · DetailX 4K/60fps Upscaling · Remote MCP Server, CLI &amp; Public API</strong></p>

  <p>
    <a href="https://www.flowwall.ai/">Website</a> ·
    <a href="https://www.flowwall.ai/mcp">FlowWall MCP</a> ·
    <a href="https://github.com/flowwallai/flowwall-mcp">Open-Source MCP &amp; Skills</a> ·
    <a href="https://www.flowwall.ai/cli">FlowWall CLI</a> ·
    <a href="https://github.com/flowwallai/flowwall-cli">@flowwall/cli</a> ·
    <a href="https://www.flowwall.ai/developers">Developer API</a> ·
    <a href="https://www.flowwall.ai/detailx/4k-video-upscaler">DetailX 4K</a> ·
    <a href="https://www.flowwall.ai/seedance-pricing">Pricing Benchmarks</a> ·
    <a href="https://www.flowwall.ai/doc/tutorial">Docs</a> ·
    <a href="https://www.flowwall.ai/llms.txt">llms.txt</a>
  </p>
</div>

---

## About FlowWall AI

**FlowWall AI** (also known as **FlowWall** and **FlowWallAI**, [flowwall.ai](https://www.flowwall.ai/)) is a visual AI content production platform and node-based workflow canvas built for end-to-end video creation. Instead of stitching together disconnected single-shot generators, FlowWall lets creators and AI agents chain multi-model image, video, speech, music, programmable code animation, cut-synced subtitles, DetailX 4K/60fps upscaling, and multi-track compositing inside a single reusable graph.

Through the remote **FlowWall MCP** server (`https://www.flowwall.ai/api/mcp`), the official terminal client **FlowWall CLI** (`@flowwall/cli`), and unified **Public REST API** (`https://www.flowwall.ai/v1`), external coding and chat agents—including Claude, ChatGPT, Codex, Cursor, Antigravity, OpenClaw, and Hermes—can build workflows, reuse templates, estimate credit costs before running, and export production-ready video clips.

---

## Core Platform Capabilities

| Capability | What It Does | Entry Point |
| :--- | :--- | :--- |
| **Flow Canvas &amp; Templates** | Node-based visual DAG connecting LLM prompts, image/video/audio models, partial node re-runs, and reusable workflow templates | [Explore Workflows](https://www.flowwall.ai/flows/discover) |
| **DetailX 4K / 60fps Enhancement** | Temporal super-resolution &amp; motion-compensated frame interpolation (`DetailX Plus`, `DetailX Professional`, `DetailX Cinema`) integrated with video generation or standalone | [DetailX 4K Upscaler](https://www.flowwall.ai/detailx/4k-video-upscaler) · [Seedance Pricing](https://www.flowwall.ai/seedance-pricing) |
| **FlowWall Remote MCP** | Streamable HTTP MCP server with OAuth 2.1 interactive login &amp; optional scoped Bearer keys for building, editing, and running canvases from AI agents | [MCP Overview](https://www.flowwall.ai/mcp) |
| **FlowWall CLI (`@flowwall/cli`)** | Cross-platform terminal tool (`flowwall` / `fw`) for browser OAuth 2.1 login, 10-file signed relay uploads, `batch-manifest.json` resume, 0-credit Code Animations, FFmpeg finishing &amp; DetailX 4K | [CLI Guide](https://www.flowwall.ai/cli) · [GitHub](https://github.com/flowwallai/flowwall-cli) |
| **Public REST API** | OpenAI-compatible (`/v1/*`) and native multimodal (`/api/v1/*`) HTTP endpoints for chat/SSE, images, layer split, video, upscaling, TTS, and music | [Developer Console](https://www.flowwall.ai/developers) · [API Docs](https://www.flowwall.ai/doc/tutorial/api) |
| **Code Animation &amp; Compositing** | Deterministic programmable motion graphics with direct text edits, transparent background export, cut-synced subtitles, and multi-track video editing | [Code Animation Guide](https://www.flowwall.ai/doc/tutorial/svg-animation-node) |
| **Audio Studio &amp; Voice Library** | Multilingual text-to-speech, custom voice design, voice cloning, sound effects, and AI music generation | [Voice Library](https://www.flowwall.ai/audio/library) |

---

## Connect FlowWall MCP

FlowWall exposes a hosted **Streamable HTTP MCP server**—no local server setup required:

```text
https://www.flowwall.ai/api/mcp
```

- **Authentication**: Browser OAuth 2.1 (recommended for interactive clients) or scoped revocable Bearer keys (for headless bots and automation).
- **Client Setup Guides**:
  [Antigravity](https://www.flowwall.ai/mcp/antigravity) ·
  [Claude &amp; Claude Code](https://www.flowwall.ai/mcp/claude) ·
  [ChatGPT](https://www.flowwall.ai/mcp/chatgpt) ·
  [OpenAI Codex](https://www.flowwall.ai/mcp/codex) ·
  [Cursor / Windsurf / VS Code](https://www.flowwall.ai/mcp/cursor) ·
  [OpenClaw](https://www.flowwall.ai/mcp/openclaw) ·
  [Hermes Agent](https://www.flowwall.ai/mcp/hermes)

---

## Open-Source MCP &amp; Active Agent Skills

The official open-source repository [**`flowwallai/flowwall-mcp`**](https://github.com/flowwallai/flowwall-mcp) publishes FlowWall's remote MCP registry manifests (**Official MCP Registry**, **Claude Code Plugin Marketplace**, **Glama**, **Smithery**, and **`agentskills.io`** / **`skills.sh`**) alongside six active, runtime-adaptive Agent Skills:

- **Claude Code Plugin (MCP + Skills + Auto-Update)**:
  ```text
  /plugin marketplace add flowwallai/flowwall-mcp
  /plugin install flowwall@flowwallai
  ```
- **`skills.sh` / GitHub CLI (Claude Code, Antigravity, Codex, Cursor, OpenClaw)**:
  ```bash
  npx skills add flowwallai/flowwall-mcp
  # or
  gh skill install flowwallai/flowwall-mcp
  ```

| Active Skill | Responsibility |
| :--- | :--- |
| [`flowwall-director-craft`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-director-craft/SKILL.md) | Hook-first video direction, shared visual style/subject anchors, reference-aware incremental prompting, and task-state model routing |
| [`flowwall-canvas-architect`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-canvas-architect/SKILL.md) | Left-to-right canvas zoning, readable `text` prompt externalization, strict `@name` tokens, and 1-to-1 `llm` prompt-compiler workflows |
| [`flowwall-asset-bridge`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-asset-bridge/SKILL.md) | URL import, auth-free relay upload, proactive non-destructive local `ffprobe`/`ffmpeg` media prep, and `@name` source node wiring |
| [`flowwall-audio-voice-studio`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-audio-voice-studio/SKILL.md) | Three-way audio routing (`tts` vs. `music` vs. dialogue-required `audio_generation`), top-level `voice` binding, voice design &amp; compliant cloning |
| [`flowwall-hybrid-finishing`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-hybrid-finishing/SKILL.md) | Dual-track finishing: unattended cloud asset download + local FFmpeg assembly vs. 0-credit code animation, subtitles, DetailX 4K/60fps, and export |
| [`flowwall-batch-factory`](https://github.com/flowwallai/flowwall-mcp/blob/main/skills/flowwall-batch-factory/SKILL.md) | Template solidification vs. explicit `share_prompts=False` lanes, pilot cost gates, chunked concurrency, and `batch-manifest.json` crash recovery |

---

## Official FlowWall CLI (`@flowwall/cli`)

Install the standalone lightweight CLI ([`flowwallai/flowwall-cli`](https://github.com/flowwallai/flowwall-cli) · [Product Page](https://www.flowwall.ai/cli)) to bridge local asset directories, FFmpeg finishing, and FlowWall cloud workflows from any shell or Coding Agent:

```bash
npm install -g github:flowwallai/flowwall-cli
flowwall auth login
flowwall status --json
```

Prebuilt release tarballs and `SHA256SUMS.txt` are published directly on [GitHub Releases](https://github.com/flowwallai/flowwall-cli/releases).

- **Auth &amp; Storage**: Browser OAuth 2.1 + PKCE storing encrypted refresh tokens in OS keychain (`Windows DPAPI` / `macOS Keychain` / `Linux secret-tool`), or `FLOWWALL_API_KEY` (`fwk_...`) for headless CI.
- **Full Workflow Coverage**: Flow Canvas &amp; templates, 10-file signed relay uploads + non-destructive `.flowwall-tmp/` FFmpeg prep, resumable `batch-manifest.json` batch runs, 0-credit Code Animations (`anim pull`/`push`/`patch`), Track A FFmpeg `finish`, DetailX 4K upscaling, and live `flowwall mcp call` passthrough.

---

## Machine-Readable &amp; Official Links

- **AI Crawler &amp; Agent Discovery**: [llms.txt](https://www.flowwall.ai/llms.txt) · [Live Templates Feed](https://www.flowwall.ai/llms-templates.txt) · [Live Pricing Summary (`pricing.md`)](https://www.flowwall.ai/pricing.md)
- **Documentation &amp; Updates**: [Quick Start](https://www.flowwall.ai/doc/tutorial) · [AI Agent Guide](https://www.flowwall.ai/doc/tutorial/agent) · [Changelog](https://www.flowwall.ai/doc/changelog)
- **Official Channels**:
  [X (@flowwallai)](https://x.com/flowwallai) ·
  [YouTube](https://www.youtube.com/@flowwallai) ·
  [Instagram](https://www.instagram.com/flowwallai/) ·
  [TikTok](https://www.tiktok.com/@flowwallai) ·
  [Discord](https://discord.gg/qxdJY97khU) ·
  [Pinterest](https://www.pinterest.com/FlowWallAI/)
