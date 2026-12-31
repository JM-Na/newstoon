# 뉴스툰 · NewsToon

뉴스툰은 국내외 뉴스를 한국어 네 컷 만화로 보여 주는 서비스입니다. 만화를 읽다가 궁금한 점이 생기면 그 장면에서 바로 질문하고, 답변에 인용된 기사 원문이나 관련 자료도 확인할 수 있습니다.

**2026년 12월 · 2인 팀**　[팀 저장소](https://github.com/ssafy-16th-song-na/newstoon) · [협업 기록](docs/history/README.md) · [맡은 작업](#맡은-작업) · [로컬 실행](#로컬-실행)

저는 기사 수집부터 네 컷을 만들어 게시하기까지의 과정을 Spring Batch로 구현했습니다. 기사별 문단 검색과 회원 관리, 시청 통계 API를 개발하고 독자와 관리자 화면에 연결했습니다. 팀 개발 환경 구성과 배포도 맡았습니다.

## 만화에서 기사 원문까지

**[라디오에도 여권이 생긴다면?](docs/api/examples/policy-briefing.json)**

| 1컷 | 2컷 | 3컷 | 4컷 |
| --- | --- | --- | --- |
| 이 라디오, 얼마나 더 쓸 수 있을까? | 정부가 한국형 디지털제품여권 도입을 추진해. | 제품 수명과 환경성 정보를 확인할 수 있게 될 거야. | 제품을 고를 때 참고할 정보가 늘어나는 거네! |

만화에서는 소비자가 어떤 정보를 볼 수 있는지까지만 다룹니다. 여기서 [수리 업체에는 어떤 정보를 제공하는지](docs/api/rag/questions.json) 물어보면 핵심 부품의 위치와 제품 분해 방법을 안내할 계획이라는 답이 나옵니다. 답변 아래에는 [기사의 어느 대목을 참고했는지](docs/api/rag/evidence.json)도 표시됩니다.

[예시 피드 실행하기](#로컬-실행) · [기사 상세 응답](docs/api/README.md) · [질문과 인용 방식](docs/api/rag/README.md)

## 서비스 구성

| 구분 | 사용 기술과 처리 과정 |
| --- | --- |
| 독자·관리자 화면 | Vue 3로 만든 화면에서 Express를 거쳐 Spring Boot API를 호출합니다. |
| 기사 수집과 만화 생성 | Spring Batch로 정책브리핑과 Global Voices의 기사를 수집합니다. 이용 조건과 중복 여부를 확인한 뒤 대상 기사 한 편을 골라 AI로 대본과 네 컷을 만듭니다. |
| API와 데이터 | Java 21, Spring Boot, MyBatis를 사용했습니다. 기사·대본·회원 정보는 PostgreSQL에, 이미지는 파일로 저장합니다. 로컬에서는 H2를 사용합니다. |

[전체 구조도](docs/NEWSTOON_기획서.md#시스템-구성) · [만화 생성 과정](docs/news-toon-batch.md) · [데이터베이스 구조](backend/src/main/resources/db/schema-postgresql.sql)

## 맡은 작업

### 세 번째 컷에서 응답이 끊기면 어디서부터 다시 만들어야 할까?

만화 한 편을 만들 때 그림은 한 컷씩 요청합니다. 세 번째 컷에서 응답이 오지 않더라도 앞의 두 컷은 이미 완성됐으니 그대로 쓰면 됩니다. 그런데 세 번째 컷은 응답이 없다는 이유만으로 다시 요청하기 어려웠습니다. 우리 서버가 응답을 기다리는 동안 외부 AI 서비스에서는 이미 그림을 만들고 있을 수도 있기 때문입니다.

같은 그림에 비용이 두 번 들지 않도록, 요청이 전달됐는지 알 수 없을 때는 재전송을 막았습니다. 관리자가 외부 서비스에 요청이 도달하지 않았음을 확인한 뒤에만 다시 보낼 수 있습니다. 대본과 각 컷은 검증이 끝날 때마다 저장해 두고 재실행할 때 불러오도록 했습니다.

모의 서버에서 세 번째 컷의 응답을 일부러 늦춰 봤습니다. 관리자가 확인하기 전에는 배치를 새로 실행해도 추가 요청이 나가지 않았습니다. 확인 후 기존 작업을 재실행하자 앞의 두 컷은 그대로 쓰고 세 번째와 네 번째 컷만 요청해 만화를 게시했습니다.

[재실행 처리](backend/src/main/java/io/newstoon/batch/BatchLaunchService.java#L119-L146) · [대본과 컷 저장](backend/src/main/java/io/newstoon/batch/NewsToonCreateJob.java#L240-L260) · [모의 서버 테스트](backend/src/test/java/io/newstoon/batch/NewsToonCreateJobTest.java#L595-L632) · [구현 커밋](https://github.com/JM-Na/newstoon/commit/ab2175e98313620eaf3269bc721fd830bd4c710e)

<details>
<summary>다음 기사로 넘어가지 못하던 문제와 제가 추가한 회귀 테스트</summary>

AI가 정해진 형식과 다른 응답을 보내면 만화 생성이 중단됐습니다. 새로 배치를 실행해도 같은 기사가 먼저 선택됐고, 중복 요청을 막는 로직 때문에 다음 기사로 넘어갈 수 없었습니다.

팀원은 이전에 응답 형식 오류(`INVALID_RESPONSE`)가 난 기사를 건너뛰도록 수정했고, 저는 이 코드를 병합하면서 회귀 테스트를 추가했습니다. 첫 실행에서는 응답 형식 오류를 재현하고, 두 번째 실행에서는 기사 두 건 중 앞서 실패한 기사만 건너뛴 뒤 다음 기사의 네 컷이 게시되는지 확인했습니다.

[수정한 로직](backend/src/main/java/io/newstoon/batch/NewsToonCreateJob.java#L204-L216) · [재실행 테스트](backend/src/test/java/io/newstoon/batch/NewsToonCreateJobTest.java#L441-L456) · [테스트 커밋](https://github.com/JM-Na/newstoon/commit/bcefdd7fa4bf51fb55c2dcc7f10f021426d25856) · [병합 기록](docs/history/merge-requests/GL-MR-076.md)

</details>

### 기사가 수정된 뒤에도 답할 수 있는 질문만 추천하기

기사마다 미리 검토한 질문을 몇 가지 보여 줍니다. 가령 앞서 소개한 기사에서 수리 업체에 대한 내용이 빠지면, 추천한 질문의 답을 정작 기사에서는 찾을 수 없게 됩니다.

저는 현재 기사에 연결된 자료에서 문단을 검색하고, 해당 문단을 인용해 답하는 로컬 문답 기능을 구현했습니다. 팀원은 외부 AI 서비스인 GMS를 연동해 답변을 생성하는 기능을 맡았습니다.

질문을 추천할 때도 답변을 찾을 때와 같은 조건으로 기사와 문서의 버전을 확인합니다. 문단 ID가 같아도 내용은 달라질 수 있어 답의 근거가 되는 구절이 남아 있을 때만 질문을 보여 주도록 했습니다. 테스트에서는 문단 하나의 내용만 바꿨을 때 추천 질문이 세 개에서 두 개로 줄어드는 것을 확인했습니다.

개발 당시에는 시연 기사 20편의 추천 질문 60개를 외부 AI 호출 없이 검증했습니다. 모두 로컬 답변에 미리 확인해 둔 구절이 들어 있었고, 첫 번째로 인용한 문단도 예상과 일치했습니다.

[문단 검색](backend/src/main/java/io/newstoon/rag/PassageMapper.java#L40-L67) · [추천 조건](backend/src/main/java/io/newstoon/rag/ChatSuggestions.java#L38-L54) · [기사 수정 테스트](backend/src/test/java/io/newstoon/seed/ChatApiTest.java#L169-L190) · [시연 검증 기록](docs/history/merge-requests/GL-MR-063.md) · [팀원의 GMS 연동 커밋](https://github.com/JM-Na/newstoon/commit/37173d1e1f1af59fefa2840544a1f6c30978bb31)

<details>
<summary>코드 리뷰를 거쳐 추천 질문에서 컷 대사를 뺀 이유</summary>

처음에는 만화를 보던 중에 질문하면 선택한 컷의 대사도 함께 보냈습니다. 그런데 코드 리뷰에서 기사 전체에 대한 추천 질문에도 그 장면의 대사가 붙어 엉뚱한 문단을 찾을 수 있다는 의견이 나왔습니다.

직접 입력한 질문에만 선택한 컷의 대사를 붙이고, 추천 질문은 등록한 문장 그대로 보내도록 바꿨습니다. 전송에 실패해 다시 보낼 때도 대사가 두 번 붙지 않는지 확인했습니다.

[리뷰와 반영 과정](docs/history/merge-requests/GL-MR-067.md) · [수정 커밋](https://github.com/JM-Na/newstoon/commit/0abb6cb09881899a1e8434e9d4abcd51f0a3cc7d) · [질문 전송 테스트](frontend/test/chat.test.js#L306-L342)

</details>

### 같은 회원이 좋아요를 연달아 눌렀을 때

한 회원이 같은 만화에 좋아요를 두 번 누르면 원래 상태로 돌아와야 합니다. 두 요청이 동시에 들어오면 둘 다 좋아요가 등록되기 전의 상태를 읽을 수 있습니다. 특히 처음 좋아요를 누를 때는 아직 데이터가 없어 해당 행에 잠금을 걸 수도 없습니다.

그래서 먼저 [작품 행에 잠금을 걸었습니다](backend/src/main/java/io/newstoon/feed/FeedMapper.java#L13-L14). 좋아요나 북마크의 등록·취소와 결과 조회는 한 트랜잭션에서 처리했습니다. 이때 서로 다른 회원이 보낸 요청도 같은 작품에 대해서는 순서대로 처리됩니다.

같은 회원과 작품을 대상으로 좋아요 요청 9건을 동시에 보냈습니다. 5번 등록되고 4번 취소돼 한 건이 남았고, 한 번 더 요청하자 그 한 건도 취소됐습니다. 북마크도 같은 결과가 나왔습니다.

[등록과 취소](backend/src/main/java/io/newstoon/feed/ReactionService.java#L39-L54) · [동시 요청과 롤백 테스트](backend/src/test/java/io/newstoon/seed/ReactionApiTest.java#L160-L211) · [저장함 API 구현 기록](docs/history/merge-requests/GL-MR-033.md)

<details>
<summary>회원 이용 정지와 날짜별 시청 통계</summary>

- **이용 정지와 해제**　회원 상태가 바뀔 때마다 토큰 버전을 올렸습니다. [정지 요청이 동시에 두 건 들어온 경우](backend/src/test/java/io/newstoon/admin/MemberApiTest.java#L119-L154)에도 버전은 한 번만 바뀌고, 정지를 해제한 뒤에도 기존 토큰으로는 접근할 수 없어 다시 로그인해야 합니다. [구현 기록](docs/history/merge-requests/GL-MR-022.md)
- **자정을 넘긴 시청 기록**　밤에 읽기 시작해 다음 날 마지막 장을 본 경우, 같은 세션과 작품의 두 기록을 [읽기 시작한 날짜에 집계](backend/src/main/java/io/newstoon/batch/DailyViewStatisticsMapper.java#L38-L52)했습니다. 늦게 도착한 기록은 관리자가 시작일을 다시 집계하면 반영됩니다. [시청 이벤트 표본으로 검증한 과정](docs/history/merge-requests/GL-MR-046.md)

</details>

## 협업과 배포

[초기 화면을 리뷰하면서](docs/history/merge-requests/GL-MR-002.md) 기사 질문은 비회원에게도 열어 두되, 회원 전용인 리믹스 기능은 서버에서 로그인 여부를 확인하자고 제안했습니다. 팀원이 이 내용을 반영했고, 저는 피드와 기사 상세 API를 개발하면서 [화면에서 쓰는 예시 응답](frontend/mocks/feed.js)과 [백엔드 테스트](backend/src/test/java/io/newstoon/FeedContractTest.java)가 같은 JSON 파일을 읽도록 했습니다.

각자 PC에서 같은 기사를 보려면 데이터베이스를 공유하는 것만으로는 부족했습니다. 이미지 파일이 PC에 없으면 해당 기사가 피드에서 빠졌기 때문입니다. 기사는 공유 PostgreSQL에서, 이미지는 EC2에 있는 이미지 API에서 불러오도록 설정했습니다. 공개 기사 11편과 대표 이미지 11장을 배포 서버의 응답과 대조했습니다.

GitLab CI에서 `main` 브랜치 검증을 마치면 프론트엔드와 백엔드의 컨테이너 이미지를 ECR에 올리고 EC2에 배포하도록 구성했습니다. 첫 배포는 기존 앱을 교체하기 전에 멈췄습니다. 배포 스크립트가 AWS Systems Manager의 공용 역할을 물려받을 수 있어, EC2에 지정한 역할로 ECR에 접근하는지 확인한 뒤 이미지를 받도록 바꿨습니다. 다음 배포는 정상적으로 끝났습니다.

[팀 개발 환경](docs/history/merge-requests/GL-MR-077.md) · [배포 설정](docs/history/merge-requests/GL-MR-080.md) · [첫 배포 기록](docs/history/pipelines.md#ci-314203) · [수정 내용](docs/history/merge-requests/GL-MR-081.md) · [재배포 결과](docs/history/pipelines.md#ci-314210)

## 로컬 실행

### 화면부터 살펴보기

Node.js 24와 pnpm 11이 필요합니다. 저장소 루트에서 아래 명령을 실행한 뒤 [예시 피드](http://127.0.0.1:3000/reels)를 엽니다. Spring Boot나 API 키 없이 예시 기사와 대체 이미지로 화면을 볼 수 있습니다. 기사 원화와 발표 자료는 이 저장소에 포함하지 않았습니다.

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev:feed
```

관리자 화면은 `frontend`에서 `pnpm demo:batch`를 실행한 뒤 [배치 콘솔](http://127.0.0.1:3220/admin/batch)을 엽니다. 이 화면은 미리 준비한 응답으로 성공과 실패, 재실행 과정을 보여 줍니다. 두 주소 모두 로컬 서버를 실행한 PC에서만 열립니다.

### 개발 서버 개별 실행

백엔드까지 실행하려면 JDK 21을 설치하고 `JAVA_HOME`을 JDK 폴더로 지정합니다. 예시 피드를 먼저 실행했다면 `Ctrl+C`로 종료하세요. 저장소 루트에서 터미널 두 개를 열고 아래 명령을 각각 실행합니다.

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

```powershell
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

기본 포트는 Vue·Express가 `3000`, Spring Boot가 `8000`입니다.

[홈](http://127.0.0.1:3000)에서 회원가입 후 로그인하세요. 개발용 관리자가 필요하면 백엔드 시작 전에 환경 변수 `NEWSTOON_ADMIN_EMAIL`과 `NEWSTOON_ADMIN_PASSWORD`를 함께 설정합니다. 별칭은 `NEWSTOON_ADMIN_NICKNAME`으로 지정할 수 있습니다. 기존 계정을 승격하지 않습니다. 종료는 각 터미널에서 Ctrl+C를 누르세요.

기본 DB는 파일형 H2입니다. 처음에는 피드가 비어 있습니다. 별도 시연 자료 없이 기사 조회와 문답을 확인하려면 [국내외 예시 기사 두 편 등록 방법](docs/seed-import.md#로컬-통합-검증)을 참고하세요.

<details>
<summary>배치 재실행, 문단 검색, 동시 요청 테스트 실행하기</summary>

저장소 루트에서 PowerShell로 실행합니다. 아래 백엔드 테스트는 외부 유료 API를 호출하지 않습니다.

```powershell
cd backend
.\mvnw.cmd "-Dtest=NewsToonCreateJobTest,ArticleRetrievalTest,ChatApiTest,ReactionApiTest,DailyViewStatisticsTest,FeedContractTest,MemberApiTest" test
cd ../frontend
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

백엔드 전체 검증은 `backend`에서 `.\mvnw.cmd verify`를 실행합니다.

</details>

<details>
<summary>별도 시연 자료가 있을 때 · 11편 또는 20편을 시연 전용 DB에 복원</summary>

### 시연 환경 한 번에 준비하기

3000과 8000 포트를 비우고 저장소 루트에서 실행합니다. 두 묶음 중 **하나**를 선택하세요.

| 자료 | 입력 경로 | 복원 내용 |
| --- | --- | --- |
| 팀 이미지 11편 | `../NewsToon-Images-11.zip` 그대로 | 국내 5편, 해외 6편, 원화 44장, 추가 화풍 21세트 84장, 추천 질문 24건 |
| 시연 20편 | `newstoon-demo-20-variants.zip`을 풀어 `seed/`와 `variants/`가 함께 있는 폴더 | 정책브리핑 19편, Global Voices 1편, 원화 80장, 화풍 9세트 36장, 근거 문서 40건·문단 61개, 추천 질문 60건 |

```powershell
# 20편 자료 기준. 11편은 setup의 경로를 "../NewsToon-Images-11.zip"으로 바꿉니다.
node demo.mjs setup "C:/NewsToon/demo-assets"
node demo.mjs start
```

1. 첫 빌드는 인터넷이 필요할 수 있습니다. Maven·pnpm 의존성이 모두 있으면 `setup` 끝에 `--offline`을 붙입니다.
2. 첫 준비 때 `reader@example.org`와 `admin@example.org`의 시연 암호를 각각 입력하세요. 8자 이상, UTF-8 72바이트 이하입니다. 콘솔 입력이 어렵다면 현재 세션의 `DEMO_READER_PASSWORD`와 `DEMO_ADMIN_PASSWORD`를 사용하고 준비 직후 지웁니다.
3. `MOCK 준비 완료`가 뜨면 [릴스](http://127.0.0.1:3000/reels)에서 첫 컷을 열고 모아보기, 질문과 인용, 마지막 장의 원문 링크를 확인합니다. 화풍은 준비된 기사에서 전환하세요.
4. [관리자 로그인](http://127.0.0.1:3000/admin/batch) 후 회원 관리와 [공지·읽음 상태](docs/api/notices.md)를 확인합니다. 공지는 공개 4건과 초안 1건, 독자의 미확인 알림은 3건으로 시작합니다.
5. 관리자 화면에서 **MOCK**으로 배치를 실행하면 내장 예시를 사용하므로 공개 피드는 그대로 유지됩니다. 이 과정에서 실제 GMS 게시나 과금은 확인할 수 없습니다.

첫 터미널을 열어 두고 다른 터미널에서 저장소 루트로 이동합니다.

```powershell
node demo.mjs check
node demo.mjs stop
```

`check`는 프론트 연결, 기사와 이미지, 질문과 인용을 확인합니다. 자료 원본을 유지하세요. 다시 시연할 때는 `start`만 실행합니다.

#### 복구

- 자료를 교체하거나 처음 상태로 돌아가려면 종료 후 `node demo.mjs reset`을 실행하고 다시 준비합니다. 전용 폴더 `data/newstoon-demo/`는 `data/newstoon-demo.backup-<고유 ID>`로 이동합니다. 백업에는 계정 해시가 포함되므로 공유하지 마세요.
- H2를 사용 중인 도구를 닫고 포트와 ZIP 경로를 확인하세요. 비정상 종료 후에는 준비 작업과 서버가 모두 종료되고 두 포트가 비었을 때만 `data/.newstoon-demo.lock`을 다른 이름으로 옮깁니다.

</details>

<details>
<summary>팀 이미지 ZIP이 있을 때 · 기사 11편을 개발용 H2에 등록</summary>

### 팀 테스트 데이터 11편

기사, 대사, 출처와 근거는 [팀 자료 목록](fixtures/team/manifest.json)에 들어 있습니다. 이미지 128장은 별도로 받은 `NewsToon-Images-11.zip`을 사용합니다. 압축을 풀지 말고 저장소 폴더와 같은 상위 폴더에 두세요. GMS 키나 별도 계정은 필요 없습니다.

1. **백엔드와 해당 H2 파일을 연 도구를 종료**합니다. 기존 데이터가 있으면 DB와 업로드 폴더를 함께 백업하세요.
2. 저장소 루트에서 등록합니다. 처음 실행할 때 Maven 의존성을 받습니다. 캐시가 준비됐다면 `--offline`을 붙일 수 있습니다.

```sh
node scripts/seed.mjs setup
```

3. [일반 개발 서버](#개발-서버-개별-실행)를 실행합니다. 프론트엔드는 `pnpm dev`를 사용합니다. `dev:feed`는 모의 데이터만 표시합니다.
4. 저장소 루트의 다른 터미널에서 아래 명령으로 API 응답과 실제 파일의 SHA-256을 비교합니다.

```sh
node scripts/seed.mjs verify
```

- **경로**가 다르면 `node scripts/seed.mjs setup "D:/assets/NewsToon-Images-11.zip"`처럼 지정하세요. 기존 `NewsToon-Team-v3.zip`도 같은 명령으로 JPEG만 읽습니다. 구버전의 SQL, 패치, 별도 서버는 사용하지 않습니다.
- **개발 DB** 기본값은 `backend/data/newstoon.mv.db`, 이미지 위치는 `backend/uploads/images/toons/<UUID>/01.jpg`부터 `04.jpg`까지입니다. 사용자 지정 경로는 `backend/application-local.yml` 또는 환경 변수에 `NEWSTOON_DB_PATH`(확장자 제외)와 `NEWSTOON_UPLOAD_ROOT`를 함께 지정하세요. 등록과 서버 실행에 같은 설정을 사용합니다. 상대 경로의 기준은 `backend/`입니다.
- **재등록**할 때는 서버를 끄고 `node scripts/seed.mjs sync`를 실행하세요. 두 등록 명령 모두 출처와 기사 키로 기존 데이터를 확인하고 누락된 기사·화풍·근거를 추가합니다. 원문이나 이미지가 충돌하면 해당 실행에서 추가한 데이터와 파일을 되돌립니다. 계정과 활동 기록은 초기화하지 않습니다.
- **검증**은 기본 포트 8000에서 팀 기사 11편, 기본 44컷과 추가 화풍 84컷, 추천 질문 24건을 대조합니다. 다른 로컬 포트는 `verify --port 3200`처럼 지정하세요.
- **답변과 인용 문단**까지 검사할 때는 외부 채팅을 끈 백엔드에 직접 `node scripts/seed.mjs verify --local-chat`을 실행하세요. 추천 질문 응답에서 로컬 모드를 확인할 수 없으면 질문을 전송하지 않고 중단합니다.

</details>

## 관련 문서

| 찾는 내용 | 문서 |
| --- | --- |
| 기능과 구현 상태 | [기획서](docs/NEWSTOON_기획서.md) · [유스케이스](docs/USE_CASE.md) · [초기 일정](docs/WBS.md) |
| 기사와 이미지 복원 | [자료 등록과 검증](docs/seed-import.md) · [화풍](docs/api/variants.md) |
| 독자 기능 | [피드·상세](docs/api/README.md) · [좋아요·저장·댓글](docs/api/reactions.md) · [기사 문답과 근거](docs/api/rag/README.md) |
| 운영 기능 | [인증·회원](docs/api/auth.md) · [공지](docs/api/notices.md) · [시청 통계](docs/api/statistics/README.md) · [배치 콘솔과 API](docs/api/admin-console.md) |
| 생성과 비용 | [생성 규격과 프롬프트](docs/comic-generation/README.md) · [수집과 배치](docs/news-toon-batch.md) · [키 설정과 GMS 호환성](docs/gms-compatibility.md) · [사용량](docs/ai-usage.md) |
| 협업과 배포 | [브랜치와 코드 리뷰](docs/development-workflow.md) · [GitLab 이슈와 병합 요청](docs/history/README.md) · [EC2 배포와 복구](deploy/ci/README.md) |

### GitLab에서 이전한 자료

[이슈와 병합 요청](docs/history/README.md)은 GitLab 당시 번호를 유지했습니다. 이전하면서 계정 정보와 내부 주소를 정리해 커밋 SHA가 달라졌습니다. 각 병합 요청에서 작업별 커밋과 최종 병합 결과를 구분해 확인할 수 있습니다.

GitHub 이관본에서는 당시 GitLab CI와 배포 스크립트가 실행되지 않습니다. 아래는 팀에서 사용했던 환경입니다. 실제 서버 주소와 인증 정보는 제공하지 않습니다.

<details>
<summary>프로젝트 당시의 PostgreSQL과 이미지 서버 설정</summary>

### EC2 팀 개발 환경

기본 `local` 프로필은 H2를 사용합니다. EC2 안에서 실행하는 `postgres` 프로필은 `127.0.0.1:5432/newstoon`과 `/etc/newstoon/postgres_password`를 사용하고 시작할 때 서비스 및 배치 테이블을 초기화합니다. 데이터와 업로드는 자동 이전되지 않습니다. 배치 복구가 실행되므로 같은 DB에 쓰기 서버를 동시에 여러 대 띄우지 마세요.

PC에서 **EC2 PostgreSQL의 8080 포트**에 연결하려면 승인된 로컬 인증 파일과 신뢰할 수 있는 경로로 확인한 서버 인증서가 필요합니다. 비밀번호 파일의 기본 위치는 `~/.newstoon/postgres_password`입니다. 별도 디렉터리를 쓰려면 `NEWSTOON_PG_SECRET_DIR`에 폴더 경로를 지정하세요. 인증 파일은 저장소 밖에서 관리합니다. DB 포트와 로컬 웹 서버의 HTTP 포트는 별개입니다.

처음 설정할 때는 승인된 DB 비밀번호 파일과 검증한 서버 인증서를 각각 `~/.newstoon/postgres_password`와 `~/.newstoon/server.crt`에 둡니다. 저장소 루트에서 [팀용 YAML](backend/config/application-pg-remote.example.yml)을 한 번 복사합니다. 공개된 예시의 주소는 대체 값입니다. 개인 설정은 Git과 실행 JAR에서 제외됩니다.

```powershell
if (!(Test-Path backend/config/application-pg-remote.yml)) {
    Copy-Item backend/config/application-pg-remote.example.yml backend/config/application-pg-remote.yml
}
```

기존 설정이 있다면 예시의 `NEWSTOON_MEDIA_ORIGIN`만 반영합니다. 인증서를 다른 경로에 두었다면 `NEWSTOON_PG_SSL_CERT`를 수정하세요. 호스트가 바뀌면 새 인증서와 일치하는 DB 주소 및 공개 HTTPS 주소를 확인합니다.

`backend/`에서 `.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=postgres,pg-remote"`를 실행합니다. IntelliJ에서는 작업 디렉터리를 `backend/`로 지정하고 활성 프로필을 `postgres,pg-remote`로 선택합니다. 프로그램 인수의 JDBC URL은 제거해야 설정 파일이 적용됩니다.

이 프로필은 기존 스키마에 읽기·쓰기로 연결합니다. 서버 시작 시 스키마를 초기화하거나 다른 서버의 배치를 복구하지 않습니다. DB에는 [PostgreSQL 스키마](backend/src/main/resources/db/schema-postgresql.sql)의 `view_event.sub_micro_nanos` 열까지 준비되어 있어야 합니다. H2로 돌아가려면 `local` 프로필로 재시작하세요.

이미지는 [EC2의 공개 이미지 API](deploy/media/README.md)에서 읽습니다. 이 모드에서는 PC의 이미지 게시가 차단됩니다. 배치 생성과 팀 자료 등록은 서버 담당자가 진행합니다. 원본 주소를 생략하면 PC의 `NEWSTOON_UPLOAD_ROOT`를 사용하므로 파일이 없는 기사는 피드에서 제외됩니다.

**읽기 전용 연결 확인**은 `backend/`에서 다음 PowerShell 명령을 실행하세요. 테스트는 위 개인 설정을 자동으로 읽지 않으므로 같은 호스트와 인증서 경로를 지정합니다.

```powershell
$env:NEWSTOON_PG_HOST = 'db.example.invalid'
$env:NEWSTOON_PG_SSL_CERT = "$HOME\.newstoon\server.crt"
.\mvnw.cmd "-Dtest=PostgresConnectionIT" test
```

이 검사는 기본 테스트에서 제외됩니다. `postgres,pg-check`로 Spring 데이터 소스만 띄워 서버 인증서와 호스트, TLS, SCRAM 채널 바인딩, 읽기 전용 세션과 `SELECT 1`을 확인합니다. 웹 서버와 배치, 스키마 초기화는 실행하지 않습니다.

</details>
