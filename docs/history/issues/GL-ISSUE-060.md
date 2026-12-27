# GL-ISSUE-060 · [DEMO-03] [BE] 사전 제작 기사·대본·이미지의 로컬 등록과 중복 방지

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | JM-Na |
| 등록 | 2026-12-15 13:34:37 |
| 최종 변경 | 2026-12-16 12:48:39 |
| 종료 | 2026-12-16 12:48:39 · JM-Na |
| 담당 | JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 18건 |

## 연결된 기록

[GL-ISSUE-003](../issues/GL-ISSUE-003.md) · [GL-ISSUE-006](../issues/GL-ISSUE-006.md) · [GL-ISSUE-007](../issues/GL-ISSUE-007.md) · [GL-ISSUE-008](../issues/GL-ISSUE-008.md) · [GL-ISSUE-009](../issues/GL-ISSUE-009.md) · [GL-ISSUE-010](../issues/GL-ISSUE-010.md) · [GL-ISSUE-016](../issues/GL-ISSUE-016.md) · [GL-ISSUE-036](../issues/GL-ISSUE-036.md) · [GL-ISSUE-046](../issues/GL-ISSUE-046.md) · [GL-ISSUE-054](../issues/GL-ISSUE-054.md) · [GL-ISSUE-058](../issues/GL-ISSUE-058.md) · [GL-ISSUE-059](../issues/GL-ISSUE-059.md) · [GL-ISSUE-061](../issues/GL-ISSUE-061.md) · [GL-MR-011](../merge-requests/GL-MR-011.md) · [GL-MR-014](../merge-requests/GL-MR-014.md) · [GL-MR-015](../merge-requests/GL-MR-015.md) · [GL-MR-016](../merge-requests/GL-MR-016.md)

## 등록 내용

> **목표와 배경**
>
> 로컬에서 준비한 뉴스툰을 AI나 외부 수집 API 호출 없이 등록하고 배치 생성본과 동일한 피드에서 조회한다.
>
> **작업 범위**
>
> 기준 GL-ISSUE-058, 선행 GL-ISSUE-003 GL-ISSUE-006 GL-ISSUE-007. GL-ISSUE-008과 파일 검증·저장 규격을 공유하고 GL-ISSUE-009와 동일한 공개 처리를 사용한다. GL-ISSUE-059와 생성 출처 표기를 맞춘다. 로컬 전용 명령으로 seed/{policy|global-voices}/{key}/ 아래 article.json, storyboard.json(대본 규격 v1 전체), 01.jpg~04.jpg를 읽는다. 샘플 구조와 실행·재등록 절차를 문서화한다.
>
> **완료 조건**
>
> - [x] 기사 키·수정 차수·근거·저자·원문·이용 조건과 대본을 대조한다. 본편 JPEG 4장(1080×1920, sRGB, 각 1.5 MiB 이하)을 디코딩해 검사한다.
> - [x] 완료한 기사만 PREGENERATED로 저장한다. GL-ISSUE-010 공통 API로 읽을 수 있고 GMS 호출·비용·배치 성공 건수·시청 이벤트를 만들지 않는다.
> - [x] 재등록은 중복을 만들지 않는다. 이전 차수로 덮어쓰지 않고, 검증 실패 시 기존 공개본을 유지한다. 실패한 기사 파일을 정리하고 나머지 결과를 별도로 보고한다.
> - [x] 키·로컬 절대경로·전체 자료 묶음은 커밋하지 않는다. 빈 로컬 DB에서 재현할 최소 테스트 자료와 등록 결과 요약을 제공한다.
>
> **검증 방법**
>
> H2와 임시 폴더에서 국내·해외 각 1건을 두 번 등록하고 기사 수·컷 수·출처를 대조한다. 파일 누락·손상·규격 오류·근거 불일치·정정 실패를 재현한다.

## 참조된 커밋

`852ebc39d9a8`

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-16 12:48:39 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
