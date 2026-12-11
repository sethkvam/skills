# Skills

Agent skills for Codex and Claude Code. Install one with the
[skills CLI](https://github.com/vercel-labs/skills):

```sh
bunx skills add sethkvam/skills --skill <name>
```

| Skill | What it does | Install |
|---|---|---|
| [git-ship](skills/git-ship/SKILL.md) | Stages, commits and optionally pushes in one checked step. It refuses `main`, force pushes, conflicts, sensitive filenames, and pushes to `master` that you did not ask for. | `bunx skills add sethkvam/skills --skill git-ship` |

## git-ship

git-ship checks every commit message with a bundled copy of the linter from
the [pr-writing](https://github.com/tjcages/skills) skill before it stages
anything. It needs only `zsh`, `bash` and `git`. The pr-writing skill itself is
optional; install it if you want its guidance for writing the message:

```sh
bunx skills add tjcages/skills --skill pr-writing
```

Pushes go through your agent's normal approval. In Claude Code, add an ask
rule so each push needs your confirmation:

```json
{ "permissions": { "ask": ["Bash(*git-ship.zsh *--push*)"] } }
```

Run the tests:

```sh
zsh skills/git-ship/tests/test-git-ship.zsh
```

## License

[MIT](LICENSE). `skills/git-ship/scripts/pr-lint.sh` is copied unchanged from
[tjcages/skills](https://github.com/tjcages/skills) under its own MIT license;
see [pr-lint.LICENSE](skills/git-ship/scripts/pr-lint.LICENSE).
