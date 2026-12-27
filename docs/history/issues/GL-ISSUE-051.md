# GL-ISSUE-051 · [FE] 프론트엔드 단독 실행용 로컬 프로토타입 서버

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | euiseon5895 |
| 등록 | 2026-12-11 16:12:57 |
| 최종 변경 | 2026-12-11 17:50:51 |
| 종료 | 2026-12-11 17:50:51 · JM-Na |
| 담당 | euiseon5895 |
| 노트 | 직접 작성 0건 · 자동 기록 2건 |

## 연결된 기록

[GL-MR-002](../merge-requests/GL-MR-002.md)

## 등록 내용

> **목표와 배경**
>
> Spring Boot 백엔드 API 통합 전 단계에서 프론트엔드 전체 기능(독자/관리자 인증, 프로필 수정, AI 기사질문, 화풍 각색)을 단독 실행·시연할 수 있도록 로컬 Express 프로토타입 서버를 제공한다.
>
> **작업 범위**
>
> - `frontend/server.js`, `frontend/LOCAL_SETUP.md`, `frontend/.env.example`
> - 인메모리 세션 기반 독자·관리자 인증/프로필/비밀번호/탈퇴 엔드포인트 (`/api/user/*`, `/api/admin/*`)
> - Gemini API 기반 기사 문맥 Q&A (`/api/chat`) 및 화풍 리믹스 (`/api/remix`) 엔드포인트
> - Vite 개발 미들웨어 및 프로덕션 정적 서빙 통합
>
> **완료 조건**
>
> - [x] 백엔드 미연결 상태에서도 `frontend/` 단독 실행 및 Vite 프로덕션 빌드(`pnpm build`)가 정상 동작한다.
>
> **검증 방법**
>
> `frontend/`에서 `pnpm install --frozen-lockfile` 및 `pnpm build` 성공 여부를 확인하고, `LOCAL_SETUP.md` 가이드를 대조한다.

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-11 17:50:51 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
