# wake-on-lan-pc workspace

Personal project: a Raspberry Pi 3B image that wakes my PC over the LAN (Wake-on-LAN) and is
reachable through Tailscale. Shared notes for Claude sessions anywhere under
`~/projects/personal/wake-on-lan-pc`.

Sessions started in a subfolder have their own memory folder. The shared knowledge for this workspace is in:

- `~/.claude/projects/-home-vlima-projects-personal-wake-on-lan-pc/memory/`: start with `MEMORY.md` (index, one line per topic) and read the topics that apply to the task.
- `docs/claude-wiki/`: longer explainers (create it when the first one is written).
- `tasks/`: one folder per task (`README.md` with status and next steps); finished tasks in `tasks/done/`. If the session is about a task, read its README first.

When you learn something that other sessions here would need, save it in that memory folder (and update `MEMORY.md`), not only in the session's own memory.

## Repo rules
- This is a personal project, not Padtec work: the Padtec rules (sandbox-vlima-misc, Jira, Gerrit) do not apply here.
- The repo is public on GitHub (`vitorml34/wake-on-lan-pc`). Task folders and docs live in it;
  commit and push them directly with a short `docs:` message.
- Never commit private data (PC MAC, Wi-Fi credentials, Tailscale keys): keep it in git-ignored
  files (`secrets/`, `*.env`).
