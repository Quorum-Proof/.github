<p align="center">
  <img src="https://quorumproof.com/assets/logos/qp-obsidian-flagship-512.png" alt="QuorumProof Obsidian Shield" width="112" />
</p>

<h1 align="center">QuorumProof</h1>

<p align="center">
  <strong>Deterministic pre-launch verification for ERP cutovers, SQL upgrades, payroll parity, domain security, and enterprise AI.</strong><br/>
  Zero-custody staging runs &middot; Offline Ed25519 + SHA-256 receipts &middot; <strong>0 LLM calls in the pass/fail verdict</strong>
</p>

<p align="center">
  <a href="https://quorumproof.com">Website</a> &middot;
  <a href="https://quorumproof.com/mcp">Public MCP Server</a> &middot;
  <a href="https://quorumproof.com/tools/domain-security-audit/">Live Domain Security Auditor</a> &middot;
  <a href="https://quorumproof.com/docs/">API &amp; MCP Docs</a> &middot;
  <a href="https://quorumproof.com/security/">Security Policy</a>
</p>

---

## Live Public Tools & Agent Endpoints (Zero Auth Required)

| Surface | URL | What It Does |
| --- | --- | --- |
| **Public Streamable HTTP MCP Server** | `https://quorumproof.com/mcp` | 6 deterministic verification & sizing tools + 4 machine-readable resources (0 API keys, 0 LLM calls) |
| **Live Domain Security Auditor** | `https://quorumproof.com/tools/domain-security-audit/` | Live DNS-over-HTTPS audit for DMARC, SPF, DNSSEC, CAA, and SMTP TLS-RPT with a locally verifiable SHA-256 receipt |
| **Offline Evidence Bundle Verifier** | `https://quorumproof.com/tools/offline-evidence-bundle-verifier/` | Verify Ed25519 signatures and SHA-256 hash chains in browser RAM with zero server uploads |
| **OpenAPI 3.1 Specification** | `https://quorumproof.com/openapi.json` | Machine-readable schema for all public QuorumProof endpoints |

### Connect Any MCP Client in 5 Seconds

```json
{
  "mcpServers": {
    "quorumproof": {
      "url": "https://quorumproof.com/mcp"
    }
  }
}
```

## What QuorumProof Verifies Before Go-Live

- **SQL Server & Multi-Engine Database Upgrades:** End-of-support readiness (SQL Server 2016 EOL, PostgreSQL, Oracle, MySQL, MongoDB), backup restore drills, and penny-exact query/rounding parity.
- **ERP Cutovers:** Dynamics GP to Business Central, NetSuite, and SAP order-to-invoice reconciliation with deterministic integer-cent checks.
- **HCM Payroll & EDI-834 Benefits:** Parallel pay-run reconciliation and zero-egress HMAC-SHA256 PII tokenization inside your own network boundary.
- **Enterprise AI Governance & Domain Security:** Deterministic policy checks, quota guards, and continuous external DNS/TLS security posture verification.

## Contact & Security

- **Founder & Scope Inquiries:** `dillon@hello.quorumproof.com`
- **Engineering:** `engineering@quorumproof.com`
- **Security Disclosures:** `security@quorumproof.com` (see [`SECURITY.md`](../SECURITY.md))
- **Location:** Philadelphia, PA
