# Git Workflow Policies: Git 워크플로우 정책

- 사용자가 명시하지 않으면 `git commit`, `git push`, `git merge`, `git rebase`를 수행하지 않는다.
- `git reset --hard`, `git checkout --`, `git push --force` 등 파괴적 명령은 명시 요청이 있을 때만 수행한다.
- (Opt.) 작업 시작/종료 시 `git status`로 변경 범위를 점검한다.
