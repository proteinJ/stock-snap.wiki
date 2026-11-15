# Development Guide

코드를 고치고 PR을 올리기 전에 알아야 할 폴더 구조, 워크플로, 작업 규칙을 정리했습니다. 개발 환경이 아직 없다면 [[Getting Started]]부터 보세요.

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `.github/workflows/` | GitHub Actions 워크플로 4개 (아래 표) |
| `.github/ISSUE_TEMPLATE/` | Bug, Feature 이슈 템플릿 |
| `.github/pull_request_template.md` | PR 본문 템플릿 |
| `.github/CODEOWNERS` | 모든 PR에 @proteinJ 리뷰 요청 자동 지정 |
| `.github/dependabot.yml` | pip, GitHub Actions 의존성 주간 업데이트 |
| `.github/copilot-instructions.md` | Copilot 코딩 에이전트가 따르는 작업 규칙 |
| `scripts/` | 워크플로에서 실행하는 스크립트 (`dora.py`) |
| `src/` | 시세 수집, 분석 코드 (새 코드는 여기에) |
| `site/` | GitHub Pages로 배포되는 정적 사이트 (`index.html`, `dora.html`) |
| `tests/` | pytest 테스트 |
| `metrics/dora.json` | 주차별 DORA 지표 (dora 워크플로가 갱신) |
| `reports/` | 주간 DORA 리포트 (dora 워크플로가 생성) |
| `docs/` | 제안서, 리뷰 가이드, 대시보드 이미지 |

## 워크플로

| 워크플로 | 언제 실행되나 | 하는 일 |
|---|---|---|
| `ci` | main 대상 PR, main 푸시 | Python 3.12로 `pytest` 실행 (job 이름 `test`) |
| `pr-title` | PR 열기, 제목 수정, 푸시 | PR 제목이 Conventional Commits 형식인지 검사 |
| `deploy` | main 푸시, 수동 실행 | `metrics/dora.json`을 `site/`로 복사하고 GitHub Pages에 배포 |
| `dora` | 매주 월요일, 수동 실행 | DORA 4대 지표 계산 → `metrics/`, `reports/`, 대시보드 이미지 커밋 → deploy 실행 |

## 작업 흐름 (GitHub Flow)

1. **이슈**: Bug 또는 Feature 템플릿으로 만들고, 라벨을 유형 1개 + 우선순위 1개 + 영역 1개 붙입니다.
2. **브랜치**: main에서 `<type>/<이슈번호>-<짧은-설명>` 이름으로 만듭니다. 예: `feat/12-watchlist`, `docs/20-collab-guide`
3. **커밋**: Conventional Commits 형식 `<type>: <요약>`. 예: `feat: 관심 종목 로더 추가`
4. **PR**: 제목도 Conventional Commits 형식으로 쓰고, 본문 템플릿을 채우고, `Closes #이슈번호`를 적습니다.
5. **리뷰**: `[MUST]`는 반드시 고치고, `[SHOULD]`는 반영하거나 이유를 답합니다.
6. **머지**: `test`, `pr-title` 체크 통과 후 **Squash and merge**. PR 제목이 main의 커밋 메시지가 됩니다.

자세한 규칙: [CONTRIBUTING.md](https://github.com/proteinJ/stock-snap/blob/main/CONTRIBUTING.md), [REVIEW_GUIDE.md](https://github.com/proteinJ/stock-snap/blob/main/docs/REVIEW_GUIDE.md)

## 라벨

| 종류 | 라벨 |
|---|---|
| 유형 | `bug`, `enhancement`, `documentation`, `incident` |
| 우선순위 | `priority:p1` (급함), `priority:p2`, `priority:p3` |
| 영역 | `area:collector`, `area:analysis`, `area:site`, `area:workflow`, `area:dora` |

`incident` 라벨이 붙은 이슈는 DORA의 변경 실패율, MTTR 계산에 쓰입니다.

## 코드 규칙

- 의존성은 `requirements.txt`에 **버전을 고정**해서 추가합니다. 예: `requests==2.32.3`
- 새 함수에는 pytest 테스트를 함께 추가하고, 외부 API는 테스트에서 모킹합니다.
- 토큰은 환경변수(`GITHUB_TOKEN`)로만 쓰고, 코드나 로그에 출력하지 않습니다.
- 워크플로의 `permissions`에는 필요한 최소 권한만 적습니다.

## Copilot, Dependabot PR

- **Copilot**: 이슈의 Assignees에서 Copilot을 고르면 `copilot/*` 브랜치로 PR을 엽니다. 수정 요청은 리뷰 코멘트에 `@copilot`을 넣습니다.
- **Dependabot**: 매주 의존성 업데이트 PR을 엽니다. 제목은 `chore(deps): ...` 또는 `ci(deps): ...`라서 pr-title 체크를 통과합니다.
- 둘 다 일반 PR과 똑같이 리뷰하고 Squash 머지합니다.

## 다음에 읽을 문서

- 개발 환경 설치 → [[Getting Started]]
- 체크가 실패하거나 워크플로가 이상하면 → [[Troubleshooting]]
- 위키 목차 → [[Home]]