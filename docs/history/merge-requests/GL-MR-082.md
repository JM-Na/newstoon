# GL-MR-082 · feat: 4컷 릴스 전환 모션·레이아웃 개선 및 메인 배경색 통일

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 병합 |
| 작성자 | Project-Bot-1 |
| 등록 | 2026-12-23 10:14:21 |
| 최종 변경 | 2026-12-23 10:52:28 |
| 병합 | 2026-12-23 10:52:27 · euiseon5895 |
| 노트 | 직접 작성 0건 · 자동 기록 4건 |
| 브랜치 | `87-home-background-color` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 스쿼시 결과 | `734d7f8287e0` |

## 연결된 기록

[GL-ISSUE-082](../issues/GL-ISSUE-082.md) · [GL-ISSUE-087](../issues/GL-ISSUE-087.md) · [GL-MR-078](../merge-requests/GL-MR-078.md)

## 등록 내용

> **변경**
>
> **1. 메인 화면 라이트 모드 배경색 통일 (GL-ISSUE-087)**
>
> - `frontend/src/index.css`의 `:root` 라이트 모드 `--background` 값을 `#eef1f5`에서 `#e6e8ec`으로 변경해 상단 흰색 네비게이션 바(`--paper: #fff`) 및 카드와의 경계를 명확히 하고, 4컷 릴스 화면(`.is-reader`)과 동일한 배경 톤으로 통일했습니다.
>
> **2. 4컷 릴스 전환 모션 추가 및 릴스·사이드 패널 레이아웃 개선 (GL-ISSUE-082)**
>
> - `ReelsViewer.vue`: 다음/이전 기사 전환 시 방향에 맞는 세로 슬라이드 모션(`reel-next` / `reel-prev`, 340ms) 적용 및 2:3 비율에 맞춘 데스크톱 릴스 크기 확대(최대 `650px × 1080px`), 상단 정렬, 기사 제목 `22px` 확대
> - `ComicPanelStage.vue`: 같은 기사 내 컷 전환 시 좌우 슬라이드+페이드 모션(`cut-next` / `cut-prev`, 220ms) 및 `prefers-reduced-motion: reduce` 대응, 릴스 이미지 `object-cover object-center` 적용
> - `RightContextPanel.vue` & `index.css`: 릴스 영역 배경 톤 통일, 사이드 패널 가로 폭 확대(`min(38vw, 480px)`), 폰트 크기 확대(제목 `24px` / 본문 `18.5px`), 상·하단 라인을 릴스 카드와 정렬
> - `frontend/test/reelNavigation.test.js`: 릴스 이미지 클래스(`object-cover`)에 맞게 테스트 갱신
>
> **관련 이슈**
>
> 관련 이슈 GL-ISSUE-087
> 관련 이슈 GL-ISSUE-082
>
> **검증**
>
> - `frontend/`에서 아래 명령 실행:
>   - `pnpm lint`: 통과
>   - `pnpm test`: 149 pass, 0 fail (3 skipped — 로컬 서버 실행 중)
>   - `pnpm build`: 통과 (`dist/assets/index-BYGLGT2W.css` 84.36 kB, `dist/assets/index-BC3ZnSq6.js` 314.79 kB)
> - `http://127.0.0.1:3000`에서 메인 화면 배경색 및 4컷 릴스 전환 모션·레이아웃 확인
> - 백엔드 변경 사항이 없어 백엔드 테스트는 생략함
>
> **검토할 부분**
>
> - 다크 모드(`:root.dark`)의 `--background: #11151c`는 기존 값을 유지했습니다.
> - 기존 GL-MR-078의 변경 사항을 CI 브랜치·제목 규칙에 맞는 본 MR로 통합했습니다.
> - API·DB 변경 없음.

## 파이프라인

[GL-CI-314252](../pipelines.md#ci-314252) `success` · [GL-CI-314238](../pipelines.md#ci-314238) `success` · [GL-CI-314218](../pipelines.md#ci-314218) `success`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `9f8a30ce8889` | euiseon5895 | feat(reels): add article/cut transition motion and refine reels & side panel layout (GL-ISSUE-082) |
| `b23ea3c7cd6c` | euiseon5895 | fix: 메인 화면 라이트 모드 배경색을 4컷 릴스 화면과 통일 |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-23 10:14:21 | `50d999780e80` | `af3208fcfa18` | `af3208fcfa18` |
| 2 | 2026-12-23 10:36:37 | `50d999780e80` | `a189ebddb665` | `a189ebddb665` `af3208fcfa18` `a68622590b4c` |
| 3 | 2026-12-23 10:48:43 | `4ab3f7ee8c3e` | `9f8a30ce8889` | `9f8a30ce8889` `b23ea3c7cd6c` |

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-23 10:52:27 | merged | euiseon5895 |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
