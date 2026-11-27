# Security Policy

## Reporting a Vulnerability

Please report security issues affecting `quorumproof.com` or public QuorumProof tools directly to **`security@quorumproof.com`**.

- Include reproduction steps, affected endpoint or check, and observed impact.
- Do not test against third-party domains without authorization.
- Public verification endpoints run strictly read-only over public DNS/HTTP metadata and store zero customer credentials or private records.

## Cryptographic Verification

QuorumProof evidence bundles are canonicalized using RFC-8785 sorted compact JSON, hashed with SHA-256, and signed with detached Ed25519 keys so any team or auditor can verify integrity completely offline.
