# get-trixd-on

nix os personalized

## Claude Code plugins

`.claude/settings.json` declares the plugins this repo expects. Opening the repo in
Claude Code picks them up automatically — no manual install step, and nothing is lost
when an ephemeral remote session is torn down.

Currently declared:

| Plugin | Marketplace | What it brings |
| --- | --- | --- |
| `cloudflare@cloudflare` | [`cloudflare/skills`](https://github.com/cloudflare/skills) | 14 Cloudflare platform skills (Workers, Wrangler, Durable Objects, Agents SDK, Sandbox, Next.js on Workers, Turnstile, Email, Cloudflare One, web perf) plus the hosted Cloudflare MCP server |

To reproduce the install by hand:

```sh
claude plugin marketplace add cloudflare/skills
claude plugin install cloudflare@cloudflare
```

Note: the plugin registers a **remote** MCP server at `https://mcp.cloudflare.com/mcp`.
The skills are local markdown and work offline; the MCP server is a hosted, third-party
endpoint that requires authenticating against a Cloudflare account, and any tool call
through it leaves this machine. The skills are useful on their own if you would rather
not wire up the vendor endpoint.
