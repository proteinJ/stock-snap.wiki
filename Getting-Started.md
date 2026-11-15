# Getting Started

stock-snap을 처음 받아서 테스트를 돌리고, 사이트를 내 컴퓨터에서 띄워 보는 데까지 안내합니다. 10분이면 됩니다.

## 준비물

| 도구 | 버전 | 확인 명령 |
|---|---|---|
| Git | 최신 | `git --version` |
| Python | 3.12 (CI와 같은 버전) | `python3 --version` |
| GitHub SSH 키 | 등록되어 있어야 함 | `ssh -T git@github.com` |

pytest 9는 Python 3.9를 지원하지 않습니다. 3.10 이상이어야 하고, CI와 같은 3.12를 권장합니다.

## 1. 클론

```bash
git clone git@github.com:proteinJ/stock-snap.git
cd stock-snap
```

## 2. 가상환경과 의존성 설치

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

`.venv/`는 `.gitignore`에 들어 있어서 커밋되지 않습니다.

## 3. 테스트 실행

```bash
pytest
```

모든 테스트가 통과(`passed`)하면 준비가 끝난 것입니다. PR을 올리면 CI(`test` 체크)가 같은 명령을 실행합니다.

## 4. 사이트를 로컬에서 보기

`site/dora.html`은 같은 폴더의 `dora.json`을 읽습니다. 배포할 때는 deploy 워크플로가 `metrics/dora.json`을 `site/dora.json`으로 복사해 주므로, 로컬에서는 직접 복사합니다.

```bash
cp metrics/dora.json site/dora.json
cd site
python3 -m http.server 8000
```

- 메인 페이지: http://localhost:8000/
- DORA 대시보드: http://localhost:8000/dora.html

확인이 끝나면 `site/dora.json`은 지우세요. 배포 때 자동으로 만들어지는 파일이라 커밋하면 안 됩니다.

```bash
rm site/dora.json
```

## 5. DORA 지표 다시 계산하기

DORA 지표는 `scripts/dora.py`가 GitHub API로 계산합니다. 로컬에서 돌리지 말고 **Actions → dora → Run workflow**로 실행하세요. 로컬 실행에는 `GITHUB_REPOSITORY`, `GITHUB_TOKEN` 환경변수가 필요하고, 실행하면 `metrics/`, `reports/`, `docs/images/`의 파일이 바뀝니다.

## 다음에 읽을 문서

- 코드를 고치고 PR을 올리려면 → [[Development Guide]]
- 위 과정에서 오류가 나면 → [[Troubleshooting]]
- 위키 목차 → [[Home]]