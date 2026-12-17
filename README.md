# DEVJUN

Enterprise AI Transformation (AX) & SI/SM Engineering — MCP gateways, resilient LLM routing, and verifiable backend pipelines.

엔터프라이즈 AI 전환(AX) 및 시스템 통합·운영(SI/SM)을 수행하는 **데브준(DEVJUN)**의 공개 기술 레퍼런스 허브입니다.

## Open-Source Reference Kits

- **[llm-routing-guardrails](https://github.com/DEVJUN-LAB/llm-routing-guardrails)** — Zero-dependency Python 3.11+ reference kit and CLI (`llm-guardrails`) for tier-based multi-provider LLM fallback, circuit breaking, idle-aware SSE streaming, deterministic egress JSON/PII/citation checks, and MCP ACI tool-budget linting.
- **[mcp-stateless-security-kit](https://github.com/DEVJUN-LAB/mcp-stateless-security-kit)** — Zero-dependency Python 3.11+ security kit and CLI (`mcp-sec`) for stateless MCP gateways: SHA-256 skill rug-pull pinning, strict Origin/HMAC validation, default-deny RBAC/HITL policy, and hash-chained audit logs.

## Reference Architecture & Engineering Notes

- **[Enterprise MCP & AI Agent Architecture Guide](https://devjun.net/enterprise-mcp-architecture-guide/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub)** — ACI, MCP, and A2A 3-layer separation, Stateless Streamable HTTP, Gateway/OTel/Eval guardrails, and adoption limits.
- **[MCP Security: Skill Rug-Pull, AuthZ & Stateless Architecture](https://devjun.net/super-mcp-security-ep2-skill-rugpull-authz-stateless/?utm_source=github&utm_medium=profile&utm_campaign=mcp_sec)** — Blocking remote skill mutations, authorization boundaries, and multi-replica stateless HTTP design.
- **[Production MCP Tool Design (ACI & Code Mode)](https://devjun.net/production-mcp-aci-code-mode-skill-md-guide/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub)** — Scenario-driven ACI tool consolidation, schema token control, and progressive `SKILL.md` disclosure.
- **[Multi-Provider LLM Routing Gateway](https://devjun.net/multi-provider-llm-routing-gateway/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub)** — 429 burst fallback, idle vs total stream timeouts, and HTTP 200 degradation recovery.

## Contact

- Website: https://devjun.net
- Email: devjun@devjun.net
- Business Registration (KR): 207-08-96592 (데브준)
