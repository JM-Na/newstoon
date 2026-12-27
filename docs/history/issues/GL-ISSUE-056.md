# GL-ISSUE-056 · [AI-05] [BE] 관리자 GMS 실행별 사용량·호출 한도·기사별 비용 조회 API

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | JM-Na |
| 등록 | 2026-12-15 11:07:01 |
| 최종 변경 | 2026-12-20 18:06:09 |
| 종료 | 2026-12-20 18:06:09 · JM-Na |
| 담당 | JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 12건 |

## 연결된 기록

[GL-ISSUE-011](../issues/GL-ISSUE-011.md) · [GL-ISSUE-016](../issues/GL-ISSUE-016.md) · [GL-ISSUE-036](../issues/GL-ISSUE-036.md) · [GL-ISSUE-043](../issues/GL-ISSUE-043.md) · [GL-ISSUE-052](../issues/GL-ISSUE-052.md) · [GL-ISSUE-054](../issues/GL-ISSUE-054.md) · [GL-ISSUE-055](../issues/GL-ISSUE-055.md) · [GL-ISSUE-057](../issues/GL-ISSUE-057.md) · [GL-ISSUE-058](../issues/GL-ISSUE-058.md) · [GL-MR-011](../merge-requests/GL-MR-011.md) · [GL-MR-051](../merge-requests/GL-MR-051.md) · [GL-MR-052](../merge-requests/GL-MR-052.md)

## 등록 내용

> **목표와 배경**
>
> GL-ISSUE-058 기준으로 관리자가 실제 시연 실행과 기사별 사용량을 대조한다. GL-ISSUE-043의 이용자 통계와 GL-ISSUE-016의 배치 상태는 독립적으로 유지한다.
>
> **작업 범위**
>
> 1차 구현 및 GL-ISSUE-036 이후 진행한다. GL-ISSUE-011의 관리자 권한, GL-ISSUE-054 시도 기록과 GL-ISSUE-055 실행 한도를 사용한다. GET /api/admin/ai/usage는 from, to, executionId, purpose, provider, model, articleId, groupBy를 지원한다. 한국시간 양끝 날짜 포함, 기간·페이지 크기 제한과 고정 정렬을 적용하고 일·기사·모델·용도·실행별로 조회한다.
>
> 요약과 페이지가 실제 전송·실패·재시도, 토큰, 이미지 장수, 단위별 추정 비용과 미확인·차단 건수를 구분한다. 기사 저장 전 실패도 집계한다. 실행별로 허용량·사용량·남은 호출 수와 차단 사유를 제공한다. 일일 예약·정산 API는 이번 범위에서 제외한다.
>
> **완료 조건**
>
> - [x] 비로그인 401, 권한 없음 403, 잘못된 기간·그룹은 400으로 처리한다. 키·질의·기사 원문·공급자 오류 전문은 노출하지 않는다.
> - [x] PREGENERATED 등록, MOCK과 LOCAL은 GMS 실적에 섞이지 않는다. 단가가 없으면 미확인으로 제공한다.
> - [x] 실행 ID로 기사 저장 전 실패와 컷별 시도를 추적한다. 필터와 페이지가 실행 한도를 바꾸지 않으며 합계는 GL-ISSUE-054와 일치한다.
>
> **검증 방법**
>
> H2로 날짜 경계, 혼합 출처·단위, 실패·재시도, 기사 미저장과 단가 누락을 재현한다. 빈 결과와 차단 상태를 포함한 응답 예시를 GL-ISSUE-057과 공유한다.

## 참조된 커밋

`95962af5bf34`

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-20 18:06:09 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
