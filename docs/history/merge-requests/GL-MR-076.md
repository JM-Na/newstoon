# GL-MR-076 · fix: GMS 무효 응답으로 실패한 기사를 건너뛰고 다음 기사 생성

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 병합 |
| 작성자 | JM-Na |
| 등록 | 2026-12-22 17:15:26 |
| 최종 변경 | 2026-12-22 17:19:49 |
| 병합 | 2026-12-22 17:19:49 · JM-Na |
| 담당 | JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 2건 |
| 브랜치 | `84-batch-skip-invalid-response` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 스쿼시 결과 | `98b4aa3763f2` |

## 연결된 기록

[GL-ISSUE-084](../issues/GL-ISSUE-084.md) · [GL-MR-075](../merge-requests/GL-MR-075.md) · [GL-MR-077](../merge-requests/GL-MR-077.md)

## 등록 내용

> **변경**
>
> GL-MR-075의 원작자 변경을 보존해 형식 검사를 충족하는 브랜치로 옮기고 회귀 테스트를 추가했습니다.
>
> **관련 이슈**
>
> 관련 이슈 GL-ISSUE-084
>
> **검증**
>
> NewsToonCreateJobTest 20건 통과. 모의 응답으로 무효 기사 제외와 다음 기사 게시를 확인했습니다. 유료 API는 호출하지 않았습니다.
>
> **검토할 부분**
>
> 다른 실패 원인에 대한 재실행 보호를 유지했습니다. 기존 GL-MR-075는 대체 MR 병합 후 닫습니다.
>
> 관련 이슈 GL-ISSUE-084

## 파이프라인

[GL-CI-313838](../pipelines.md#ci-313838) `success`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `44c3af6b224a` | JM-Na | chore: 공지와 문서 통합 후 최신 main 반영 |
| `bcefdd7fa4bf` | JM-Na | test: 무효 응답 기사 건너뛰기와 다음 기사 게시 검증 |
| `bcdea05c38d8` | euiseon5895 | fix(batch): skip prior INVALID_RESPONSE articles instead of deadlocking on RETRY_REQUIRED |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-22 17:15:26 | `1a13113db568` | `44c3af6b224a` | `44c3af6b224a` `bcefdd7fa4bf` `bcdea05c38d8` |

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-22 17:19:49 | merged | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
