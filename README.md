# DEVJUN

백엔드 시스템 구축·운영(SI/SM)과 엔터프라이즈 AI 인프라(AX) 전환을 다루는 데브준(DEVJUN) 기술 저장소입니다. 실제 서비스 환경에서 마주친 LLM 게이트웨이 장애, MCP 보안 경계, 입력·출력 검증 코드를 Python 표준 라이브러리 기반으로 정리해 공개합니다.

## Repositories

- [llm-routing-guardrails](https://github.com/DEVJUN-LAB/llm-routing-guardrails): 429 폴백 라우터, 청크 단위 SSE 스트림 타임아웃 분리, `HTTP 200` 불량 JSON 차단, MCP 도구 스키마 린터 (`llm-guardrails` CLI 포함)
- [mcp-stateless-security-kit](https://github.com/DEVJUN-LAB/mcp-stateless-security-kit): Stateless HTTP MCP 게이트웨이용 SHA-256 스킬 해시 고정(`mcp-sec` CLI), Origin/HMAC 토큰 검증, 기본 거부 RBAC 및 해시 체인 감사 로그

## Architecture Notes (`devjun.net`)

- [Enterprise MCP & AI Agent Architecture Guide](https://devjun.net/enterprise-mcp-architecture-guide/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub): ACI·MCP·A2A 계층 분리, Stateless Streamable HTTP 전환, Gateway/Eval 배치 기준
- [MCP Security: Skill Rug-Pull, AuthZ & Stateless Architecture](https://devjun.net/super-mcp-security-ep2-skill-rugpull-authz-stateless/?utm_source=github&utm_medium=profile&utm_campaign=mcp_sec): 원격 스킬 변경(Rug-pull) 차단과 멀티 워커 환경 인가 경계 설계
- [Production MCP Tool Design (ACI & Code Mode)](https://devjun.net/production-mcp-aci-code-mode-skill-md-guide/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub): 시나리오 단위 도구 통합 및 스키마 토큰 점유 억제 기준
- [Multi-Provider LLM Routing Gateway](https://devjun.net/multi-provider-llm-routing-gateway/?utm_source=github&utm_medium=profile&utm_campaign=mcp_hub): 다중 프로바이더 장애 전환과 스트리밍 타임아웃 트레이드오프

## Contact

- Web: https://devjun.net
- Email: devjun@devjun.net
- 사업자등록번호: 207-08-96592 (데브준)
