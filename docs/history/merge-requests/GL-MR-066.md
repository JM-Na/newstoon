# GL-MR-066 · feat: 기사별 RAG 질문에 GMS LLM 답변 연동

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 병합 |
| 작성자 | Project-Bot-1 |
| 등록 | 2026-12-21 15:13:42 |
| 최종 변경 | 2026-12-21 17:23:48 |
| 병합 | 2026-12-21 17:23:48 · JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 1건 |
| 브랜치 | `77-gms-rag-chat` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 스쿼시 결과 | `37173d1e1f1a` |

## 연결된 기록

[GL-ISSUE-077](../issues/GL-ISSUE-077.md) · [GL-MR-067](../merge-requests/GL-MR-067.md)

## 등록 내용

> **변경**
>
> 기존 기사별 질문(`POST /api/toons/{toonId}/chat`)의 기본 로컬 발췌(`LOCAL`) 동작과 CI/테스트 호환성을 유지하면서, `NEWSTOON_CHAT_ENABLED=true`와 `NEWSTOON_CHAT_*` 설정 시 현재 기사의 본문·근거 문단과 사용자 질문을 함께 GMS LLM(`/chat/completions`)에 전달해 자연스러운 한국어 답변과 출처 인용을 생성하도록 확장했습니다.
>
> - **백엔드 (`backend/`)**: `GmsChatClient`, `GmsChatAnswerer`, `ArticleRetrieval.searchForGms()`, `PassageIndex`/`PassageMapper` 기사 본문 조회, `ChatService` 모드 분기, `GmsChatApiTest` 추가
> - **프론트엔드 (`frontend/`)**: `readerChat.js`에 `answerType: "GMS"` 지원(`AI 답변` / `AI 배경 설명` 라벨) 및 타임아웃 30초 조정, `chat.test.js` 단위 테스트 추가
> - **문서 (`docs/api/rag/chat.md`)**: GMS 활성화 설정 및 응답 형식 안내 추가
>
> **관련 이슈**
>
> 관련 이슈 GL-ISSUE-077
>
> **검증**
>
> - 백엔드: `.\mvnw.cmd -o -B -ntp verify` — **363/363 통과** (`ChatApiTest` 8, `GmsChatApiTest` 3, `ArticleRetrievalTest` 6 포함)
> - 프론트엔드: 전체 10개 테스트 스위트(`test:feed` ~ `test:variants`) 및 `pnpm build` — **전체 통과**
> - 실호출 확인: 로컬 `application-local.yml`(Git 무시)로 SSAFY GMS(`gpt-4o-mini`) 자연어 복합 질문(`[1][2]` 인용), 미기재 날짜 추측 차단, 기사 밖 배경 설명(`citations: []`) 3종 확인
>
> **검토할 부분**
>
> - `NEWSTOON_CHAT_ENABLED` 기본값은 `false`이므로 기존 로컬/CI/시연 환경에서는 외부 호출 없이 `answerType: "LOCAL"`로 동일하게 동작합니다.
> - DB 스키마 변경은 없습니다.

## 파이프라인

[GL-CI-313165](../pipelines.md#ci-313165) `success`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `37173d1e1f1a` | euiseon5895 | feat: 기사별 RAG 질문에 GMS LLM 답변 연동 |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-21 15:13:42 | `9a1b91fc639b` | `37173d1e1f1a` | `37173d1e1f1a` |

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-21 17:23:48 | merged | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
