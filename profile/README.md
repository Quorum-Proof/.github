<p align="center">
  <img src="https://quorumproof.com/assets/logos/qp-obsidian-flagship-512.png" alt="QuorumProof Obsidian Shield" width="112" />
</p>

<h1 align="center">QuorumProof</h1>

<p align="center">
  <strong>Deterministic pre-launch verification for ERP cutovers, SQL upgrades, payroll parity, domain security, and enterprise AI.</strong><br/>
  Pittsburgh, PA &middot; Zero-custody staging runs &middot; Offline Ed25519 + SHA-256 receipts &middot; <strong>0 LLM calls in the pass/fail verdict</strong>
</p>

<p align="center">
  <a href="https://quorumproof.com/">Website</a> &middot;
  <a href="https://github.com/Quorum-Proof/quorumproof-verify">Open-Source CLI</a> &middot;
  <a href="https://quorumproof.com/mcp">Public MCP Server</a> &middot;
  <a href="https://quorumproof.com/tools/">Free Verification Tools</a> &middot;
  <a href="https://quorumproof.com/proof/">Signed Evidence Proof</a> &middot;
  <a href="https://quorumproof.com/docs/">API &amp; MCP Docs</a> &middot;
  <a href="https://quorumproof.com/security/">Security Policy</a>
</p>

---

## Open-Source CLI (`quorumproof-verify`)

