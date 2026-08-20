# Daslab

Daslab turns messy operational work into live scenes agents can understand. Each scene curates a tool surface (Gmail, GitHub, Google Drive, Postgres, and more) with credentials and context already wired in, and exposes it to any MCP client.

## Links

- Website: https://daslab.run
- Docs: https://daslab.run/docs
- CLI and MCP: https://daslab.run/docs/cli
- Integrations: https://daslab.run/integrations
- Self-hosting: https://daslab.run/docs/self-hosting

## Connect via MCP

Add `https://daslab.run/mcp` as a custom connector in Claude, or from Claude Code:

```bash
claude mcp add --scope user --transport http daslab https://daslab.run/mcp
```

The [CLI and MCP docs](https://daslab.run/docs/cli) cover OAuth, API keys, and other clients.

## CLI quickstart

```bash
curl -fsSL https://releases.daslab.dev/install.sh | sh
daslab login
daslab chat
```

## Open source

- [`kern`](https://github.com/daslabhq/kern): the agent wallet. Hold credentials; agents use them without seeing them.
- [`scenegrad`](https://github.com/daslabhq/scenegrad): TDD for AI agents. Watch world state morph step by step; drop-in for Vercel AI SDK, Anthropic SDK, LangChain.
- [`scenebench`](https://github.com/daslabhq/scenebench): open harness for running, measuring, and visualizing agent benchmarks.
- [`autocheck`](https://github.com/daslabhq/autocheck): scene-focused checks for agents. Declare what "right" looks like; get `{ pass, gap, why }` back.
- [`scenecast`](https://github.com/daslabhq/scenecast): typed asset shapes with visual and headless views. One definition, three rendering targets.
- [`pii-proxy`](https://github.com/daslabhq/pii-proxy): privacy proxy for AI agents. Mask PII before sending to LLMs, unmask responses to write back.
- [`openusd-mcp`](https://github.com/daslabhq/openusd-mcp): MCP server for reading, inspecting, and manipulating OpenUSD scenes.
- [`makeusd`](https://github.com/daslabhq/makeusd): one file for 3D printing, AR preview, and parametric source.
- [`mlx-bench`](https://github.com/daslabhq/mlx-bench): benchmark on-device MLX inference. One command, one number you can trust.
- [`abap-sql`](https://github.com/daslabhq/abap-sql) and [`sap-abap-sql-mcp`](https://github.com/daslabhq/sap-abap-sql-mcp): prepare and check ABAP Open SQL for SAP's ADT data-preview console.
