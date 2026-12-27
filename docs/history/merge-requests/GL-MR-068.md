# GL-MR-068 · feat(auth): 환경변수 기반 초기 관리자 계정 자동 생성 추가

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | Project-Bot-1 |
| 등록 | 2026-12-22 09:39:02 |
| 최종 변경 | 2026-12-22 11:56:08 |
| 종료 | 2026-12-22 11:56:08 · JM-Na |
| 노트 | 직접 작성 1건 · 자동 기록 5건 |
| 브랜치 | `feat/admin-bootstrap` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 병합 여부 | 이 MR은 병합되지 않고 종료됐습니다. |

## 연결된 기록

[GL-ISSUE-080](../issues/GL-ISSUE-080.md) · [GL-MR-070](../merge-requests/GL-MR-070.md)

## 등록 내용

> **변경 내용**
>
> - `NEWSTOON_ADMIN_EMAIL`, `NEWSTOON_ADMIN_PASSWORD`(선택: `NEWSTOON_ADMIN_NICKNAME`, 기본값 `관리자`) 환경변수가 모두 설정된 경우, 서버 기동 시 해당 이메일 계정이 없을 때 `ADMIN` 계정을 자동 생성하는 `AdminBootstrap` 추가
> - 기존 계정이 이미 존재하면 권한과 비밀번호를 덮어쓰지 않음
> - `UserMapper.insertAdmin` 추가
> - `AdminBootstrapTest` 추가 및 `docs/api/auth.md` 문서 업데이트
>
> **검증**
>
> - `.\mvnw.cmd -B -ntp "-Dtest=AdminBootstrapTest,AuthApiTest" test` (14건 통과)

## 파이프라인

[GL-CI-313545](../pipelines.md#ci-313545) `failed` · [GL-CI-313455](../pipelines.md#ci-313455) `failed` · [GL-CI-313450](../pipelines.md#ci-313450) `failed`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `a6eba53592b6` | euiseon5895 | docs: document local admin account setup in README |
| `211f48791c93` | euiseon5895 | feat(auth): bootstrap initial admin account from environment variables |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-22 09:39:02 | `0f45b9cc3178` | `4907204fecc0` | `4907204fecc0` |
| 2 | 2026-12-22 09:47:40 | `0f45b9cc3178` | `0511667483c0` | `0511667483c0` `4907204fecc0` |
| 3 | 2026-12-22 11:34:52 | `ae0e69f57812` | `a6eba53592b6` | `a6eba53592b6` `211f48791c93` |

## 댓글과 검토 기록

### 2026-12-22 11:56:07 · JM-Na

> 원본 두 커밋 `211f487`, `a6eba53`을 그대로 사용한 GL-MR-070이 `main`에 병합되어 이 MR은 중복으로 종료합니다. 브랜치명 규칙을 맞추기 위해 대체 MR로 진행했습니다. 병합 커밋은 `4b11beb7`입니다.

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-22 11:56:08 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
