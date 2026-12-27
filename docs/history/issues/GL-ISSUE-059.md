# GL-ISSUE-059 · [DEMO-02] [BE] MOCK 기본 실행과 관리자 GMS 배치 경로 분리

[협업 기록](../README.md) · [이슈 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | JM-Na |
| 등록 | 2026-12-15 13:34:07 |
| 최종 변경 | 2026-12-15 14:29:39 |
| 종료 | 2026-12-15 14:29:39 · JM-Na |
| 담당 | JM-Na |
| 노트 | 직접 작성 0건 · 자동 기록 18건 |

## 연결된 기록

[GL-ISSUE-007](../issues/GL-ISSUE-007.md) · [GL-ISSUE-008](../issues/GL-ISSUE-008.md) · [GL-ISSUE-009](../issues/GL-ISSUE-009.md) · [GL-ISSUE-017](../issues/GL-ISSUE-017.md) · [GL-ISSUE-025](../issues/GL-ISSUE-025.md) · [GL-ISSUE-027](../issues/GL-ISSUE-027.md) · [GL-ISSUE-033](../issues/GL-ISSUE-033.md) · [GL-ISSUE-036](../issues/GL-ISSUE-036.md) · [GL-ISSUE-052](../issues/GL-ISSUE-052.md) · [GL-ISSUE-053](../issues/GL-ISSUE-053.md) · [GL-ISSUE-054](../issues/GL-ISSUE-054.md) · [GL-ISSUE-055](../issues/GL-ISSUE-055.md) · [GL-ISSUE-058](../issues/GL-ISSUE-058.md) · [GL-ISSUE-060](../issues/GL-ISSUE-060.md) · [GL-MR-011](../merge-requests/GL-MR-011.md) · [GL-MR-012](../merge-requests/GL-MR-012.md)

## 등록 내용

> **목표와 배경**
>
> 평소와 CI에서는 키 없이 개발하고, 관리자가 명시적으로 실행한 시연 배치만 GMS를 호출한다. 사전 제작은 실행 모드가 아닌 콘텐츠 출처로 관리한다.
>
> **작업 범위**
>
> 기준 GL-ISSUE-058, 선행 GL-ISSUE-052 및 GL-ISSUE-053의 호환표. GL-ISSUE-007 대본과 GL-ISSUE-008 이미지가 공통으로 사용할 모드 선택과 설정 검증을 구현한다. 모의 입력·응답은 로컬로 고정한다. 실제 모델 호출 구현은 각 기능에서 담당한다. GL-ISSUE-009 GL-ISSUE-017 GL-ISSUE-055에 실행 모드와 차단 사유를 전달할 계약을 제공한다.
>
> **완료 조건**
>
> - [x] 기본 MOCK, 예약 실행 및 애플리케이션 기동 시 생성 Job 자동 시작은 꺼져 있다. 환경에 키만 있어도 유료 호출이 열리지 않는다.
> - [x] GMS는 서버 허용 설정과 관리자 실행 요청이 모두 필요하다. 모델·주소·키·실행 한도 누락은 전송 전에 거부하고 요청 본문으로 주소·키를 받지 않는다.
> - [x] 실행 모드와 생성 출처(PREGENERATED, GMS, 선택적 LOCAL)를 분리한다. MOCK은 검증 전용이며 공개·실사용량에서 제외한다. LOCAL 미구현 시 명시적으로 거부한다.
> - [x] 일반 피드·챗봇·색인·스타일 요청에서 GMS 호출이 발생하지 않는다. 실패 시 다른 공급자나 사전 제작물로 대체하지 않는다.
>
> **검증 방법**
>
> 키 없는 기동, 환경에 키만 있는 상태, 허용되지 않은 실행과 모드 혼합, 설정 누락을 검사한다. 허용 경로도 루프백 서버만 사용해 호출 대상을 확인한다. 실제 키와 호출 예산은 사용하지 않는다.

## 참조된 커밋

`9f5286a70260`

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-15 14:29:39 | closed | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
