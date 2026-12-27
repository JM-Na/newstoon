# 뉴스툰 협업 기록

2026년 12월 27일 보존한 GitLab 기록입니다. 당시 번호와 상태를 살리고 개인 이메일과 내부 운영 정보를 정리했습니다. 시각은 한국 표준시 기준입니다.

| 기록 | 남긴 내용 |
| --- | --- |
| [이슈 92건](issues/README.md) | 완료 84건 · 열림 8건 · 직접 작성 노트 15건 |
| [MR 88건](merge-requests/README.md) | 병합 84건 · 미병합 종료 4건 · 변경 버전 110개 · 직접 작성 노트 78건 |
| [기본 브랜치 커밋 87개](main.md) | 원래 작업 커밋과 최종 병합 결과는 각 MR에서 확인 |
| [커밋 댓글 2건](commit-comments.md) | 검토 대상 커밋과 작성 시각 |
| [파이프라인 194건](pipelines.md) | 작업 548건 · 성공과 실패, 취소 이력 |

## 검토와 수정 과정

- [GL-MR-002](merge-requests/GL-MR-002.md)에서는 검토 의견과 검토 시점의 파일 위치, 해결 여부를 확인할 수 있습니다.
- [GL-MR-065](merge-requests/GL-MR-065.md)에서는 시연 환경 구성을 위해 쌓은 작업 커밋 6개가 하나의 결과로 합쳐진 과정을 볼 수 있습니다.
- [GL-MR-078](merge-requests/GL-MR-078.md)은 병합 없이 닫혔습니다. 릴스 화면 변경은 [GL-MR-082](merge-requests/GL-MR-082.md)에서 최종 병합됐습니다.

## 당시 미완료 기록

열린 이슈는 [GL-ISSUE-067](issues/GL-ISSUE-067.md), [GL-ISSUE-068](issues/GL-ISSUE-068.md), [GL-ISSUE-069](issues/GL-ISSUE-069.md), [GL-ISSUE-071](issues/GL-ISSUE-071.md), [GL-ISSUE-072](issues/GL-ISSUE-072.md), [GL-ISSUE-073](issues/GL-ISSUE-073.md), [GL-ISSUE-074](issues/GL-ISSUE-074.md), [GL-ISSUE-075](issues/GL-ISSUE-075.md)입니다.

병합 없이 닫힌 MR은 [GL-MR-068](merge-requests/GL-MR-068.md), [GL-MR-075](merge-requests/GL-MR-075.md), [GL-MR-078](merge-requests/GL-MR-078.md), [GL-MR-087](merge-requests/GL-MR-087.md)입니다.

## 읽는 법

- 이슈와 MR은 원래 번호를 사용합니다. 관련 기록은 본문과 댓글의 참조와 GitLab의 연결 정보를 바탕으로 묶었습니다. 연결 정보만으로 구현 완료를 판단하지 않습니다.
- 두 팀원의 GitHub 계정은 [JM-Na](https://github.com/JM-Na)와 [euiseon5895](https://github.com/euiseon5895)입니다. 프로젝트 자동화 계정은 Project-Bot-1과 Project-Bot-2로 표시했습니다. 커밋 작성자와 커미터, 리뷰 작성자와 승인자를 구분했습니다. 자동화 계정으로 실행된 작업을 특정 개인에게 귀속하지 않습니다.
- 직접 작성한 노트에는 원 작성자 여부를 표시했습니다. 명시적인 승인, 검토 요청과 댓글을 구별했습니다. 원래 검토 위치의 행은 편집 전 소스의 위치입니다.
- 자동 노트 846건은 집계 및 기록 연결에 반영했습니다. 민감한 원본 JSON과 패치, 발표·업로드 자료, 실행 로그는 제외했습니다. 이 문서는 이전한 기록이며 새 플랫폼에서 발생한 활동으로 집계하지 않습니다.

## 커밋 찾기

표의 SHA는 두 팀원의 GitHub 계정을 연결한 이력 기준입니다. 보관용 PR의 비교 화면에는 계정 연결 전 커밋 번호가 남아 있습니다. GitLab의 원래 작성자와 작성 시각은 각 항목의 본문과 댓글에서 확인할 수 있습니다.

원래 GitLab 464개와 로컬 135개에서 중복을 제외한 495개 커밋을 보존했습니다. 여기에 임시 병합 결과도 포함됩니다. 커밋 수는 개인별 기여량을 나타내지 않습니다.

전체 로컬 복제본에서 `git show <SHA>`로 작업을 확인할 수 있습니다. 일반 브랜치에 없는 작업 커밋은 `refs/archive/` 아래에 보관합니다. 기본 브랜치만 복제하면 이 기록의 문서는 보이지만 일부 작업 커밋은 조회되지 않습니다.

[프로젝트로 돌아가기](../../README.md)
