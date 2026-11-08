# Governance

opsinjs is developed by Claude Code and owned by
[@prashantonomy](https://github.com/prashantonomy), who holds admin rights and the final
say.

## Roles

| Role | Who | Can |
| --- | --- | --- |
| Owner | @prashantonomy | Everything, including settings, secrets, releases and enforcing the code of conduct |
| Maintainer | Claude Code, working for the owner | Triage issues, review and merge pull requests, keep the docs current, prepare releases |
| Contributor | Anyone | Open issues, discussions and pull requests |

## Decisions

1. **Small changes**, such as a fix, a docs correction or an example, need the gates to
   pass and a maintainer review.
2. **Larger changes** need an issue first: a token change, a new component or pattern, a
   change to the Health doctrine, or a breaking API change. The approach is agreed in the
   issue before anybody writes code.
3. **Architecture decisions** are recorded in [`decisions/`](decisions/), one numbered
   record each. A new record arrives as a pull request.
4. **A clinical question nobody here can review** is answered by saying so on the page,
   never by guessing.

## Pull requests

1. Every change reaches `main` through a pull request, the maintainer's own included.
   Nobody pushes to `main` directly, and a branch ruleset enforces it.
2. CI must pass. Its Verify job runs `pnpm typecheck`, `pnpm lint`, `pnpm check`, a
   production build and the live `llms.txt` check, and its Title job checks the pull
   request title. The ruleset requires both.
3. Pull requests are squash merged, and the title becomes the commit on `main`.

## Issues and labels

| Label | Means |
| --- | --- |
| `safety` | Could lead somebody to misread their own health data. Triaged before everything else |
| `bug` | Something renders or behaves wrongly |
| `documentation` | A docs page is wrong, missing, unclear or stale |
| `proposal` | A new component, pattern or token change, waiting for agreement |
| `good first issue` | Small and well described |
| `dependencies` | Opened by Dependabot |

## Docs

The documentation is code. It lives in this repository, changes in the same pull request
as the code it describes, and deploys from `main`. `pnpm check` verifies every page's
frontmatter, outline, links and word budget, the generated tables and the machine
surfaces, and a scheduled check reports pages past their `reviewed` date.

## Dependencies

The versions in `apps/www/package.json` are exact pins, and a published package takes
ranges in its `dependencies` and `peerDependencies`, as AGENTS.md section 5 explains. The
maintainer bumps the pins by hand, and Dependabot opens no version updates for npm.
Dependabot does two things here. It opens a security update when an advisory names a
dependency, and it opens a weekly pull request for the GitHub Actions. Either one is merged
only when the gates pass and the pin rules allow it. Vercel builds no preview for a
`dependabot/` branch (`apps/www/vercel.json`).

## Releases

opsinjs publishes four packages to npm, `@opsinjs/react`, `@opsinjs/tokens`,
`@opsinjs/color` and `opsinjs`, at one shared version on the 0.x line
([ADR 0030](decisions/0030-opsinjs-ships-as-npm-packages.md)). The owner holds the npm
organisation. Merging the Changesets pull request `chore(release): version packages`
cuts a release, and GitHub Actions publishes it with provenance.
[RELEASING.md](RELEASING.md) is the procedure. Each package's `CHANGELOG.md` records its
releases, and the [changelog](https://opsinjs.pensievelabs.org/docs/changelog) records
every change a user would notice.

## Changing this document

A change to this document needs the owner's approval.
