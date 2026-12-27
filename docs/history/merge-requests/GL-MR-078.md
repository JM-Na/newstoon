# GL-MR-078 · feat(reels): 4컷 릴스 전환 모션 추가 및 릴스·사이드 패널 레이아웃 개선 (GL-ISSUE-082)

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 종료 |
| 작성자 | Project-Bot-1 |
| 등록 | 2026-12-22 17:33:36 |
| 최종 변경 | 2026-12-23 10:36:50 |
| 종료 | 2026-12-23 10:36:50 · Project-Bot-1 |
| 노트 | 직접 작성 0건 · 자동 기록 1건 |
| 브랜치 | `feat/82-reels-motion-layout` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 병합 여부 | 이 MR은 병합되지 않고 종료됐습니다. |

## 연결된 기록

[GL-ISSUE-082](../issues/GL-ISSUE-082.md) · [GL-MR-082](../merge-requests/GL-MR-082.md)

## 등록 내용

> 관련 이슈 GL-ISSUE-082
>
> **변경 내용**
>
> - **4컷 릴스 전환 모션 추가**
>   - `ReelsViewer.vue`: 다음/이전 기사 전환 시 방향에 맞는 세로 슬라이드 모션(`reel-next` / `reel-prev`, 340ms) 적용 (버튼·터치 스와이프·휠·키보드·자동 넘김 모두 대응)
>   - `ComicPanelStage.vue`: 같은 기사 내 컷 전환 시 좌우 슬라이드+페이드 모션(`cut-next` / `cut-prev`, 220ms) 적용
>   - `prefers-reduced-motion: reduce` 접근성 대응
> - **릴스 뷰어 및 사이드 패널 레이아웃 개선**
>   - `ReelsViewer.vue`: 2:3 비율에 맞춘 데스크톱 릴스 크기 확대(최대 `650px × 1080px`), 상단 정렬, 상단 기사 제목 `22px` 확대, 카드 그림자 정리
>   - `ComicPanelStage.vue`: 릴스 이미지를 `object-cover object-center`로 채워 여백 제거
>   - `RightContextPanel.vue` & `index.css`: 릴스 영역 전체 배경 톤 통일, 사이드 패널 가로 폭 확대(`min(38vw, 480px)`), 폰트 크기 확대(제목 `24px` / 본문 `18.5px`), 사이드 패널 상·하단 라인을 릴스 카드와 일치시킴
> - **테스트 갱신**: `frontend/test/reelNavigation.test.js`의 릴스 이미지 클래스를 `object-cover`에 맞게 갱신
>
> **검증**
>
> - `pnpm test:reels`: 27 / 27 통과
> - `pnpm build`: 정상 빌드 확인

## 파이프라인

[GL-CI-313874](../pipelines.md#ci-313874) `failed`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `a68622590b4c` | euiseon5895 | feat(reels): add article/cut transition motion and refine reels & side panel layout (GL-ISSUE-082) |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-22 17:33:36 | `50d999780e80` | `a68622590b4c` | `a68622590b4c` |

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-23 10:36:50 | closed | Project-Bot-1 |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
