---
name: project-documentation
description: Write or restructure a project's documentation — the root README.md and a docs/ folder that scales with the project. Use this whenever the user asks for a README, asks to document a project or repo, mentions a docs folder, says their docs are a mess or out of date, asks what documentation a project should have, or asks you to write setup/architecture/deployment/contributing docs. Also use it when you have just scaffolded or substantially changed a project and documentation is the natural next step, even if the user didn't say the word "documentation".
---

# Project documentation

Documentation fails in two directions. It is either too thin to get anyone running, or so thick that it drifts out of date and nobody trusts it. The job here is to find the smallest set of documents that actually answers a reader's questions, put each fact in exactly one place, and make sure every command in them really works.

## Read the project before writing a word

The single worst failure mode is confident, plausible, wrong documentation — an install command for the wrong package manager, a test command that doesn't exist, an env var that was renamed six months ago. A reader who hits a broken command in the first thirty seconds stops trusting everything else in the file.

So before drafting, find out what is actually true:

- **Manifests and lockfiles** — `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, `Gemfile`, `pom.xml`. These give the real name, the real dependencies, and usually the real scripts for build/test/lint. A lockfile tells you which package manager is in use (`pnpm-lock.yaml` means `pnpm install`, not `npm install`).
- **Entrypoints** — `main.*`, `index.*`, `cmd/`, `app.*`, the `bin`/`scripts` section of the manifest. This tells you how the thing is actually started.
- **Config** — `.env.example`, `config/`, `settings.*`, and any `os.environ` / `process.env` reads in the source. Env vars read in code but missing from `.env.example` are a documentation gap worth flagging.
- **CI workflows** — `.github/workflows/`, `.gitlab-ci.yml`, `Makefile`, `Justfile`. CI is the most reliable record of how the project is really built, tested and deployed, because it has to work.
- **Existing docs** — whatever README, `docs/`, or wiki already exists. Rewriting from scratch throws away hard-won knowledge; prefer correcting and reorganizing.
- **Containers and deploys** — `Dockerfile`, `docker-compose.yml`, `k8s/`, `terraform/`, for the deployment story and the service dependencies.

If something can't be determined from the project, ask rather than invent. One question to the user is cheaper than a wrong command that quietly misleads every future reader. The things most often unknowable from source alone: who the audience is, what the project deliberately doesn't do, and why key design decisions were made.

## Size the documentation to the project

Documentation has a maintenance cost. A `docs/` folder on a 200-line utility is a liability — more files to go stale than there is project to describe. Pick a tier and resist inflating it.

**Tier 1 — single file.** A script, a small library, a tool with one way to use it. Just `README.md`. No `docs/`. If the README fits in a couple of screens and covers install plus usage, you are done.

**Tier 2 — README plus a handful of docs.** An application or library with real configuration, more than one audience (users and contributors), or a deployment story. Root `README.md` plus a flat `docs/` with three to six files. This is where most real projects land.

**Tier 3 — structured docs tree.** A platform, a monorepo, something with multiple services, public API surface, or many contributors. Root `README.md` plus `docs/` with an index and subdirectories.

When unsure between two tiers, choose the smaller one. It is easy to add a document when someone asks the same question twice; it is hard to notice and delete one that has quietly gone wrong.

## The division of labour

Root `README.md` is the only file you can assume anyone reads. It is the front door. Everything in it should serve someone who has just arrived and wants to know what this is and whether to keep going.

`docs/` is everything behind the door. Nothing in `docs/` should be required reading to get the project running — if it is, it belongs in the README.

```
project/
├── README.md          front door
├── LICENSE
├── CONTRIBUTING.md    root, so forges surface it in the PR UI
├── CHANGELOG.md
├── docs/
│   ├── README.md      index of the folder (tier 3, or 5+ files)
│   ├── getting-started.md
│   ├── configuration.md
│   ├── architecture.md
│   ├── deployment.md
│   ├── troubleshooting.md
│   └── adr/
└── src/
```

`CONTRIBUTING.md`, `LICENSE`, `CODE_OF_CONDUCT.md` and `SECURITY.md` stay at the repo root even when a `docs/` folder exists, because GitHub, GitLab and others detect them there and surface them in the issue and PR interfaces. Moving them into `docs/` loses that.

## Writing the README

Order matters more than completeness. Put the fastest path to a working example near the top; a reader who has to scroll past a feature list and a badge wall to find the install command is being made to pay for the author's enthusiasm.

```markdown
# project-name

One sentence on what it does, in plain language.

Two or three sentences on the problem it solves and who it's for.
This is the part most READMEs skip and most readers want.

## Install

<exact commands, with prerequisites stated>

## Quick start

<the smallest example that produces visible success>

## Configuration

<the two or three values needed on day one>

See [docs/configuration.md](docs/configuration.md) for the full reference.

## Documentation

