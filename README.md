# LLM Governance Matrix

An **ISO/IEC 42001:2023** AI governance, gap assessment, and Statement of Applicability (SoA) repository for an internal HR / policy Q&A assistant (`qwen3:8b` baseline with hosted `qwen/qwen3.8-27b` evaluation tracking via Groq), cross-walked against **NIST AI RMF** and **EU AI Act** transparency requirements.

## Repository Layout

- `README.md` — Scope, architecture overview, and CI evidence link.
- `.gitignore` — Excludes scratch logs, caches, and `.env` secrets.
- `docs/audit_report.md` — Morning evaluation summary (Ollama `qwen3:8b` baseline, redaction gate, and Groq live run notes).
- `docs/soa_and_crosswalk.md` — Statement of Applicability (SoA) and 38-control Annex A crosswalk mapping NIST AI RMF & EU AI Act.
- `registers/risk_matrix.csv` — Risk-scoring matrix.
- `registers/corrective_actions.csv` — Corrective Action Plan (CAP).
- `registers/nonconformities.csv` — Nonconformity log.

## CI Evidence Integration

Automated fail-closed policy-gate execution and raw `audit_log*.json` evidence artifacts live in [esh26/llm-redteam-audit-kit](https://github.com/esh26/llm-redteam-audit-kit).
