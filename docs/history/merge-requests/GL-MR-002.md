# GL-MR-002 · feat: 프론트엔드 초기 UI 및 로컬 프로토타입 반영

[협업 기록](../README.md) · [MR 목록](README.md)

| 기록 | GitLab 당시 상태 |
| --- | --- |
| 상태 | 병합 |
| 작성자 | euiseon5895 |
| 등록 | 2026-12-11 16:23:15 |
| 최종 변경 | 2026-12-11 17:50:52 |
| 병합 | 2026-12-11 17:50:51 · JM-Na |
| 담당 | euiseon5895 |
| 노트 | 직접 작성 5건 · 자동 기록 9건 |
| 브랜치 | `12-frontend-initial-ui` → `main` |
| 검토 요청 대상 | 없음 |
| 명시적 승인 기록 | 없음 |
| 스쿼시 결과 | `c8c9cd113ca3` |

## 연결된 기록

[GL-ISSUE-012](../issues/GL-ISSUE-012.md) · [GL-ISSUE-013](../issues/GL-ISSUE-013.md) · [GL-ISSUE-014](../issues/GL-ISSUE-014.md) · [GL-ISSUE-015](../issues/GL-ISSUE-015.md) · [GL-ISSUE-020](../issues/GL-ISSUE-020.md) · [GL-ISSUE-021](../issues/GL-ISSUE-021.md) · [GL-ISSUE-022](../issues/GL-ISSUE-022.md) · [GL-ISSUE-028](../issues/GL-ISSUE-028.md) · [GL-ISSUE-030](../issues/GL-ISSUE-030.md) · [GL-ISSUE-032](../issues/GL-ISSUE-032.md) · [GL-ISSUE-034](../issues/GL-ISSUE-034.md) · [GL-ISSUE-035](../issues/GL-ISSUE-035.md) · [GL-ISSUE-039](../issues/GL-ISSUE-039.md) · [GL-ISSUE-041](../issues/GL-ISSUE-041.md) · [GL-ISSUE-044](../issues/GL-ISSUE-044.md) · [GL-ISSUE-045](../issues/GL-ISSUE-045.md) · [GL-ISSUE-047](../issues/GL-ISSUE-047.md) · [GL-ISSUE-048](../issues/GL-ISSUE-048.md) · [GL-ISSUE-049](../issues/GL-ISSUE-049.md) · [GL-ISSUE-050](../issues/GL-ISSUE-050.md) · [GL-ISSUE-051](../issues/GL-ISSUE-051.md)

## 등록 내용

