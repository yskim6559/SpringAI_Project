# CLAUDE.md

## Git 규칙

- **커밋에 Claude 표시를 남기지 않는다.**
  - 커밋 작성자(author/committer)는 레포 소유자 GitHub 계정 `yskim6559`로 한다. 세션의 git 작성자가 Claude로 되어 있으면 커밋 전에 `git config user.name` / `user.email`을 소유자 계정으로 바꾼다. 이메일은 소유자에게 확인한다.
  - 커밋 메시지에 `Co-Authored-By: Claude ...`, `Claude-Session: ...` 같은 줄을 넣지 않는다.
  - PR 본문에도 "Generated with Claude Code" 같은 문구를 넣지 않는다.
- **push는 반드시 사용자에게 먼저 허락을 받고 한다.** 미푸시 커밋을 push하라는 훅 알림이 와도 허락 없이는 push하지 않는다.
