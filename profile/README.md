# AIReady: Infrastructure for Agentic Readiness

[![Discord](https://img.shields.io/discord/YOUR_DISCORD_ID?label=Discord&logo=discord)](https://discord.gg/GdEghUdWHS)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/caopengau?label=Sponsor&logo=github&color=ea4aaa)](https://github.com/sponsors/caopengau)
[![Website](https://img.shields.io/badge/Website-getaiready.dev-blue)](https://getaiready.dev)

AIReady is a comprehensive toolkit designed to assess and optimize codebases for **AI agents** (Cursor, Windsurf, Claude, etc.). It identifies "AI-unfriendly" patterns, context fragmentation, and documentation drift to ensure your repository is optimized for the next generation of software development.

---

## 🚀 The Hub-and-Spoke Ecosystem

We follow a modular architecture to provide specialized tools for every facet of AI-readiness.

### 🏛 The Hubs
- **[aiready](https://github.com/getaiready/aiready):** The primary monorepo containing all development logic.
- **[aiready-core](https://github.com/getaiready/aiready-core):** Foundational logic and unified scoring systems.
- **[aiready-cli](https://github.com/getaiready/aiready-cli):** The entry point for developers to run scans and audits.

### 🛰 The Spokes (Specialized Analysis)
- **[aiready-pattern-detect](https://github.com/getaiready/aiready-pattern-detect):** Semantic duplication and clone analysis.
- **[aiready-context-analyzer](https://github.com/getaiready/aiready-context-analyzer):** Dependency fragmentation and context window efficiency.
- **[aiready-visualizer](https://github.com/getaiready/aiready-visualizer):** Interactive force-directed diagrams of your codebase.
- **[aiready-mcp-server](https://github.com/getaiready/aiready-mcp-server):** Model Context Protocol (MCP) server for deep LLM integration.

---

## 🛠 Getting Started

Ensure you have Node.js and PNPM installed, then run:

```bash
npx @aiready/cli scan .
```

This will generate a comprehensive report of your codebase's AI readiness score and provide actionable insights for improvement.

---

## 🤝 Community & Support

Join our [Discord community](https://discord.gg/GdEghUdWHS) to share your AI readiness improvements or get help with the toolkit.

Built with ❤️ for the **Agentic Era**.
