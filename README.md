# SekAI — Backend

세계관·AI(SekAI)의 **REST API 오케스트레이터**입니다. 인증·프로젝트·세계관 리소스를 담당하고, 생성 요청을 AI 추론 서버에 위임한 뒤 결과를 검증·영속화합니다.

## 역할

- 쿠키 세션 기반 인증 (Redis 세션 저장소)
- 프로젝트 및 세계관 리소스 CRUD — 시점·인물·세력·관계·티어표·법칙표·타임라인
- AI 추론 서버 호출 및 응답 검증·영속화 (동기 처리)

## 실행 정보

| 항목 | 값 |
|------|-----|
| 포트 | 8080 |
| 노드 | CPU |
| 의존 서비스 | PostgreSQL 16, Redis 7 |

## 문서

설계·컨벤션 문서는 [`Novel-SekAI/docs`](https://github.com/Novel-SekAI/docs)에 있습니다.

- `02-설계/API.md` — 클라이언트↔BE 계약
- `02-설계/DATA-MODEL.md` — 공통 데이터 모델
- `02-설계/AI-BE-CONTRACT.md` — BE↔AI 내부 계약
- `03-컨벤션/ENVIRONMENT.md` · `03-컨벤션/CONTAINER.md`
