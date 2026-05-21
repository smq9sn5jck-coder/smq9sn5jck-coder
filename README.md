## FaultKey — Deterministic AI Liability Attribution

I'm building **[FaultKey](https://faultkey.com)** — the first deterministic AI liability attribution engine.

### What is CausalLayer?

An MCP server that generates cryptographically-signed **CausalCertificates** proving which AI component caused what damage, under which jurisdiction, with what liability split.

```json
{
  "mcpServers": {
    "causallayer": {
      "url": "https://mcp.faultkey.com/mcp"
    }
  }
}
```

### Why it matters

The EU AI Liability Directive passed May 20, 2026. Every AI deployer now needs provable attribution chains. CausalLayer provides them deterministically — no LLM in the loop.

### Quick links

| | |
|---|---|
| **Live demo** | [faultkey.com/try](https://faultkey.com/try) |
| **GitHub** | [causallayer-mcp](https://github.com/smq9sn5jck-coder/causallayer-mcp) |
| **Glama** | [Score A, Healthy](https://glama.ai/mcp/connectors/io.github.smq9sn5jck-cloud/causallayer-mcp) |
| **Engine brief** | [PDF](https://faultkey.com/docs/faultkey-engine-brief.pdf) |

### Stack

`Cloudflare Workers` · `TypeScript` · `MCP 2025-03-26` · `HMAC-SHA256` · `React` · `Tailwind`

---

*Brisbane, Australia*
