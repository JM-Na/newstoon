# GL-ISSUE-009 · [CORE-08] [BE] 뉴스툰 생성 Spring Batch 통합

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | JM-Na |
| 등록 | 2026-12-11 14:34:25 |
| 최종 변경 | 2026-12-18 12:21:54 |
| 종료 | 2026-12-18 12:21:54 · JM-Na |
| 담당 | JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 23건 |

## 연결된 기록

[GL-ISSUE-010](../issues/GL-ISSUE-010.md) · [GL-ISSUE-016](../issues/GL-ISSUE-016.md) · [GL-ISSUE-017](../issues/GL-ISSUE-017.md) · [GL-ISSUE-052](../issues/GL-ISSUE-052.md) · [GL-ISSUE-054](../issues/GL-ISSUE-054.md) · [GL-ISSUE-055](../issues/GL-ISSUE-055.md) · [GL-ISSUE-058](../issues/GL-ISSUE-058.md) · [GL-ISSUE-059](../issues/GL-ISSUE-059.md) · [GL-ISSUE-060](../issues/GL-ISSUE-060.md) · [GL-MR-008](../merge-requests/GL-MR-008.md) · [GL-MR-011](../merge-requests/GL-MR-011.md) · [GL-MR-012](../merge-requests/GL-MR-012.md) · [GL-MR-013](../merge-requests/GL-MR-013.md) · [GL-MR-014](../merge-requests/GL-MR-014.md) · [GL-MR-015](../merge-requests/GL-MR-015.md) · [GL-MR-016](../merge-requests/GL-MR-016.md) · [GL-MR-017](../merge-requests/GL-MR-017.md) · [GL-MR-018](../merge-requests/GL-MR-018.md)

## 등록 내용

> **목표와 배경**
>
> 뉴스툰 생성 Spring Batch 통합 작업을 완료한다.
>
> **작업 범위**
>
> 수집·대본·이미지·저장을 Spring Batch에 연결하고 공급원별 처리 결과를 기록한다.
>
> GL-ISSUE-058 시연 기준에 따라 GL-ISSUE-059의 MOCK을 기본으로 사용하고 기동 시 자동 실행과 스케줄은 끈다. GL-ISSUE-017에서 명시한 관리자 GMS 실행만 GL-ISSUE-055 한도를 적용한다. 정책브리핑과 Global Voices를 모두 지원하되 선택한 공급원에서 이용 조건·중복·정정을 먼저 확인한 뒤, 한 실행에서 적격 기사 최대 1건만 대본 1회와 본편 이미지 4장으로 처리한다. GL-ISSUE-060과 네 컷 검증·공개 처리를 공유한다.
>
> **선행 작업**
>
> - CORE-05 기사 이용 조건 판정과 중복·정정 확인
> - CORE-06 기사 근거를 연결한 기승전결 대본 생성
> - CORE-07 1080×1920 컷 이미지 생성·로컬 저장
>
> **완료 조건**
>
> - [x] 네 컷이 완성된 결과만 공개한다. 같은 입력으로 재실행해도 중복이 없고 정정 생성에 실패하면 기존 공개본이 유지된다.
>
> - [x] 후보가 없으면 생성 호출 0회와 건너뛴 이유를 남긴다. 표지와 참고문헌은 추가로 생성하지 않는다.
> - [x] MOCK은 격리된 검증 결과만 남긴다. 실제 실행만 GMS로 표시하고, 실패·한도 초과 시 추가 유료 호출이나 시드 대체 없이 중단한다. 사용량은 GL-ISSUE-054와 연결한다.
>
> **검증 방법**
>
> 외부 키 없이 샘플로 실행한 뒤 중복 재실행·수정 지연·일부 작업 실패를 확인한다.
>
> 두 공급원을 별도 실행해 적격 0건·복수 건과 3번째 컷 실패를 재현한다. 중복·정정과 공개본 보존, 전송 횟수를 모의 서버로 대조한다.

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-18 12:21:54 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
