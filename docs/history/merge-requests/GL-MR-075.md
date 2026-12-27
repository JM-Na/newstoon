# GL-MR-075 · fix(batch): INVALID_RESPONSE로 실패한 기사 교착 방지 및 다음 적격 기사 스킵 처리

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | Project-Bot-1 |
| 등록 | 2026-12-22 16:16:00 |
| 최종 변경 | 2026-12-22 17:20:10 |
| 종료 | 2026-12-22 17:20:10 · JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 3건 |
| 브랜치 | `fix/batch-skip-invalid-response` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 병합 여부 | 이 MR은 병합되지 않고 종료됐습니다. |

## 연결된 기록

[GL-ISSUE-084](../issues/GL-ISSUE-084.md) · [GL-MR-076](../merge-requests/GL-MR-076.md)

## 등록 내용

> **변경 내용**
>
> - `GmsRunGuard.hasInvalidResponse(long executionId)` 추가
> - `NewsToonCreateJob`의 `collect` 단계에서 이전 GMS 실행이 `INVALID_RESPONSE`(재실행 불가, `NOT_RETRYABLE`)로 종료된 기사는 `RETRY_REQUIRED` 교착을 일으키지 않고 `skip.INVALID_RESPONSE`로 건너뛴 뒤 다음 적격 기사를 선택하도록 수정
>
> **배경**
>
> - `storyboard` 단계에서 `UNSUPPORTED_NUMBER` 등 `INVALID_RESPONSE`로 실패한 기사에 대해 `retry` API는 `409 NOT_RETRYABLE`을 반환하는 반면, 새 배치 실행은 `collect: RETRY_REQUIRED`로 차단되어 다음 기사로 진행할 수 없던 교착 상태 해결
>
> **검증**
>
> - `.\mvnw.cmd -B -ntp "-Dtest=NewsToonCreateJobTest,BatchExecutionApiTest" test` (28건 통과)
> - 실제 `GLOBAL_VOICES` GMS 배치 연속 실행으로 7편 정상 게시(`PUBLISHED`) 확인

## 파이프라인

[GL-CI-313777](../pipelines.md#ci-313777) `failed`

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-22 16:16:00 | `97eface5a820` | `ad560c974748` | `ad560c974748` |
| 2 | 2026-12-22 17:20:08 | `98b4aa3763f2` | `98b4aa3763f2` | 없음 |

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-22 17:20:10 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
