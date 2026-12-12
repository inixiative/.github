<p align="center">
  <a href="https://www.inixiative.com/"><img src="https://raw.githubusercontent.com/inixiative/.github/main/icon-400x400.png" alt="inixiative" width="88" /></a>
</p>

<p align="center"><strong>Technology for cooperation.</strong></p>
<p align="center">
  <a href="https://www.inixiative.com/about/">Project map</a> ·
  <a href="https://www.inixiative.com/open-source/">Licenses</a> ·
  <a href="https://www.npmjs.com/org/inixiative">npm</a>
</p>

We build open-source libraries that let teams set their own rules in software. We also build tools that help AI coding agents learn how those teams work. Our [governance research](https://www.inixiative.com/governance/) asks how communities can try new rules and decide which ones to keep.

## Building blocks

**One rule language for your whole app.** Write a rule in code or build it on screen. Reuse it in filters, permissions and state machines.

| What you want to do | Library |
| --- | --- |
| Read the fields and relationships in a Prisma or JSON schema | [field-map](https://github.com/inixiative/field-map) |
| Check one record, filter a list or find matches with Prisma or SQL | [json-rules](https://github.com/inixiative/json-rules) |
| Decide who can act on a record using the data you already have | [permissions](https://github.com/inixiative/permissions) |
| Check whether a record can move from one state to another | [transitions](https://github.com/inixiative/transitions) |
| Let people build and edit rules in your interface | [rules-builder](https://github.com/inixiative/rules-builder) · [Try it](https://www.inixiative.com/rules-builder/) |

We use json-rules, transitions and rules-builder in production.

[**Template**](https://github.com/inixiative/template) is our example app. See how we use the libraries together in a complete SaaS product, or copy the code and build your own.

## Developer experience

[atlas](https://github.com/inixiative/atlas) checks your code map for drift. [gloss](https://github.com/inixiative/gloss) keeps explanations alongside the source. [config](https://github.com/inixiative/config) keeps the toolchain in sync across repos.

In Template, `bun run worktree:create` gives each branch its own databases, storage and ports. [See the development tools](https://www.inixiative.com/building-blocks/#developer-experience).

## Tools for coding in the agentic era

Run agents on your machine, choose what they can access and teach them how your team works.

- **[Foundry](https://github.com/inixiative/foundry)** runs Claude Code, Codex or Gemini in separate conversations on your machine. Record a correction with `/feedback <text>`. [Try the demo](https://www.inixiative.com/foundry/demo/).
- **[Kingdom](https://www.inixiative.com/kingdom/)** lets you give an agent access to one project’s issues and revoke that access without changing your GitHub login.
- **[Oracle](https://www.inixiative.com/oracle/)** tracks repeated corrections and improves the guidance your agents get. [Get beta updates](https://inixiative.substack.com/s/oracle).

The MIT packages behind these tools include [agent-session](https://github.com/inixiative/agent-session), [Archive](https://github.com/inixiative/archive) and [Signet](https://github.com/inixiative/signet). We’re building the [Kingdom CLI Proxy (KCP)](https://github.com/inixiative/kcp) to run commands through Kingdom. Foundry’s app is source-available and free to use at work. Kingdom and Oracle are closed source.

[**Do I Still Have a Job?**](https://bench.inixiative.com/) compares how coding agents do on the same tasks with and without human guidance. The results are from June 2026. More challenges are coming.

## Governance

**Make cooperation as cheap as communication.** Our [whitepaper](https://github.com/inixiative/whitepaper) explores how communities could borrow each other’s ways of choosing leaders and spending money. The people living with the results would decide which rules to keep. We’re proposing two projects.

- **[Inixiative](https://www.inixiative.com/governance/#planned)** would let backers release funds in stages by voting on each milestone.
- **Livestock** would use Inixiative to track ownership of cattle trusts in Uruguay and Argentina.

---

**Contributors:** Aron Greenspan · [Website](https://www.inixiative.com/) · [Substack](https://inixiative.substack.com) · [X](https://x.com/inixiative)
