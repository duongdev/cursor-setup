# MCP servers

MCP servers give the agent extra tools, but each one is also network egress plus a
supply-chain and prompt-injection surface. On a managed machine the safe default is
**none**.

Cursor reads MCP config from `mcp.json`:

- Global: `~/.cursor/mcp.json` (tools everywhere)
- Project: `.cursor/mcp.json` (that repo only)

The setup agent copies the fenced block below to the real path only after you confirm.
Never invent server config.

## Default: empty

Ship nothing. This is the recommended state for a corporate machine.

```json
{
  "mcpServers": {}
}
```

## Single opt-in: context7 (docs lookup)

Context7 fetches current library/framework docs. It is a remote HTTP server — no
local binary, no `npx`, org-revocable. Add it only if you want live docs lookup.

```json
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "${env:CONTEXT7_API_KEY}"
      }
    }
  }
}
```

Set the key as an environment variable — never paste the value into `mcp.json`:

```
setx CONTEXT7_API_KEY "your-key-here"
```

Restart Cursor after `setx` so it picks up the new variable. Confirm the exact URL
and header name against the context7 docs at apply time; the `${env:CONTEXT7_API_KEY}`
pattern is the point — the secret stays out of the file.

Before adding even this, try Cursor's native `@Web` / `@Docs` first, and get egress
approved if your network requires it.

## Deliberately excluded

These are intentionally left out on this machine. Do not present them as options:

- **azure**, **github**, **vercel** — cloud/repo access; broad egress and credential
  surface. Use the sanctioned web UIs instead.
- **linear**, **notion**, **figma** — OAuth into work SaaS; pulls work context through
  the agent. Out of scope for light writing.
- **shadcn** — local `npx` UI-component server; not needed for a writing-first setup.
- **No browser MCP** (playwright / chrome-devtools / browsermcp) — a browser server
  drives a real browser under your authenticated session against gated internal sites.
  That is a prompt-injection and data-exposure risk (known CVE class). Governance
  reason: leave it out entirely.

## Rules

- Keep tool approval at **Ask**. Never enable auto-run or auto-approve MCPs.
- Prefer remote HTTP + OAuth over local `npx` when a server is ever justified.
- Editing `mcp.json` at all (even whitespace) triggers a re-approval prompt in Cursor
  by design — expected, not a bug.

## Windows note

The context7 opt-in is a remote URL server, so it needs no `npx` wrapper. If you ever
add a local stdio server, Windows `npx` is `npx.cmd` and Node's spawn bypasses the
shell, so a bare `"command": "npx"` throws `spawn npx ENOENT`. Wrap it in `cmd /c`
(`"command": "cmd", "args": ["/c", "npx", ...]`). Not needed for the default setup.

See `security.md` for the full posture.
