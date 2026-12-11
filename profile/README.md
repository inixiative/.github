<p align="center">
  <a href="https://www.inixiative.com/"><img src="https://raw.githubusercontent.com/inixiative/.github/main/icon-400x400.png" alt="inixiative" width="88" /></a>
</p>

<p align="center"><strong>Technology for cooperation.</strong></p>
<p align="center">
  <a href="https://www.inixiative.com/about/">Project map</a> ·
  <a href="https://www.inixiative.com/open-source/">Licenses</a> ·
  <a href="https://www.npmjs.com/org/inixiative">npm</a>
</p>

We packaged a decade of work on SaaS apps into a [template](https://github.com/inixiative/template) and libraries you can use on their own. Then a coding agent built a second sign-in system in a project that already had one. We built [Foundry](https://github.com/inixiative/foundry) to help agents learn how you work. One lesson is to check what’s already there before writing new code.

## Building blocks

**[Start with template](https://github.com/inixiative/template)** if you want the whole app. You own the code for sign-in, teams, permissions, encryption, audit logs, jobs, webhooks, live updates and email.

| To do this in an existing app | Use |
| --- | --- |
| Read a Prisma client or JSON Schema | [field-map](https://github.com/inixiative/field-map) |
| Run the same rule in memory, in Prisma and in SQL | [json-rules](https://github.com/inixiative/json-rules) |
| Check access against your own records | [permissions](https://github.com/inixiative/permissions) |
| Decide who can move a record from one state to another | [transitions](https://github.com/inixiative/transitions) |
| Let people edit rules the engine can run | [rules-builder](https://github.com/inixiative/rules-builder) · [Demo](https://www.inixiative.com/rules-builder/) |

Aron Greenspan’s team uses json-rules, transitions and rules-builder in production.

## Developer experience

[atlas](https://github.com/inixiative/atlas) checks your code map for drift. [gloss](https://github.com/inixiative/gloss) keeps explanations alongside the source. [config](https://github.com/inixiative/config) keeps the toolchain in sync across repos.

In template, `bun run worktree:create` gives each branch its own databases, storage and ports. [See the development tools](https://www.inixiative.com/building-blocks/#developer-experience).

## Agentic

**Agents that learn how you work.** For example, you tell your agent, “Write a failing test first.” A week later, you report a different bug in a fresh session. The agent starts with the test.

- **[Foundry](https://github.com/inixiative/foundry)** runs Claude Code and Codex in separate threads on your machine. Record a correction with `/feedback <text>`. [Try the demo](https://www.inixiative.com/foundry/demo/).
- **[Kingdom](https://www.inixiative.com/kingdom/)** lets you give an agent access to one project’s issues and revoke that access without changing your GitHub login.
- **[Oracle](https://www.inixiative.com/oracle/)** tracks repeated corrections and improves the guidance your agents get. [Join the beta waitlist](https://inixiative.substack.com/s/oracle).

The MIT packages behind these tools include [agent-session](https://github.com/inixiative/agent-session), [Archive](https://github.com/inixiative/archive) and [Signet](https://github.com/inixiative/signet). We’re building the [Kingdom CLI Proxy (KCP)](https://github.com/inixiative/kcp) to run commands through Kingdom. Foundry’s app is source-available and free to use at work. Kingdom and Oracle are closed source.

[**Do I Still Have a Job?**](https://bench.inixiative.com/) compares solo coding agents with work a human steered. The results are from June 2026. More challenges are coming.

## Governance

The [whitepaper](https://github.com/inixiative/whitepaper) explores how people and their agents can cooperate under rules they choose. Both projects below are proposals.

- **[Inixiative](https://www.inixiative.com/proposals/platform/)** would let backers release funds in stages by voting on each milestone.
- **Livestock** would use Inixiative to track ownership of cattle trusts in Uruguay and Argentina.

---

**Contributors:** Aron Greenspan · [Website](https://www.inixiative.com/) · [Substack](https://inixiative.substack.com) · [X](https://x.com/inixiative)