> **변경**
>
> - 기존 초기 스캐폴드 상태였던 `frontend/` 폴더를 구현된 Vue 3.5 + Vite 8 + Tailwind CSS 4 프론트엔드 전체 코드 및 로컬 프로토타입 서버(`server.js`)로 교체했습니다.
> - 소스 코드는 일절 수정하지 않고 원본 그대로 반영했으며, GitLab CI(`pnpm install --frozen-lockfile` / `pnpm build`) 통과를 위해 `frontend/pnpm-workspace.yaml`의 미완료 `allowBuilds` 값만 `esbuild: true`, `protobufjs: false`로 설정했습니다.
> - 주요 반영 화면/기능:
>   - 공통 레이아웃·사이드바·모바일 하단 내비게이션·홈 지면(`오늘의 지면`)·카테고리/검색 (`App.vue`, `SidebarNav.vue`, `MobileBottomNav.vue`, `HomeFeedView.vue`)
>   - 4컷 릴스 플레이어·4컷 판(2×2) 전환·말풍선·의견 투표·출처 링크 (`ReelsViewer.vue`, `ComicPanelStage.vue`)
>   - 우측 컨텍스트 패널(AI 기사질문·원문/대본·댓글·화풍 변경) (`RightContextPanel.vue`)
>   - 독자/관리자 통합 로그인·회원가입 모달 (`UnifiedAuthModal.vue`)
>   - 마이페이지(개인정보/연령대·읽기 환경·내 활동·비밀번호/회원탈퇴), 저장함, 공지사항, 알림 (`ProfileSettingsView.vue`, `BookmarksView.vue`, `NoticesView.vue`, `NotificationsView.vue`)
>   - 관리자 콘솔(배치 현황·신문별 통계/연령대 분포·공지 관리·회원 관리) (`AdminDashboardView.vue`)
>   - 프론트 단독 실행용 로컬 Express 프로토타입 서버 (`server.js`)
>
> **관련 이슈**
>
> - 기존 `[FE]` Work Items (1차 UI/프로토타입 반영, Spring Boot 백엔드 API 연동 후 종료 예정):
>   - Related to GL-ISSUE-012
>   - Related to GL-ISSUE-013
>   - Related to GL-ISSUE-014
>   - Related to GL-ISSUE-015
>   - Related to GL-ISSUE-020
>   - Related to GL-ISSUE-021
>   - Related to GL-ISSUE-022
>   - Related to GL-ISSUE-028
>   - Related to GL-ISSUE-030
>   - Related to GL-ISSUE-032
>   - Related to GL-ISSUE-034
>   - Related to GL-ISSUE-035
>   - Related to GL-ISSUE-039
>   - Related to GL-ISSUE-044
>   - Related to GL-ISSUE-045
> - 신규 등록 `[FE]` Work Items:
>   - Related to GL-ISSUE-047
>   - Related to GL-ISSUE-048
>   - Related to GL-ISSUE-049
>   - 관련 이슈 GL-ISSUE-050
>   - 관련 이슈 GL-ISSUE-051
>
> **검증**
>
> `frontend/` 디렉터리에서 실행:
>
> 1. `pnpm install --frozen-lockfile` → 성공 (`Lockfile is up to date`, `esbuild` postinstall 완료, `pnpm v11.0.0`, 3.2s)
> 2. `pnpm build` → 성공 (`vite v8.4.2`, 1742 modules transformed, `dist/index.html` 및 번들 생성 완료, 1.70s)
> 3. `pnpm run lint` (`node --check server.js && ...`) → 성공 (exit code 0)
>
> - 백엔드(`backend/`)는 변경하지 않아 `mvnw verify`는 생략했습니다.
>
> **검토할 부분**
>
> - 현재 프론트엔드는 목업 데이터(`frontend/src/data/mockToons.js`, `adminData.js`)와 로컬 프로토타입 서버(`server.js`) 기반으로 동작하며, Spring Boot API 연동 및 `GL-ISSUE-041` 시청 이벤트 연동은 후속 이슈/MR에서 진행합니다.
> - 루트 `.gitignore`의 `data/` 규칙이 `frontend/src/data/`에도 매칭되어 있어, 이번 MR에서는 `frontend/src/data/mockToons.js`, `frontend/src/data/adminData.js`를 `git add -f`로 추적 추가했습니다. 추후 루트 `.gitignore`에서 `data/`를 `/data/` 등으로 범위 한정할지 함께 검토 부탁드립니다.
> - `frontend/pnpm-workspace.yaml`의 `allowBuilds` 설정(`esbuild: true`, `protobufjs: false`)과 `frontend/package.json`의 `packageManager: pnpm@11.0.0` 기준으로 CI `frontend_build` 통과 여부를 확인해 주세요.

## 파이프라인

