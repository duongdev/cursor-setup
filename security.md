# Cursor on a managed / corporate machine

Notes for running Cursor safely where data governance matters. Do not name your
employer or paste internal data anywhere while following this.

## Privacy Mode is zero-retention, NOT offline

Privacy Mode means the provider doesn't store or train on your data (ZDR). It does
NOT mean data stays on the machine. Indexing sends code to build embeddings; every
chat / agent request ships your prompt + file context to the model provider.
Content leaves the machine — don't tell a security team otherwise.

## Keep sensitive data out

Treat the chat like an external service. Don't paste customer data, PII, account
numbers, credentials, tokens, or classified / internal-restricted documents. If it
would be a problem in an email to an outside vendor, it's a problem in Cursor. For a
writing-first setup this is the main risk: it's easy to drop a confidential draft
into chat. Don't.

## MCP + hooks: ship nothing by default

- `mcp.json` = `{"mcpServers":{}}`. No hooks. See `mcp.md`.
- context7 (docs lookup) is the only sanctioned opt-in, and only if egress is approved.
- Keep tool approval at **Ask**. Never enable auto-run.
- No browser MCPs against gated internal sites (prompt-injection + data exposure).
- Use native `@Web` / `@Docs` before adding any docs server.

## Proxy / SSL

A corporate SSL-inspecting proxy is the most common thing that breaks Cursor Agent.

- Best: ask the network team to exclude Cursor domains from SSL inspection
  (`*.cursor.sh`, `*.cursorapi.com`, `*.cursor-cdn.com`, `*.cursorvm.com`, auth endpoints).
- Fallback: trust the corporate root CA — in `settings.json` set
  `"http.systemCertificates": true` (+ `"http.experimental.systemCertificatesv2": true`),
  and `"cursor.general.disableHttp2": true`.
- The proxy must allow long-lived SSE connections without buffering, or the agent hangs.

## Accounts & models

Use the organization-sanctioned Cursor tenant and sanctioned model access. Don't
route work context through personal accounts, custom proxies, or third-party model
endpoints outside the org's controls. On an IT-managed machine an admin can set
`AllowedTeamId` so only the corporate tenant can log in.

## Is Cursor even sanctioned?

Confirm the tool is approved before relying on it. On a Microsoft-first org, M365
Copilot is often the policy-aligned default for confidential work — keep such work
there and use Cursor for non-confidential code and notes.
