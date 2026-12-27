# 원래 main 이력

[협업 기록](README.md)

원래 기본 브랜치에서 접근할 수 있었던 커밋 87개를 시간 역순으로 정리했습니다. 이전 작업 자체의 문서 커밋은 제외했습니다.

| 작성일 | 이전 SHA | 작성자 | 변경 내용 | MR | CI |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 | `3a430b9f38a5` | euiseon5895 | docs: 최종 발표자료 추가 | [GL-MR-088](merge-requests/GL-MR-088.md) | [GL-CI-314721](pipelines.md#ci-314721) · [GL-CI-314718](pipelines.md#ci-314718) |
| 2026-12-23 | `8f965e1cfdb1` | JM-Na | ci: 운영 기사 챗봇에 GMS를 적용하고 자동 배포 시 검증 | [GL-MR-086](merge-requests/GL-MR-086.md) | [GL-CI-314367](pipelines.md#ci-314367) · [GL-CI-314364](pipelines.md#ci-314364) |
| 2026-12-23 | `a8630bf4b2d2` | JM-Na | ci: 운영 배포 시 GMS 설정과 이미지 저장 경로 유지 | [GL-MR-085](merge-requests/GL-MR-085.md) | [GL-CI-314321](pipelines.md#ci-314321) · [GL-CI-314314](pipelines.md#ci-314314) |
| 2026-12-23 | `734d7f8287e0` | Project-Bot-1 | feat: 4컷 릴스 전환 모션·레이아웃 개선 및 메인 배경색 통일 | [GL-MR-082](merge-requests/GL-MR-082.md) | [GL-CI-314258](pipelines.md#ci-314258) |
| 2026-12-23 | `4ab3f7ee8c3e` | JM-Na | feat: 뉴스툰 화풍 4종 추가 및 컷별 캐릭터 일관성 개선 | [GL-MR-084](merge-requests/GL-MR-084.md) | [GL-CI-314248](pipelines.md#ci-314248) |
| 2026-12-23 | `07793eaec60a` | JM-Na | fix: 백엔드 Java 21 이미지를 경량화하고 Alpine 보안 패치 적용 | [GL-MR-083](merge-requests/GL-MR-083.md) | [GL-CI-314230](pipelines.md#ci-314230) · [GL-CI-314226](pipelines.md#ci-314226) |
| 2026-12-23 | `6d1b6b574db5` | JM-Na | fix: EC2 전용 역할을 확인한 뒤 배포 이미지를 내려받도록 수정 | [GL-MR-081](merge-requests/GL-MR-081.md) | [GL-CI-314210](pipelines.md#ci-314210) · [GL-CI-314207](pipelines.md#ci-314207) |
| 2026-12-23 | `a2db0cc148e3` | JM-Na | ci: main 검증 후 ECR 이미지 게시와 EC2 자동 배포 | [GL-MR-080](merge-requests/GL-MR-080.md) | [GL-CI-314203](pipelines.md#ci-314203) · [GL-CI-314200](pipelines.md#ci-314200) |
| 2026-12-23 | `b37d9f4456c8` | JM-Na | ci: 보호된 main에서 OIDC와 SSM 배포 대상 점검 | [GL-MR-079](merge-requests/GL-MR-079.md) | [GL-CI-314195](pipelines.md#ci-314195) · [GL-CI-314192](pipelines.md#ci-314192) |
| 2026-12-22 | `50d999780e80` | JM-Na | feat: PostgreSQL과 EC2 이미지 원본 연동 및 팀 개발 설정 제공 | [GL-MR-077](merge-requests/GL-MR-077.md) | [GL-CI-313858](pipelines.md#ci-313858) |
| 2026-12-22 | `98b4aa3763f2` | JM-Na | fix: GMS 무효 응답으로 실패한 기사를 건너뛰고 다음 기사 생성 | [GL-MR-076](merge-requests/GL-MR-076.md) | [GL-CI-313846](pipelines.md#ci-313846) |
| 2026-12-22 | `1a13113db568` | JM-Na | docs: 시연 복원 절차와 구현 현황을 갱신하고 문서를 기능별로 통합 | [GL-MR-074](merge-requests/GL-MR-074.md) | [GL-CI-313837](pipelines.md#ci-313837) |
| 2026-12-22 | `cd46ce0e45a2` | JM-Na | feat: 시연 전용 공지와 회원별 알림 초기 상태 구성 | [GL-MR-073](merge-requests/GL-MR-073.md) | [GL-CI-313829](pipelines.md#ci-313829) |
| 2026-12-22 | `95fd8182fe54` | JM-Na | feat: GMS 대본과 그림 지시를 구조화하고 반복 장면 차단 | [GL-MR-072](merge-requests/GL-MR-072.md) | [GL-CI-313821](pipelines.md#ci-313821) |
| 2026-12-22 | `97eface5a820` | JM-Na | feat: 팀 테스트 기사 11편 등록과 개발 서버 검증 통합 | [GL-MR-071](merge-requests/GL-MR-071.md) | [GL-CI-313613](pipelines.md#ci-313613) |
| 2026-12-22 | `4b11beb74c18` | JM-Na | feat: 환경변수로 초기 관리자 계정 자동 생성 | [GL-MR-070](merge-requests/GL-MR-070.md) | [GL-CI-313569](pipelines.md#ci-313569) |
| 2026-12-22 | `ae0e69f57812` | JM-Na | feat: 릴스 재생과 화풍 선택 개선 및 시연 환경 분리 | [GL-MR-069](merge-requests/GL-MR-069.md) | [GL-CI-313538](pipelines.md#ci-313538) |
| 2026-12-21 | `0f45b9cc3178` | JM-Na | feat: 홈 지면과 4컷 릴스의 기사 탐색 및 장면별 질문 개편 | [GL-MR-067](merge-requests/GL-MR-067.md) | [GL-CI-313264](pipelines.md#ci-313264) |
| 2026-12-21 | `37173d1e1f1a` | euiseon5895 | feat: 기사별 RAG 질문에 GMS LLM 답변 연동 | [GL-MR-066](merge-requests/GL-MR-066.md) | [GL-CI-313255](pipelines.md#ci-313255) · [GL-CI-313165](pipelines.md#ci-313165) |
| 2026-12-20 | `9a1b91fc639b` | JM-Na | feat: 전용 DB와 MOCK 서버로 로컬 시연 환경 자동 구성 | [GL-MR-065](merge-requests/GL-MR-065.md) | [GL-CI-312954](pipelines.md#ci-312954) |
| 2026-12-20 | `09e6a2af6493` | JM-Na | feat: 시연 기사 3편에 사전 제작 화풍 9세트 적용 및 검증 | [GL-MR-064](merge-requests/GL-MR-064.md) | [GL-CI-312944](pipelines.md#ci-312944) |
| 2026-12-20 | `888f7d253d0e` | JM-Na | feat: 기사별 근거에 맞춘 추천 질문과 인용 위치 표시 | [GL-MR-063](merge-requests/GL-MR-063.md) | [GL-CI-312934](pipelines.md#ci-312934) |
| 2026-12-20 | `dbb1491a77dd` | JM-Na | feat: 시연 기사 20편의 RAG 근거 복원과 인용 검증 | [GL-MR-062](merge-requests/GL-MR-062.md) | [GL-CI-312918](pipelines.md#ci-312918) |
| 2026-12-20 | `1a1fb54782aa` | JM-Na | fix: 릴스 원화 비율 보존과 4컷 판 및 대사 영역 재배치 | [GL-MR-061](merge-requests/GL-MR-061.md) | [GL-CI-312910](pipelines.md#ci-312910) |
| 2026-12-20 | `f915b0b8cac6` | JM-Na | feat: 조석간 뉴스툰과 서비스 공지 알림 및 회원별 읽음 연동 | [GL-MR-060](merge-requests/GL-MR-060.md) | [GL-CI-312887](pipelines.md#ci-312887) |
| 2026-12-20 | `1a8af5a2b52e` | JM-Na | feat: 기사별 독자 투표와 선택 변경 및 득표율 연동 | [GL-MR-059](merge-requests/GL-MR-059.md) | [GL-CI-312884](pipelines.md#ci-312884) |
| 2026-12-20 | `cf928fdcde91` | JM-Na | feat: 마이페이지 프로필과 활동 및 계정 관리 API 연결 | [GL-MR-058](merge-requests/GL-MR-058.md) | [GL-CI-312881](pipelines.md#ci-312881) |
| 2026-12-20 | `4cbaab80756e` | JM-Na | feat: 회원가입 입력 검증과 로그인 세션 만료 및 릴스 복귀 처리 | [GL-MR-057](merge-requests/GL-MR-057.md) | [GL-CI-312879](pipelines.md#ci-312879) |
| 2026-12-20 | `1fa2b02ed271` | JM-Na | feat: 한글 말풍선과 표지 및 출처 패널의 참고문헌 연결 | [GL-MR-056](merge-requests/GL-MR-056.md) | [GL-CI-312874](pipelines.md#ci-312874) |
| 2026-12-20 | `e460d979fdcd` | JM-Na | feat: 표지부터 마무리까지 릴스 자동 재생과 수동 이동 연결 | [GL-MR-055](merge-requests/GL-MR-055.md) | [GL-CI-312872](pipelines.md#ci-312872) |
| 2026-12-20 | `28e2c6500990` | JM-Na | feat: 홈과 카테고리 피드에 전체 공개 기사 및 조회 상태 연결 | [GL-MR-054](merge-requests/GL-MR-054.md) | [GL-CI-312869](pipelines.md#ci-312869) |
| 2026-12-20 | `2616044335ed` | JM-Na | docs: 국내외 뉴스툰 20편 로컬 복원과 검수 절차 정리 | [GL-MR-053](merge-requests/GL-MR-053.md) | [GL-CI-312866](pipelines.md#ci-312866) |
| 2026-12-20 | `1d2b856ee97f` | JM-Na | feat: 관리자 GMS 실행 한도와 기사별 비용 화면 추가 | [GL-MR-052](merge-requests/GL-MR-052.md) | [GL-CI-312859](pipelines.md#ci-312859) |
| 2026-12-20 | `95962af5bf34` | JM-Na | feat: 관리자 GMS 실행 한도와 기사별 사용량 조회 API 추가 | [GL-MR-051](merge-requests/GL-MR-051.md) | [GL-CI-312857](pipelines.md#ci-312857) |
| 2026-12-20 | `ff9ef9a4e153` | JM-Na | test: 시청 통계와 시드·모의 배치 격리 검증 및 시연 표본 연결 | [GL-MR-050](merge-requests/GL-MR-050.md) | [GL-CI-312854](pipelines.md#ci-312854) |
| 2026-12-20 | `5046dbe788fe` | JM-Na | feat: 관리자 기사별 시청 추세와 응답 회원 연령대 분석 연동 | [GL-MR-049](merge-requests/GL-MR-049.md) | [GL-CI-312849](pipelines.md#ci-312849) |
| 2026-12-20 | `95d2440919c7` | JM-Na | feat: 관리자 시청 추세 대시보드와 기사 순위 연동 | [GL-MR-048](merge-requests/GL-MR-048.md) | [GL-CI-312844](pipelines.md#ci-312844) |
| 2026-12-20 | `b3b8b44761f3` | JM-Na | feat: 관리자 시청 추세와 기사별 연령대 통계 API 구현 | [GL-MR-047](merge-requests/GL-MR-047.md) | [GL-CI-312834](pipelines.md#ci-312834) |
| 2026-12-20 | `e7b5b7e00642` | JM-Na | feat: 한국 시간 시작일별 시청 통계 집계와 관리자 배치 현황 연동 | [GL-MR-046](merge-requests/GL-MR-046.md) | [GL-CI-312829](pipelines.md#ci-312829) |
| 2026-12-20 | `7cc28c4f219c` | JM-Na | feat: 릴스의 실제 컷 노출과 마무리 도달을 시청 이벤트로 전송 | [GL-MR-045](merge-requests/GL-MR-045.md) | [GL-CI-312826](pipelines.md#ci-312826) |
| 2026-12-20 | `02c81f60a66a` | JM-Na | feat: 기사별 시청 시작과 마무리 도달 이벤트 저장 API 추가 | [GL-MR-044](merge-requests/GL-MR-044.md) | [GL-CI-312821](pipelines.md#ci-312821) |
| 2026-12-20 | `60e99d1e9438` | JM-Na | feat: 마이페이지에서 연령대 선택과 해제를 회원 API에 연결 | [GL-MR-043](merge-requests/GL-MR-043.md) | [GL-CI-312799](pipelines.md#ci-312799) |
| 2026-12-20 | `94ce99d130f7` | JM-Na | feat: 회원 프로필에 연령대 선택과 해제 API 추가 | [GL-MR-042](merge-requests/GL-MR-042.md) | [GL-CI-312790](pipelines.md#ci-312790) |
| 2026-12-20 | `8a7c893ba241` | JM-Na | test: 시청 지표와 기사별 연령대 표본 계약 검증 | [GL-MR-041](merge-requests/GL-MR-041.md) | [GL-CI-312780](pipelines.md#ci-312780) |
| 2026-12-19 | `18f48c588a3f` | JM-Na | test: 국내외 뉴스툰 통합 검증과 모의 배치 실패 시 공개본 보존 확인 | [GL-MR-040](merge-requests/GL-MR-040.md) | [GL-CI-312491](pipelines.md#ci-312491) |
| 2026-12-18 | `1514ea99687b` | JM-Na | feat: 4컷 한눈에 보기에서 선택한 컷으로 릴스 복귀 | [GL-MR-039](merge-requests/GL-MR-039.md) | [GL-CI-312381](pipelines.md#ci-312381) |
| 2026-12-18 | `5aa283f182eb` | JM-Na | feat: 릴스 캐릭터·화풍 선택과 완성된 네 컷 전환 | [GL-MR-038](merge-requests/GL-MR-038.md) | [GL-CI-312369](pipelines.md#ci-312369) |
| 2026-12-18 | `878b3f12e68d` | JM-Na | feat: 캐릭터·화풍별 사전 제작 변형과 로컬 생성 캐시 연동 | [GL-MR-037](merge-requests/GL-MR-037.md) | [GL-CI-312362](pipelines.md#ci-312362) |
| 2026-12-18 | `6b49ee056eec` | JM-Na | feat: 릴스 댓글 패널에 기사별 조회와 회원 작성·본인 삭제 연동 | [GL-MR-036](merge-requests/GL-MR-036.md) | [GL-CI-312359](pipelines.md#ci-312359) |
| 2026-12-18 | `2566aef94600` | JM-Na | feat: 뉴스툰 한 줄 댓글 공개 조회와 회원 등록 및 본인 삭제 구현 | [GL-MR-035](merge-requests/GL-MR-035.md) | [GL-CI-312349](pipelines.md#ci-312349) |
| 2026-12-18 | `d0bd983d849e` | JM-Na | feat: 릴스·지면 좋아요와 저장함을 회원별 API에 연결 | [GL-MR-034](merge-requests/GL-MR-034.md) | [GL-CI-312342](pipelines.md#ci-312342) |
| 2026-12-18 | `3ac0369f2fab` | JM-Na | feat: 회원별 좋아요와 북마크 토글 및 저장함 API 구현 | [GL-MR-033](merge-requests/GL-MR-033.md) | [GL-CI-312338](pipelines.md#ci-312338) |
| 2026-12-18 | `96b83844dcf1` | JM-Na | feat: 릴스와 공개본에 기사별 질문 및 인용 출처 연결 | [GL-MR-032](merge-requests/GL-MR-032.md) | [GL-CI-312334](pipelines.md#ci-312334) |
| 2026-12-18 | `08f8930f569f` | JM-Na | feat: 기사별 근거와 출처를 반환하는 질의응답 API | [GL-MR-031](merge-requests/GL-MR-031.md) | [GL-CI-312328](pipelines.md#ci-312328) |
| 2026-12-18 | `9f1bef7fe04f` | JM-Na | feat: 현재 뉴스툰의 근거 문단과 출처 검색 | [GL-MR-030](merge-requests/GL-MR-030.md) | [GL-CI-312324](pipelines.md#ci-312324) |
| 2026-12-18 | `c324c1cf8ac5` | JM-Na | feat: 기사별 근거 문단 분할과 로컬 색인 | [GL-MR-029](merge-requests/GL-MR-029.md) | [GL-CI-312320](pipelines.md#ci-312320) |
| 2026-12-18 | `fcf2bbccdf90` | JM-Na | feat: 기사별 RAG 근거 자료 저장과 갱신 | [GL-MR-028](merge-requests/GL-MR-028.md) | [GL-CI-312311](pipelines.md#ci-312311) |
| 2026-12-18 | `8ce5b3e893bd` | JM-Na | test: 국내외 기사별 RAG 근거 자료와 검증 질문 추가 | [GL-MR-027](merge-requests/GL-MR-027.md) | [GL-CI-312299](pipelines.md#ci-312299) |
| 2026-12-18 | `9712c1f6659f` | JM-Na | feat: 관리자 공지 편집과 홈 공개 공지 연동 | [GL-MR-026](merge-requests/GL-MR-026.md) | [GL-CI-312278](pipelines.md#ci-312278) |
| 2026-12-18 | `1f86ca4534e4` | JM-Na | feat: 관리자 회원 검색과 상세 조회 및 이용 정지·해제 연동 | [GL-MR-025](merge-requests/GL-MR-025.md) | [GL-CI-312270](pipelines.md#ci-312270) |
| 2026-12-18 | `5300ecce4cc4` | JM-Na | feat: 관리자 경로와 배치 실행 및 단계별 현황 연동 | [GL-MR-024](merge-requests/GL-MR-024.md) | [GL-CI-312265](pipelines.md#ci-312265) |
| 2026-12-18 | `20636f4c3e89` | JM-Na | feat: 관리자 공지 CRUD와 홈 공개 조회 API 구현 | [GL-MR-023](merge-requests/GL-MR-023.md) | [GL-CI-312262](pipelines.md#ci-312262) · [GL-CI-312260](pipelines.md#ci-312260) |
| 2026-12-18 | `52e49445484e` | JM-Na | feat: 관리자 회원 검색과 이용 정지·해제 API 구현 | [GL-MR-022](merge-requests/GL-MR-022.md) | [GL-CI-312258](pipelines.md#ci-312258) · [GL-CI-312257](pipelines.md#ci-312257) |
| 2026-12-18 | `ab2175e98313` | JM-Na | feat: 관리자 뉴스툰 배치 비동기 실행과 실패 단계 재실행 구현 | [GL-MR-021](merge-requests/GL-MR-021.md) | [GL-CI-312252](pipelines.md#ci-312252) · [GL-CI-312251](pipelines.md#ci-312251) |
| 2026-12-18 | `1142f44576eb` | JM-Na | feat: 관리자 배치 실행 목록과 단계별 상세 조회 API 구현 | [GL-MR-020](merge-requests/GL-MR-020.md) | [GL-CI-312248](pipelines.md#ci-312248) · [GL-CI-312247](pipelines.md#ci-312247) |
| 2026-12-18 | `923eaf74253c` | JM-Na | feat: 회원가입과 JWT 로그인 및 관리자 권한 검사 구현 | [GL-MR-019](merge-requests/GL-MR-019.md) | [GL-CI-312243](pipelines.md#ci-312243) · [GL-CI-312242](pipelines.md#ci-312242) |
| 2026-12-18 | `3f0254f04cff` | JM-Na | feat: 국내외 뉴스툰 생성 Spring Batch 통합 | [GL-MR-018](merge-requests/GL-MR-018.md) | [GL-CI-312238](pipelines.md#ci-312238) · [GL-CI-312237](pipelines.md#ci-312237) |
| 2026-12-17 | `51b413c22c62` | JM-Na | feat: GMS 시연 실행별 호출 한도와 중복 전송 차단 | [GL-MR-017](merge-requests/GL-MR-017.md) | [GL-CI-312234](pipelines.md#ci-312234) · [GL-CI-312079](pipelines.md#ci-312079) |
| 2026-12-17 | `5be51053564d` | JM-Na | feat: 공개 뉴스툰 피드와 네 컷 상세·출처 조회 API 구현 | [GL-MR-016](merge-requests/GL-MR-016.md) | [GL-CI-312075](pipelines.md#ci-312075) · [GL-CI-312074](pipelines.md#ci-312074) |
| 2026-12-16 | `e619d5bba84c` | JM-Na | feat: 사전 제작 뉴스툰 로컬 등록과 중복·정정 처리 | [GL-MR-015](merge-requests/GL-MR-015.md) | [GL-CI-311946](pipelines.md#ci-311946) |
| 2026-12-15 | `89a4b01767b7` | JM-Na | feat: 뉴스툰 본편 4컷 이미지 생성과 로컬 저장 | [GL-MR-014](merge-requests/GL-MR-014.md) | [GL-CI-311799](pipelines.md#ci-311799) |
| 2026-12-15 | `47721fef1064` | JM-Na | feat: GMS 호출별 사용량과 기사별 예상 비용 기록 | [GL-MR-013](merge-requests/GL-MR-013.md) | [GL-CI-311775](pipelines.md#ci-311775) |
| 2026-12-15 | `bc3738b436b1` | JM-Na | feat: MOCK 기본 실행과 관리자 GMS 배치 경로 분리 | [GL-MR-012](merge-requests/GL-MR-012.md) | [GL-CI-311754](pipelines.md#ci-311754) |
| 2026-12-15 | `fba75a2774db` | JM-Na | docs: 사전 제작 뉴스툰과 관리자 GMS 시연 배치 기획 반영 | [GL-MR-011](merge-requests/GL-MR-011.md) | [GL-CI-311747](pipelines.md#ci-311747) |
| 2026-12-15 | `f8e940504276` | JM-Na | test: SSAFY GMS 대본 호환성과 사용량 응답 검증 | [GL-MR-010](merge-requests/GL-MR-010.md) | [GL-CI-311744](pipelines.md#ci-311744) |
| 2026-12-15 | `d1c3b490bf43` | JM-Na | feat: AI 용도별 모델 설정 분리와 입력·출력 토큰 제한 | [GL-MR-009](merge-requests/GL-MR-009.md) | [GL-CI-311736](pipelines.md#ci-311736) |
| 2026-12-15 | `6db47b9d6e8c` | JM-Na | feat: 기사 근거를 연결한 한국어 기승전결 4컷 대본 생성 | [GL-MR-008](merge-requests/GL-MR-008.md) | [GL-CI-311721](pipelines.md#ci-311721) |
| 2026-12-14 | `a1adf5e0e95e` | JM-Na | feat: 기사 이용 조건과 중복·정정 여부를 생성 전에 판정 | [GL-MR-007](merge-requests/GL-MR-007.md) | [GL-CI-311619](pipelines.md#ci-311619) |
| 2026-12-14 | `76aa697e3502` | JM-Na | feat: Global Voices RSS에서 영문 기사와 출처 정보 수집 | [GL-MR-006](merge-requests/GL-MR-006.md) | [GL-CI-311617](pipelines.md#ci-311617) |
| 2026-12-14 | `19d815ca59b3` | JM-Na | feat: 정책브리핑 정책뉴스를 일별로 수집해 기사 형식으로 변환 | [GL-MR-005](merge-requests/GL-MR-005.md) | [GL-CI-311521](pipelines.md#ci-311521) |
| 2026-12-14 | `758fd87c5787` | JM-Na | feat: 로컬 H2와 MyBatis로 기사·뉴스툰·회원 저장 기반 구성 | [GL-MR-004](merge-requests/GL-MR-004.md) | [GL-CI-311472](pipelines.md#ci-311472) |
| 2026-12-13 | `b4c89aeb4f2d` | JM-Na | feat: 뉴스툰 피드·상세·출처 API 계약과 모의 응답 추가 | [GL-MR-003](merge-requests/GL-MR-003.md) | [GL-CI-311463](pipelines.md#ci-311463) |
| 2026-12-11 | `c8c9cd113ca3` | euiseon5895 | feat: 프론트엔드 초기 UI 및 로컬 프로토타입 반영 | [GL-MR-002](merge-requests/GL-MR-002.md) | [GL-CI-311089](pipelines.md#ci-311089) |
| 2026-12-11 | `1b099ca036eb` | JM-Na | docs: AI 협업 작업 절차 추가 | [GL-MR-001](merge-requests/GL-MR-001.md) | [GL-CI-310996](pipelines.md#ci-310996) · [GL-CI-310993](pipelines.md#ci-310993) |
| 2026-12-11 | `938269d485b1` | JM-Na | chore: 뉴스툰 기본 구조와 GitLab 워크플로 구성 |  | [GL-CI-310989](pipelines.md#ci-310989) |
| 2026-12-11 | `5a9e36a58c8a` | JM-Na | docs: Global Voices 수집과 4컷 생성 기획 반영 |  |  |
| 2026-12-10 | `185848530ff9` | euiseon5895 | 기획서 |  |  |
