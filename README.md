# 🔐 accessOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**DORA Execution MCP Server** — 10 tools | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-10-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/access/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "accessoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/access/mcp/"]
    }
  }
}
```

## Tools (10)

| Tool | Description |
|------|-------------|
| `register_account` | Register a privileged/service/shared account for IAM tracking. |
| `list_accounts` | List accounts with filters. |
| `mfa_compliance` | Check MFA coverage against DORA Art. 9(4)(d) requirements. |
| `access_review` | Track access recertification reviews. Set add=true to log a review. |
| `sod_matrix` | Detect Segregation of Duties conflicts across accounts. |
| `privileged_audit` | Privileged account audit — MFA, shared, review status. |
| `jml_process` | Joiner/Mover/Leaver process tracking. Set log_event=true to log. |
| `break_glass_log` | Emergency access logging. Set log=true to record usage. |
| `access_gap_analysis` | Gap analysis against RTS Art. 21 requirements. |
| `health_check` | Server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

accessOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/access/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
