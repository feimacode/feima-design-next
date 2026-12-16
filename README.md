# Feima Design next

Preview builds of [Feima Design](https://github.com/feimacode/open-design-agent-kit), rebuilt every night from its `dev` branch. They can break: for everyday use, install `feima-design` from the main repository instead.

This build: server `@feimacode/open-design-agent-kit-mcp@0.7.0-dev.37` (npm tag `next`), hosted server `https://design-dev.feimacode.com/mcp`. This repository is written by a workflow; changes made here are overwritten.

## Install

**Claude Code:** `/plugin marketplace add feimacode/feima-design-next`, then `/plugin install feima-design-next@feima-design-next` (runs the server on your computer, needs Node.js) or `/plugin install feima-design-next-hosted@feima-design-next` (no local server: designs are made by Claude with the bundled scripts; design systems come from the dev host).

**claude.ai and Claude Desktop:** Customize > Plugins > Add marketplace, enter `feimacode/feima-design-next`, and install **Feima Design next hosted**. Chat runs only this one: designs are made in Claude's sandbox and kept in your Claude artifacts, and only the read-only catalogue of design systems and examples is on the dev host.

**Codex and ChatGPT desktop (Codex mode):** `codex plugin marketplace add feimacode/feima-design-next`, then install **Feima Design next** from the plugin list and restart. It runs the server on your computer and needs Node.js (`node` and `npx` on the PATH).

**GitHub Copilot CLI:** `copilot plugin marketplace add feimacode/feima-design-next`, then `copilot plugin install feima-design-next@feima-design-next`.

Install one Feima Design plugin at a time: the stable and next plugins have the same skills.
