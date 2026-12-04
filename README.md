# Sky Logis (`skylogis-project`)

하이브리드 기업 환경(**하늘로지스, Sky Logis**)을 대상으로 클라우드·온프레미스 인프라 구축, 공격 시나리오 재현, 침해사고 대응(DFIR), AI 기반 로그 원인 분석 및 보안 조치를 수행하는 프로젝트 조직입니다.

## 핵심 운영 원칙
1. **모든 기준의 출발점은 `skylogis-docs`입니다.**
   - 네트워크 IP, 호스트 정보, 서비스 포트, 계정 체계 등 공통 기준은 [`skylogis-docs/00-ssot`](https://github.com/skylogis-project/skylogis-docs) 문서를 최우선으로 따릅니다.
2. **작업 전 최신화 (`git pull`)**
   - 인프라 변경이나 규칙 수정 시 `skylogis-docs`의 `main` 브랜치에 즉시 반영하며, 작업 시작 전 항상 최신 문서를 동기화합니다.
3. **코드와 문서는 유연하게 분리합니다.**
   - 세부 구현 코드는 파트별 저장소나 각자 편한 환경에서 개발하되, 변경된 기준 값과 최종 검증 산출물은 `skylogis-docs`에 기록합니다.
