<div align="center">

# Clous

**Public data intelligence for AI agents.**

Clous resolves entities across public records and the open web, detects what changed as structured events, and delivers it through a clean, agent-native API — monitored in real time, grounded with citations.

[![Docs](https://img.shields.io/badge/docs-clous.ai-blue)](https://docs.clous.ai)
[![Built for AI agents](https://img.shields.io/badge/built%20for-AI%20agents-6e56cf)](https://clous.ai)
[![PyPI](https://img.shields.io/pypi/v/clous?color=3775A9&label=pip%20install%20clous)](https://pypi.org/project/clous/)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](https://github.com/ClousAI)

[clous.ai](https://clous.ai) · [docs.clous.ai](https://docs.clous.ai) · [`llms.txt`](https://docs.clous.ai/llms.txt)

</div>

---

### What Clous does
- **Entity resolution** — every record resolved to a canonical entity, across sources.
- **Events & signals** — material changes captured as typed, evidence-backed events, scored for materiality and direction.
- **Monitoring** — watch entities, topics, or event types; get signed webhooks the moment something happens.
- **Grounded AI** — cited answers and briefings over the underlying source data, never ungrounded.
- **Built for agents** — agent-native response envelope, cursor pagination, token-efficient field projection, `llms.txt`, an MCP server, and an OpenAI-compatible endpoint.

### Coverage
**Live now:** SEC / EDGAR — filings, insider trades, institutional holdings, private raises, investment advisers, XBRL financials, material events. **Expanding** across the public-data landscape.

### Start here
- **[clous.ai](https://clous.ai)** · **[docs.clous.ai](https://docs.clous.ai)** · machine spec: **[llms.txt](https://docs.clous.ai/llms.txt)**
- **MCP server** → [`Mcp`](https://github.com/ClousAI/Mcp)  ·  **Claude Code** → [`claude-code-plugin`](https://github.com/ClousAI/claude-code-plugin)  ·  **Agent Skill** → [`skill`](https://github.com/ClousAI/skill)
- **SDKs** → [`clous-python`](https://github.com/ClousAI/clous-python) · [`clous-js`](https://github.com/ClousAI/clous-js)
- **Examples** → [`cookbook`](https://github.com/ClousAI/cookbook)  ·  **Frameworks** → [`integrations`](https://github.com/ClousAI/integrations) (LangChain · LlamaIndex · OpenAI · Vercel AI SDK · CrewAI)

### Zero-SDK integration
Any OpenAI client works against Clous — point it at `base_url=https://api.clous.ai/v1`, `model="clous"`, for grounded, cited answers over the data.