- **Repository:** [github.com/Quorum-Proof/quorumproof-verify](https://github.com/Quorum-Proof/quorumproof-verify) (MIT license, Python 3.10+, zero required runtime dependencies, 0 LLM calls)
- **Latest Release:** [`v0.1.0`](https://github.com/Quorum-Proof/quorumproof-verify/releases/tag/v0.1.0)
- **What it runs offline:** Fail-closed SHA-256 manifest, hash-chain, and optional Ed25519 signature verification (`quorumproof-verify bundle`), plus exact Decimal C#/.NET `MidpointRounding.ToEven` vs SQL Server `ROUND()` comparison (`quorumproof-verify rounding`).

## Live Public Verification Tools & Agent Endpoints (Zero Auth Required)

All calculators and verifiers execute deterministically with zero LLM verdict calls and zero production credential uploads:

| Surface | Canonical URL | What It Verifies |
| --- | --- | --- |
| **Public Streamable HTTP MCP Server** | [quorumproof.com/mcp](https://quorumproof.com/mcp) | 6 deterministic verification and sizing tools plus 4 machine-readable resources (0 API keys, 0 LLM calls) |
| **C# vs SQL Server Bankers Rounding Calculator** | [quorumproof.com/tools/dotnet-bankers-rounding-tester/](https://quorumproof.com/tools/dotnet-bankers-rounding-tester/) | Side-by-side comparison of C# `Math.Round` (`MidpointRounding.ToEven`) vs SQL Server `ROUND()` (`AwayFromZero`) on midpoint tax and credit-memo amounts like `$63.825` |
| **Offline Ed25519 Evidence Bundle Verifier** | [quorumproof.com/tools/offline-evidence-bundle-verifier/](https://quorumproof.com/tools/offline-evidence-bundle-verifier/) | Verify RFC-8785 canonical JSON, SHA-256 hash chains, and detached Ed25519 signatures locally in browser RAM with zero server uploads |
| **AI Agent Safety Rule Tester** | [quorumproof.com/tools/agent-policy-playground/](https://quorumproof.com/tools/agent-policy-playground/) | Test fail-closed Ed25519 approval mandates, zero-egress PII rules, and external action gates before agent deployment |
| **AWS RDS Extended Support Pricing Calculator** | [quorumproof.com/tools/rds-sql-extended-support-calculator/](https://quorumproof.com/tools/rds-sql-extended-support-calculator/) | Model Years 1-2 vs Year 3 vCPU-hour Extended Support fees across primary instances, Multi-AZ standbys, and read replicas |
| **Google Workspace MCP Quota Calculator** | [quorumproof.com/tools/workspace-mcp-quota-calculator/](https://quorumproof.com/tools/workspace-mcp-quota-calculator/) | Estimate per-operation Workspace MCP API fan-out, `5,000/day` circuit breakers, and April 1 Scaled Tier overage exposure |
| **Live Domain Security Auditor** | [quorumproof.com/tools/domain-security-audit/](https://quorumproof.com/tools/domain-security-audit/) | Live DNS-over-HTTPS audit for DMARC, SPF, DNSSEC, CAA, and SMTP TLS-RPT with a locally verifiable SHA-256 receipt |
| **Spreadsheet Compare** | [quorumproof.com/tools/spreadsheet-compare/](https://quorumproof.com/tools/spreadsheet-compare/) | Compare Excel or CSV exports by a unique row key and identify added, removed, and changed rows in your browser |
| **Compare Two Lists** | [quorumproof.com/tools/compare-two-lists/](https://quorumproof.com/tools/compare-two-lists/) | Compare two pasted lists or Excel columns and count missing or extra copies of repeated invoice or roster IDs |
| **SPF Record Checker** | [quorumproof.com/tools/spf-checker/](https://quorumproof.com/tools/spf-checker/) | Look up the SPF TXT record for a sending domain and inspect the published sender rules and final `all` or `redirect` behavior |
| **DMARC Record Checker** | [quorumproof.com/tools/dmarc-checker/](https://quorumproof.com/tools/dmarc-checker/) | Look up the published DMARC policy, alignment settings, and reporting address |
| **Database End-of-Support Dates Registry** | [quorumproof.com/tools/database-end-of-support-dates/](https://quorumproof.com/tools/database-end-of-support-dates/) | Structured 2026-2027 End-of-Support deadlines for SQL Server, AWS RDS MySQL/PostgreSQL, MongoDB 7.0, Oracle 19c, and UKG |
| **OpenAPI 3.1 Specification** | [quorumproof.com/openapi.json](https://quorumproof.com/openapi.json) | Machine-readable schema for all public QuorumProof HTTP endpoints |

In the Spreadsheet Compare example, two invoice exports both total $175.00. Comparing by invoice ID finds a removed invoice, an added invoice, and a one-cent change on an existing invoice.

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

## Core Pre-Launch Verification Tracks & Technical Playbooks

- **ERP Cutover Reconciliation ([Service](https://quorumproof.com/services/erp-cutover-reconciliation/) &middot; [Dynamics GP to Business Central Checklist](https://quorumproof.com/blog/dynamics-gp-to-business-central-migration-parity/)):** Ten deterministic staging controls catching offsetting open-invoice errors, AR/AP subledger drift, and decimal rounding mismatches hidden by a balanced trial balance.
- **HCM Payroll Parallel Testing & EDI-834 Benefits Audits ([Service](https://quorumproof.com/services/hcm-payroll-edi834-audit/) &middot; [EDI-834 Ghost Dependent Guide](https://quorumproof.com/blog/benefits-edi-834-ghost-dependent-audit/)):** Employee-level gross-to-net parallel pay-run reconciliation and zero-egress HMAC-SHA256 PII tokenization inside your network boundary.
- **Multi-Engine Database Upgrade Parity ([PostgreSQL 16 to 18 Guide](https://quorumproof.com/blog/postgresql-upgrade-16-to-18-zero-downtime-parity/) &middot; [MongoDB 7.0 EOL Guide](https://quorumproof.com/blog/mongodb-7-end-of-life-aggregation-verification/) &middot; [AWS RDS Extended Support Math](https://quorumproof.com/blog/aws-rds-mysql-8-0-postgresql-14-extended-support-math/)):** Collation index checks, Decimal128 vs float aggregation tie-outs, backup restore drills, and SQL Server / Oracle parity proofs.
- **Enterprise AI Agent Governance ([Fail-Closed Ed25519 Mandates Guide](https://quorumproof.com/blog/fail-closed-ed25519-mandates-for-enterprise-agents/) &middot; [Managed Agent Runtime](https://quorumproof.com/services/managed-ai-agent-runtime/)):** External cryptographic permission enforcement and offline SHA-256 audit trails for production tool-calling agents.

## Contact & Security

- **Founder & Scope Inquiries:** `dillon@hello.quorumproof.com`
- **Engineering:** `engineering@quorumproof.com`
- **Security Disclosures:** `security@quorumproof.com` (see [`SECURITY.md`](../SECURITY.md))
- **Location:** Pittsburgh, PA (`https://quorumproof.com/about/`)