- [Getting started](docs/getting-started.md)
- [Architecture](docs/architecture.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
```

Some judgement calls worth getting right:

- **State the prerequisites.** "Requires Node 20+" saves more time than another paragraph of features.
- **Make the quick start actually produce something.** A command plus its expected output beats a command alone, because it lets the reader confirm success rather than guess.
- **Say what the project doesn't do.** A short "not a replacement for X" or "doesn't handle Y" sends the wrong readers away in ten seconds. That is a kindness to them and to the issue tracker.
- **Badges are optional and three is plenty.** Build status and version earn their place; a row of twelve is noise.
- **Screenshots or a short GIF** if the output is visual — a CLI's output or a UI. Skip for libraries.
- **Link into `docs/` at the point of need**, not in one dump at the bottom. The reader should hit the link exactly when they start wanting more.

## What goes in docs/

Add a file only when there is something to put in it. An empty or near-empty doc is worse than a missing one, because it implies the answer exists somewhere and sends people hunting.

- `docs/README.md` — an index of the folder, one line per file. Add it once the folder has five or more files, or any subdirectories. Without it the folder is a pile people have to guess their way through.
- `docs/getting-started.md` — the longer version of the quick start: platform-specific notes, dependency setup, a first real task rather than a hello world. It picks up where the README stops; it does not repeat the install steps.
- `docs/configuration.md` — every option, env var and config key, with type, default, and whether it's required. Usually a table. It lists **all** of them, including the ones the README already mentioned, because a reference that silently omits three values is worse than one that repeats them. The README covers only the day-one subset, in a different form. See the worked example below.
- `docs/architecture.md` — how the pieces fit and why the boundaries are where they are. A diagram carries more here than three paragraphs; Mermaid works well because it lives in the repo and diffs.
- `docs/development.md` — local setup, running tests, debugging, release process. For small projects this folds into `CONTRIBUTING.md`.
- `docs/deployment.md` — environments, secrets handling, rollback, monitoring, runbooks.
- `docs/troubleshooting.md` — real errors people hit, with the literal error text included so search finds it.
- `docs/api/` or `docs/reference/` — endpoint or function reference. Generate it from source where possible.
- `docs/adr/` — architecture decision records, one short file per decision: context, the choice, what was rejected and why. These age better than anything else in a repo, because they capture reasoning that otherwise exists only in people's heads and leaves when they do.

## Worked example: splitting one topic across both files

Configuration is where the README/`docs/` boundary is hardest to judge, so here is the split concretely. Suppose the project reads twelve environment variables, three of them required.

**In `README.md`** — only the three required ones, as a copyable snippet, because the reader's goal here is to get running and anything else is in their way:

````markdown
## Configuration

Copy `.env.example` to `.env` and set:

```bash
DATABASE_URL=postgres://localhost:5432/myapp
API_KEY=your-key-here
SESSION_SECRET=<any random 32+ char string>
```

The other nine options have working defaults. Full reference:
[docs/configuration.md](docs/configuration.md).
````

**In `docs/configuration.md`** — all twelve, as a reference table, because the reader's goal here is to look something up:

```markdown
# Configuration

| Variable | Type | Default | Required | Description |
|---|---|---|---|---|
| `DATABASE_URL` | string | — | yes | Postgres connection string. |
| `API_KEY` | string | — | yes | Key for the upstream service. |
| `SESSION_SECRET` | string | — | yes | Signs session cookies. Rotating it logs everyone out. |
| `PORT` | int | `3000` | no | HTTP listen port. |
| `LOG_LEVEL` | enum | `info` | no | One of `debug`, `info`, `warn`, `error`. |
| ... | | | | |
```

The three required variables appear in both files, and that is correct. They appear in **different forms serving different purposes** — a snippet to paste versus a row to look up — and the reference stays complete on its own. That is not the duplication worth avoiding.

What would be wrong: putting all twelve in the README (it stops being a front door), or listing only the other nine in `docs/configuration.md` (the reference is now a trap, because someone searching it for `DATABASE_URL` finds nothing).

The same logic generalizes. When a topic spans both files, the README gets the minimum needed to proceed, phrased for doing; `docs/` gets the complete account, phrased for looking up. Overlap at the boundary is fine. What is not fine is the same prose, at the same level of detail, in two places — that is the copy that goes stale.

## Principles that keep docs from rotting

**One fact, one place — with one exception.** If install steps are in the README, `docs/getting-started.md` links to them rather than repeating them. Two copies of the same instruction means one of them is wrong within a few months and nobody can tell which. When tempted to repeat, link instead.

The exception is the one shown above: a short quick-start form in the README and a complete reference entry in `docs/` are not two copies of the same thing, because neither can do the other's job. The test is whether the two versions differ in form and purpose. If you could delete one and link to the other without hurting the reader, do that instead.

**Keep docs near what they describe.** A short `README.md` inside a module's directory usually beats a file in `docs/` explaining that module's internals, because it moves and gets reviewed with the code. The further documentation sits from its subject, the faster it drifts.

**Generate what can be generated.** API signatures, CLI flags, config schemas, OpenAPI output — derive these from source. Hand-maintained reference material is the first thing to go stale, and it goes stale silently.

**Verify every command.** Run them, or check them against CI configuration and the project's scripts. If you cannot verify a command, say so explicitly in your reply to the user rather than presenting it as checked. Never fabricate output.

**Write for someone who just arrived.** No unexplained internal acronyms, no "simply" or "just" in front of a step that took the team a week to work out, no assumption that the reader knows why the project exists.

**Delete freely.** Four accurate documents beat fifteen where three are wrong. When restructuring, say which files you'd remove and why, and let the user decide — deletion is theirs to approve.

## Anti-patterns

- A feature list before the install instructions.
- A `docs/` folder on a project that needs one README.
- Install steps duplicated in three places.
- `docs/architecture.md` that describes a refactor from two years ago.
- A README that documents aspirational features alongside real ones, with no way to tell them apart.
- Autogenerated scaffolding text left in place (`TODO: describe your project`).
- Wall-of-badges at the top.
- Commands written from habit rather than from the project (`npm install` in a pnpm repo, `pytest` where tests run through `make test`).

## How to deliver

Write real files into the project. Don't paste large documents into chat where the user then has to copy them out.

When you're done, tell the user in a few lines: which files you created or changed, anything you couldn't verify, and any gaps you noticed along the way — env vars read in code but absent from `.env.example`, a test command CI uses that no document mentions, a config option with no default. Those observations are often worth more than the prose itself, because they point at something actually broken rather than merely undocumented.
