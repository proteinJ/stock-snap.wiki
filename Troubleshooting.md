# Troubleshooting

자주 겪는 문제와 해결 방법입니다.

## pr-title 체크 실패
- PR 제목을 `<type>: <요약>` 형식으로 고칩니다. 예: `feat: 관심 종목 로더 추가`
- 로그에 `Parameter token or opts.auth is required`가 있으면 step에 `env: GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`를 추가합니다.

## Copilot PR에서 체크가 안 돈다
PR 아래 **Approve and run workflows**를 누릅니다.

## Dependabot PR 충돌
PR에 `@dependabot rebase` 코멘트를 답니다.

## git branch -d가 "not fully merged"로 실패
Squash 머지 때문입니다. 머지를 확인했으면 `git branch -D <브랜치>`로 지웁니다.

## DORA 대시보드가 비어 있다
- 로컬: `cp metrics/dora.json site/dora.json` 후 다시 엽니다.
- 배포 사이트: **Actions → dora → Run workflow**를 실행합니다.

## 관련 문서
- [[Getting Started]]
- [[Development Guide]]
- [[Home]]