# Alien agent skills

A skill that helps a coding agent add [Alien](https://alien.dev) to a repository. Alien provides
infrastructure for shipping a product into customers' own clouds, clusters and airgapped sites,
and keeping it updated there.

| Skill | Use it to |
|---|---|
| [`alien-integration`](skills/alien-integration/SKILL.md) | Add Alien to a repo: sign the `alien` CLI in with your approval, read the repo and propose a plan, prepare the Helm chart or Terraform, run `alien init` and `alien check`, publish the first release, and make a private test link to the Deployment Portal. |

This branch describes the next version of Alien. Its docs are at
[https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs](https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs) until it launches on alien.dev.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for Claude Code, Codex and other
agents:

```bash
npx skills add alienplatform/skills#v2
```

As a Claude Code plugin:

```bash
claude plugin marketplace add alienplatform/skills@v2
claude plugin install alien@alien-skills
```

Or copy `skills/alien-integration` into your agent's skills directory (for example
`~/.claude/skills/` or `.agents/skills/` in your repository).

## Use

From your repository, paste the prompt from **Copy prompt** in the Alien dashboard, or ask:

```text
Add Alien to this repo with the alien-integration skill. Show me the plan before changing anything.
```

## License

Apache-2.0
