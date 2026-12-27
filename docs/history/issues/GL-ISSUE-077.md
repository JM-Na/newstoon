# GL-ISSUE-077 · [BE·FE] 기사별 RAG 질문에 GMS LLM 답변 연동

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | Project-Bot-2 |
| 등록 | 2026-12-21 11:34:44 |
| 최종 변경 | 2026-12-21 17:23:48 |
| 종료 | 2026-12-21 17:23:48 · JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 1건 |

## 연결된 기록

[GL-ISSUE-027](../issues/GL-ISSUE-027.md) · [GL-ISSUE-028](../issues/GL-ISSUE-028.md) · [GL-ISSUE-052](../issues/GL-ISSUE-052.md) · [GL-ISSUE-053](../issues/GL-ISSUE-053.md) · [GL-MR-066](../merge-requests/GL-MR-066.md)

## 등록 내용

> **목표와 배경**
>
> 현재 기사별 질문(`POST /api/toons/{toonId}/chat`)은 외부 AI 호출 없이 2~3글자 문자 조합 검색(`LocalEmbedding`)과 정규식 검증(`LocalAnswer`)으로 근거 문단 원문을 그대로 발췌한다.
> 이로 인해 다음과 같은 한계가 있다.
>
> - `"언제부터 시작이야?"`, `"쉽게 요약해 줘"`처럼 본문과 표현이 다른 자연어 질문의 의도를 파악하지 못하고 근거 부족으로 실패한다.
> - 기사 본문이나 연결된 `SUPPLEMENT`에 직접 없는 상위 개념·배경 지식을 질문해도 답변하지 못한다.
>
> 기존 키 없는 로컬 발췌(`LOCAL`) 기본 동작과 CI/테스트 호환성을 유지하면서, `NEWSTOON_CHAT_ENABLED=true`와 `NEWSTOON_CHAT_*` 설정이 주입된 환경에서는 **검색한 기사 본문·근거 문단과 사용자 질문을 함께 GMS LLM(`/chat/completions`)에 전달해 자연스러운 한국어 답변과 출처 인용을 생성**하도록 확장한다.
>
> **작업 범위**
>
> - 선행 이슈: GL-ISSUE-027, GL-ISSUE-028, GL-ISSUE-052, GL-ISSUE-053
> - **백엔드 (`backend/`)**
>   - `io.newstoon.ai.GmsChatClient`: `NEWSTOON_CHAT_ENABLED=true`일 때 `AiSettings.Purpose.CHAT` + `AiTextClient`로 GMS `/chat/completions` 호출 (토큰 예산 검사, 오류 시 `AiException`으로 502 처리)
>   - `io.newstoon.rag`: 공개 기사 원문/요약 + 검색된 근거 문단(매칭이 없을 때 해당 기사의 현재 근거 문단 폴백)을 프롬프트로 구성해 GMS 호출, 응답의 `[n]` 인용 번호와 실제 출처 목록(`citations`)을 일관되게 정합
>   - `NEWSTOON_CHAT_ENABLED` 미설정 또는 `false`일 때는 기존 `LocalAnswer`(`answerType: "LOCAL"`) 그대로 유지
> - **프론트엔드 (`frontend/`)**
>   - `frontend/src/readerChat.js`: `answerType: "GMS"` 응답 허용 (`citations`가 있으면 `"AI 답변"`, 배경 설명으로 출처가 없으면 `"AI 배경 설명"` 라벨 표시), `LOCAL` 검증 규칙 유지
> - **문서 및 테스트**
>   - GMS RAG 채팅 통합 테스트(로컬 모의 HTTP 서버 기반, 실제 키 불필요) 및 프론트엔드 단위 테스트 추가
>   - `docs/api/rag/chat.md`에 `GMS` 답변 형식과 활성화 설정 안내 추가
>
> **완료 조건**
>
> - `NEWSTOON_CHAT_ENABLED` 미설정(기본값) 시 기존 `ChatApiTest` 및 모든 로컬 발췌 동작이 외부 호출 0회로 그대로 통과한다.
> - `NEWSTOON_CHAT_ENABLED=true`와 `NEWSTOON_CHAT_*` 설정 시:
>   - 기사 본문·근거 문단과 질문을 함께 GMS 엔드포인트로 전송하고 `answerType: "GMS"`를 반환한다.
>   - 답변에 인용된 `[n]` 번호가 응답의 `citations`와 1부터 순차 일치한다.
>   - 근거 문단에 없는 배경 개념 질문도 `citations: []`와 함께 답변할 수 있다.
>   - 공급자 오류(4xx/5xx/빈 응답) 시 내부 오류를 노출하지 않고 `502 AI_UNAVAILABLE`을 반환한다.
> - 프론트엔드 `readerChat.js`가 `LOCAL`과 `GMS` 응답을 모두 정상 처리하고 잘못된 응답은 계속 거절한다.
>
> **검증 방법**
>
> - 백엔드: `backend/`에서 `.\mvnw.cmd verify` (신규 `GmsChatApiTest` 및 기존 `ChatApiTest` 포함)
> - 프론트엔드: `frontend/`에서 `pnpm test:chat` 및 `pnpm build`

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-21 17:23:48 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