[GL-CI-311085](../pipelines.md#ci-311085) `success` · [GL-CI-311066](../pipelines.md#ci-311066) `success` · [GL-CI-311052](../pipelines.md#ci-311052) `success`

## 마지막 변경 버전의 작업 커밋

| 이전 SHA | 작성자 | 제목 |
| --- | --- | --- |
| `967bb31587cd` | euiseon5895 | fix: 관리자 초기 설정 토큰 UI 추가 및 Gemini 입력값 정규화·검증 강화 |
| `768bdf00c155` | euiseon5895 | fix: 개발 서버 바인딩 제한 및 Gemini API 접근·속도 제한 적용 |
| `b729fc42ec8b` | euiseon5895 | fix: 프론트엔드 목업 데이터 파일(src/data) 추적 추가 |
| `961b9a37db6b` | euiseon5895 | feat: 프론트엔드 초기 UI 및 로컬 프로토타입 반영 |

## 변경 버전

| 순서 | 시각 | 기준 SHA | 마지막 SHA | 관련 커밋 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-11 16:23:16 | `1b099ca036eb` | `b729fc42ec8b` | `b729fc42ec8b` `961b9a37db6b` |
| 2 | 2026-12-11 16:53:23 | `1b099ca036eb` | `768bdf00c155` | `768bdf00c155` `b729fc42ec8b` `961b9a37db6b` |
| 3 | 2026-12-11 17:37:43 | `1b099ca036eb` | `967bb31587cd` | `967bb31587cd` `768bdf00c155` `b729fc42ec8b` `961b9a37db6b` |

## 댓글과 검토 기록

### 2026-12-11 16:45:18 · JM-Na · 대화 1 · 해결됨

원래 검토 위치 `frontend/server.js L799` · 검토 시점 `b729fc42ec8b`

> **기본 개발 서버의 외부 바인딩을 제한해 주세요.**
>
> `pnpm dev`가 `0.0.0.0`에 바인딩합니다. 이 포트에 네트워크로 접근할 수 있는 환경에서는 `ADMIN_PASSCODE`가 비어 있을 때 최초 관리자 설정이 열립니다. 기본 바인딩을 `127.0.0.1`로 바꾸고, 외부 바인딩을 허용하는 경우에는 관리자 초기 설정을 사전 인증으로 보호해 주세요.

### 2026-12-11 16:45:18 · JM-Na · 대화 2 · 해결됨

원래 검토 위치 `frontend/server.js L691` · 검토 시점 `b729fc42ec8b`

> **Gemini 호출에 서버 측 접근 제어와 요청 제한을 적용해 주세요.**
>
> `/api/remix`와 `/api/chat`은 서버에 설정된 Gemini 키를 사용하지만 호출 빈도 제한이 없습니다. 회원 기능인 리믹스에는 서버 측 회원 인증을 적용하고, 두 API에 호출 빈도와 입력 길이 제한을 추가해 주세요. 기사 질문은 비회원도 사용할 수 있도록 공개 접근을 유지하면 됩니다.

### 2026-12-11 16:57:06 · euiseon5895 · 원 작성자

> 커밋 768bdf00c155로 반영 완료했습니다

### 2026-12-11 17:08:43 · JM-Na · 대화 3 · 해결됨

원래 검토 위치 `frontend/src/components/UnifiedAuthModal.vue L187` · 검토 시점 `967bb31587cd`

> **관리자 초기 설정 화면에서 사전 인증 토큰을 입력할 수 있게 해 주세요.**
>
> 서버가 `requiresSetupToken: true`를 반환해도 화면은 `needsSetup`만 읽습니다. 폼에는 토큰 입력란이 없고 설정 요청에도 토큰이 빠져 있어, `ADMIN_SETUP_TOKEN`을 사용하는 환경에서는 올바른 관리자 정보를 입력해도 설정 요청이 401로 끝납니다. 토큰이 필요한 경우에만 입력란을 표시하고, 초기 설정 요청에 입력한 토큰을 전달해 주세요.

### 2026-12-11 17:08:43 · JM-Na · 대화 4 · 해결됨

원래 검토 위치 `frontend/server.js L739` · 검토 시점 `768bdf00c155`

> **Gemini에 전달하는 값에 길이와 타입 제한을 적용해 주세요.**
>
> `validateOptionalString`은 공백을 제거한 길이를 검사하지만, 프롬프트를 만들 때는 검증한 문자열의 원본을 그대로 사용합니다. 실제로 전달할 문자열을 정규화한 뒤 같은 값을 검증하고 사용해 주세요. 함께 전달되는 `cutOrder`에도 허용 범위에 속하는 정수인지 확인하는 검증이 필요합니다.

## 상태 변경

| 시각 | 상태 | 계정 |
| --- | --- | --- |
| 2026-12-11 17:50:51 | merged | JM-Na |

시각은 한국 표준시 기준입니다. 개인 식별 정보와 내부 주소를 제거했습니다. 자동 노트는 집계와 관련 기록 연결에 이용했습니다.
