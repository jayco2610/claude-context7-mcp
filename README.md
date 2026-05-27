# claude-context7-mcp

Give Claude up-to-date documentation for any tool - answers based on current docs, not training data.

## What this is

Claude's training data has a cutoff date. Tools like n8n, Cursor, and Voiceflow update every few weeks. The gap between "what Claude knows" and "how the tool works now" causes real problems - instructions that are confidently wrong because an interface changed.

This setup adds the context7 MCP server to Claude Code. When you add `use context7` to a question about a specific tool, the server fetches that tool's current official documentation and feeds it to Claude before he answers. You get an answer based on the version that actually exists right now.

## What you'll need

- [Claude Code](https://claude.ai/code) installed and running
- Node.js 18+ and npm (included with Claude Code)
- macOS (tested on macOS 14+)

## Setup (5 minutes)

### Step 1 - Open your MCP config

```bash
open ~/.claude/mcp.json
```

If the file doesn't exist yet:

```bash
mkdir -p ~/.claude && touch ~/.claude/mcp.json
```

### Step 2 - Add the context7 server

Paste this into `mcp.json`. If you already have other servers configured, add the `context7` block inside your existing `mcpServers` object.

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "context7"]
    }
  }
}
```

The package downloads automatically on first use.

### Step 3 - Restart Claude Code

The MCP config is only read at startup. In VS Code:

```
Cmd+Shift+P > Developer: Reload Window
```

Or quit and reopen Claude Code entirely.

### Step 4 - Verify it's connected

Open a new chat and run:

```
use context7 - how do I create a webhook trigger in n8n?
```

If Claude responds with specific, current instructions (not a generic explanation), it's working.

## How to use it

Add `use context7` at the start of any question about a specific tool:

```
use context7 - [your question about the tool]
```

### Examples

```
use context7 - how do I set up a webhook trigger in n8n
use context7 - what are Cursor Rules and how do I configure them
use context7 - how does Voiceflow handle intent recognition
use context7 - how do I use Claude's tool use API
use context7 - what changed in the latest version of LangChain
```

Without `use context7`, Claude answers from training data - which may be outdated. With it, he fetches the current docs first.

## What works / what doesn't

| Works well | Limitations |
|---|---|
| Actively maintained tools with public docs | Obscure or very new tools may not be indexed |
| Getting accurate setup instructions | Private or internal documentation - not accessible |
| Version-specific questions | If docs aren't indexed, falls back to training data |
| Any tool that updates frequently | Not needed for stable tools that rarely change |
| n8n, Cursor, Voiceflow, LangChain, and similar | |

## A real example

Asked Claude how to configure a specific setting in n8n. Got step-by-step instructions with button names and menu paths. Went to the interface - two of the options had been renamed, one moved to a different section. n8n had shipped three updates since Claude's training cutoff.

Same question with `use context7` - instructions matched the current interface exactly.

## Troubleshooting

**Problem:** `context7` doesn't appear in Claude's available tools after reload

**Fix:** Validate your `mcp.json` is correct JSON:
```bash
cat ~/.claude/mcp.json | python3 -m json.tool
```

---

**Problem:** Claude says he can't find documentation for a tool

**Fix:** Not all tools are indexed by context7. Less popular or very recently released tools may return nothing. For those, try fetching the docs page directly with [fetch MCP](https://github.com/jayco2610/claude-fetch-mcp) and pasting the URL.

---

**Problem:** The answer still seems outdated even with context7

**Fix:** The tool's docs may not be fully indexed, or you may be asking about a feature that was added very recently. Check the official documentation directly to verify.

## Contributing

Issues and PRs welcome - especially additional tool examples or prompt patterns that reliably trigger accurate doc retrieval.

## License

MIT
