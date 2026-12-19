# Agentic coding with Claude Code: a project setup playbook

Last updated: 18 December 2026

## What this is

This is a complete project setup for developers who want Claude Code to do the development while they act as product owner. You give ideas and review a small set of changes. Agents write the issues, the code and the tests, review each other’s work, and merge what is safe to merge.

You get two things:

- **A playbook** that explains each piece: the rules file, the issue-to-merge workflow, agent review, CI, linting, a push guard and a secrets sandbox.
- **A starter prompt** at the end. Paste it into Claude Code in your own project and it builds the same setup, adapted to your stack and your issue tracker.

### What was tested

The setup was built and used on one real project: Python, GitHub Issues, a private GitHub repository on the free plan, and macOS. Every claim about that combination comes from running it.

The other stacks (Spring Boot, Scala, Node.js, Go, Rust and .NET), Jira and Linux are translations that have not been run. They are marked as such, and the prompt tells the agent to test each part and report. Claude Code’s settings also change between versions, so check the settings reference for the version you run.

## The setup at a glance

The setup is thirteen pieces. Each rule that matters is enforced by a file, a check or a setting, not only written down.

| Piece | Where it lives | What it does |
| --- | --- | --- |
| Project rules | `CLAUDE.md` | Goals, commands, architecture, invariants, policies and the workflow. Every agent reads it first. |
| Specs | `docs/product-spec.md`, `docs/tech-spec.md` | What and why, and how. The specs win over `CLAUDE.md`. |
| Product guide | `docs/product/`, `docs/product/changelog.md` | Plain-language guide to what is built. Updated in the same pull request as the change. |
| Issues | GitHub Issues or Jira | Every change starts from an issue with acceptance criteria. No issue, no branch. |
| Pull request template | `.github/pull_request_template.md` | Records what changed, how it was tested, who wrote it and who reviewed it. |
| CI | `.github/workflows/ci.yml` | One job named `test`: install from the lock file, lint, check formatting, run tests against a disposable database. |
| Lint and format | The build file | One tool, run the same way locally and in CI. |
| Push guard | `.githooks/pre-push` | Rejects any push to a protected branch, by default `main`. Useful where branch protection is not available. |
| Secrets guard | `.claude/settings.json` | Deny rules stop Claude’s file tools reading key files. The sandbox stops shell commands and scripts reading them. |
| Keys location | `~/.config/<project>/` | Real keys live outside the project folder. The app looks there first. |
| Config example | `.env.example` or the stack’s equivalent | Every setting with a placeholder and a comment. Never a real value. |
| Lessons file | `docs/lessons.md` | One line per mistake and the rule that prevents it. Important lessons become checks. |
| Review label and stages | GitHub and the issue tracker | A `needs owner review` label on pull requests, and the work grouped into stages done one at a time. |

Claude also keeps private memory notes per project, such as “keep replies short”. The prompt states the working preferences so a new project starts with them.

## How the work flows

You are the product owner: you give ideas and review only what falls in your area. One Claude session coordinates each issue from idea to merge.

1. You describe a feature or problem in plain words.
2. The coordinator writes an issue with acceptance criteria and the spec section it traces to.
3. The coordinator plans the work, then picks a model by difficulty: Haiku for small mechanical changes, Sonnet for ordinary feature work, Opus for hard or risky work.
4. The work happens on one branch per issue. Tests are written with the change and must pass.
5. The coordinator pushes the branch and opens one pull request linked to the issue.
6. A fresh agent that did not write the code reviews it against the issue and `CLAUDE.md`.
7. Findings are fixed with new commits, never force-pushes. The reviewer, not the author, confirms they are closed.
8. If the review has no open findings and CI is green, the coordinator squash merges and deletes the branch. Owner-review pull requests wait for you instead.

### Who reviews

The reviewer is one model step above the author. Review by a second model costs extra usage on every pull request; on the source project it found must-fix problems in at least three of the five setup pull requests.

| Written by | Reviewed by |
| --- | --- |
| Haiku | Sonnet |
| Sonnet | Opus |
| Opus | The strongest model you have |
| The strongest model | A fresh copy of itself |
| Several models | One step above the strongest author |
| Unknown | The strongest model |
| Any owner-review pull request | Never below Opus |

### What waits for you

These pull requests are labelled `needs owner review` and are never merged by an agent:

- Changes to the product’s safety and privacy behaviour. You name these once, when you set up: for example consent, encryption, data retention or tenant isolation.
- Database migrations.
- A new external service or data store.
- A change to a product decision in the product spec or an invariant in the tech spec.
- Changes to `CLAUDE.md`, `.github/` or `.claude/settings.json`.

When it is unclear whether a pull request belongs on this list, it does. If the agent opens pull requests from your own GitHub account, GitHub sends you no notification. The label and a message in the session are how you find out.

## CLAUDE.md

`CLAUDE.md` is one file of under 100 lines with nine parts. Keep it short: it is loaded into every session, and long files get skimmed.

| Part | What goes in it |
| --- | --- |
| Opening paragraph | What the product is in two sentences, links to the specs, and “the specs win over this file”. |
| Goals | Three or four outcomes the product must deliver, and what is out of scope. |
| Commands | The exact commands to install, run, test, lint, format and migrate. |
| Architecture | Stack, folder layout, and the invariants that must be enforced in code. |
| Behaviour rules | Domain rules for the product: what it must never do, say or promise. |
| Design style guide | Tone, theme tokens, fixed vocabulary. Only if the project has a user interface. |
| User experience guidelines | How screens and flows should behave. Only if the project has a user interface. |
| Constraints and policies | Secrets rule, test data only, what needs asking first, “smallest change that solves the issue”. |
| Repository etiquette | Issue-driven work, branching, commits, pull requests, agent review, who merges, owner review. |

The last two parts copy across projects almost unchanged, and the starter prompt carries their full text. The first seven are written fresh for each project, from its own specs.

## Secrets and sandbox

Agents are kept away from real keys by two layers in `.claude/settings.json`, plus keeping the keys outside the project folder.

- **Deny rules** stop Claude’s own file tools from opening key files.
- **The sandbox** stops every shell command an agent runs, including scripts it writes and `grep -r`, from reading them. Deny rules alone do not: before the sandbox was on, a script written by the agent could read a dummy `.env` file.
- **Keys live in `~/.config/<project>/`**, not in the project folder. The app looks there first and falls back to the project folder.

The tested file, from the Python project, with the project name as a placeholder:

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "enableWeakerNetworkIsolation": true,
    "filesystem": {
      "denyRead": ["~/.config/<project>"],
      "allowRead": ["./.env.example"],
      "allowWrite": ["~/.cache/uv"]
    }
  },
  "permissions": {
    "deny": [
      "Read(~/.config/<project>/**)",
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(!**/.env.example)",
      "Read(**/.secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/*.p12)",
      "Read(**/*.pfx)",
      "Read(**/*.p8)",
      "Read(**/*.jks)",
      "Read(**/*.keystore)",
      "Read(**/id_rsa*)"
    ]
  }
}
```

### Why each sandbox line is there

| Setting | Why |
| --- | --- |
| `allowUnsandboxedCommands: false` | An agent cannot step outside the sandbox for one command. |
| `enableWeakerNetworkIsolation: true` | Without it, on macOS, the GitHub command line tool failed its certificate check and could not open pull requests. |
| `denyRead` | Blocks the keys folder for shell commands. |
| `allowRead` | Keeps the example config readable, because the `.env.*` pattern would otherwise block it. |
| `allowWrite` | Lets the package manager write its download cache, which sits outside the project. |

The `!` line in the deny list is an exception: it keeps `.env.example` readable while every other `.env.*` file stays blocked. Listing secret file names one by one leaves gaps such as `.env.prod`.

### What it costs

- Agents cannot start the app with real keys. You start it when real keys are needed.
- Agents cannot use local ports. Database tests run only in CI, and an agent cannot run a local server. One setting, `sandbox.network.allowLocalBinding`, turns local ports on.
- A key file left in the project folder makes the test runner fail under the sandbox, because it cannot even look at the file. Keep keys in `~/.config/<project>/`.
- Git cannot rewrite `.claude/settings.json` from inside the sandbox. A pull that changes that file can stop halfway; run it in your own terminal.

### Limits

The sandbox is a strong guard, not a hard security boundary. It does not cover connector tools or hooks. The `.env` and key-file patterns only cover the folder the session starts in. If the sandbox cannot start, commands run without it. On Linux it needs `bubblewrap` and `socat`. The written rule “never read, print, log, copy or commit secrets” therefore stays in `CLAUDE.md`.

## CI, lint and the push guard

One GitHub Actions job named `test` runs on every pull request and every push to `main`. Merging depends on it being green.

### CI

- Installs from the lock file and fails if the lock file is stale.
- Runs the linter, then the formatting check, then the tests.
- Starts a disposable database container for the database tests. It holds a test-only password and no real data.
- Sets a flag so database tests fail, never skip, in CI. Locally they skip when no test database is running.
- Needs no provider keys. Real secrets are never added to this job.
- Has read-only repository permission, a time limit, and cancels an older run when a newer commit arrives.

### Lint and format

One tool does both, with a small rule set, and the same commands run locally and in CI. The pull request that adds the tool also reformats the code once, in its own commit, so later diffs stay small.

### Push guard

`.githooks/pre-push` is a tracked shell script. It rejects any push to a protected branch, including deletes and force-pushes. The protected branches are one line near the top: `main` by default, or `master`, `develop`, a release branch, or several separated by spaces. Wherever this playbook says `main`, read it as your protected branch, and put the same names in the CI workflow’s push trigger.

```sh
#!/bin/sh
# Rejects any push to a protected branch (CLAUDE.md, Branching).
# Protected branches, separated by spaces. Change this line to match your repository.
PROTECTED="main"
# Enable once per clone: git config core.hooksPath .githooks
# Git passes one line per pushed ref on stdin:
#   <local ref> <local sha> <remote ref> <remote sha>
# A delete and a force-push both reach here with the same remote ref, so one check covers them.

blocked=""
while read -r local_ref local_sha remote_ref remote_sha || [ -n "$remote_ref" ]; do
  for branch in $PROTECTED; do
    if [ "$remote_ref" = "refs/heads/$branch" ]; then
      blocked="$branch"
    fi
  done
done

if [ -n "$blocked" ]; then
  echo "Push to $blocked rejected: open a pull request instead (see CLAUDE.md, Branching)." >&2
  exit 1
fi
exit 0
```

Each clone turns it on once:

```bash
git config core.hooksPath .githooks
```

It is a guard rail, not a lock: `git push --no-verify` skips it, and it cannot stop a merge on GitHub. Where branch protection is available, turn that on as well. The script was tested with real pushes to a throwaway local repository, with one, three and a renamed protected branch: 15 cases, covering plain, forced, delete and push-all, with a similarly named branch still allowed.

## Issue tracker: GitHub Issues or Jira

The workflow needs one place where every change starts, and it works with either tracker. Pull requests, the review label and CI stay on GitHub in both cases.

| Piece | GitHub Issues (tested) | Jira (not run) |
| --- | --- | --- |
| Where an issue lives | GitHub issue | Jira issue |
| Issue shape | Template files in `.github/ISSUE_TEMPLATE/`: `feature.yml`, `bug.yml`, `task.yml`, and `config.yml` turning blank issues off | Three outlines in `docs/issue-outlines.md`: feature, bug, task |
| Type, area, priority | Labels: `type: feature`, `type: bug`, `type: task`, one `area:` label per part of the system, `priority: must`, `priority: should` | The Jira project’s own issue types, components and priorities |
| Stages of work | Milestones, in build order | Epics, versions or sprints, whichever the project uses |
| Branch name | `feat/12-order-export` | `feat/ABC-12-order-export`, with the Jira key |
| Link from the pull request | `Closes #12` in the description | Jira key in the title, link to the issue in the description |
| Review flag | `needs owner review` label on the pull request | The same GitHub label |
| Closing the issue | GitHub closes it on merge | The agent moves it to done after the merge, or tells you to |
| How the agent reaches it | The GitHub command line tool | A Jira connector in the Claude Code session |

### What each kind of issue holds

| Issue | Fields |
| --- | --- |
| Feature | Goal, spec reference, product guide page, acceptance criteria as a checklist, privacy and guardrail impact, area |
| Bug | What happened, steps to reproduce, an internal ID to trace it, area. Never personal data |
| Task | What needs doing and why, definition of done |

Without a Jira connector, the agent drafts each issue’s title and text for you to create, and uses the keys you give back. The agent does not change the Jira project’s configuration. No secrets or personal data go into an issue in either tracker.

Work goes one stage at a time, and each stage starts in a fresh chat.

## Stack notes

The workflow, the pull request rules, the push guard and most of `CLAUDE.md` are the same on any stack. Only the build, test, lint and secrets wiring change.

| Piece | Python (tested) | Spring Boot (not run) |
| --- | --- | --- |
| Build tool | uv with `uv.lock`; `uv sync --locked` in CI | The wrapper already in the project: `./gradlew` or `./mvnw` |
| Runtime version | `.python-version` | Java toolchain set in the build file; CI uses the same version |
| Tests | `pytest` | JUnit 5 through `./gradlew test` or `./mvnw test` |
| Database tests | Postgres container in CI, skipped locally | The same CI container, or Testcontainers. CI only, because the sandbox blocks local ports and Docker |
| Lint and format | ruff: `ruff check` and `ruff format --check` | Spotless with google-java-format: `spotlessCheck` in CI, `spotlessApply` to fix |
| Migrations | Alembic | Flyway or Liquibase |
| Config example | `.env.example` | `application-local.example.yml` at the repository root |
| Real keys | `~/.config/<project>/.env`, loaded first, with the project’s `.env` as fallback | `~/.config/<project>/application-local.yml`, loaded with `spring.config.import=optional:file:${user.home}/.config/<project>/application-local.yml` |
| Extra deny rules | None beyond the file above | `**/application-local.*` and `**/application-secrets.*`, with the example file excluded |
| Build tool credentials | None | Block `~/.gradle/gradle.properties` and `~/.m2/settings.xml`, which often hold repository passwords |
| Sandbox cache folder | `~/.cache/uv` | `~/.gradle` for Gradle, or `~/.m2/repository` for Maven |
| Local ports | Not needed for the build or the unit tests | Gradle’s daemon and test workers talk over local ports, so Gradle probably needs `allowLocalBinding: true`. Maven may not |
| Downloads | PyPI and GitHub work inside the sandbox | Maven Central and the Gradle plugin portal go through the sandbox’s network filter |

### Scala

Scala with sbt follows the same shape as Spring Boot. None of it has been run.

| Piece | Scala with sbt (not run) |
| --- | --- |
| Build tool | sbt. The sbt version is pinned in `project/build.properties` and library versions in the build. sbt has no lock file by default |
| Runtime version | `scalaVersion` in the build, and a pinned JDK in CI |
| Tests | The project’s own framework, such as ScalaTest or MUnit, through `sbt test` |
| Database tests | The CI database container, or Testcontainers. CI only, because the sandbox blocks local ports and Docker |
| Lint and format | scalafmt: `sbt scalafmtCheckAll scalafmtSbtCheck` in CI, `sbt scalafmtAll scalafmtSbt` to fix. Scalafix only if the project already uses it |
| Migrations | Flyway |
| Config example | `application-local.example.conf` at the repository root |
| Real keys | `~/.config/<project>/application-local.conf`, loaded in code ahead of `application.conf` |
| Extra deny rules | `**/application-local.*`, with the example file excluded |
| Build tool credentials | Block credential files under `~/.sbt` and `~/.ivy2`, and `~/.config/coursier/credentials.properties` |
| Sandbox cache folders | `~/.sbt`, `~/.ivy2` and the Coursier cache: `~/Library/Caches/Coursier` on macOS, `~/.cache/coursier` on Linux |
| Local ports | sbt starts a local server, and forked tests talk over local ports, so it may need `allowLocalBinding: true` |
| Downloads | Maven Central goes through the sandbox’s network filter |

### Node.js, Go, Rust and .NET

Four more common stacks, as starting points. None of them has been run.

| Piece | Node.js or TypeScript | Go | Rust | .NET |
| --- | --- | --- | --- | --- |
| Install from the lock file | `npm ci`, or `pnpm install --frozen-lockfile` | `go mod download` and `go mod verify`, with `go.sum` | `--locked` on every Cargo command in CI | `dotnet restore --locked-mode`, with `packages.lock.json` turned on |
| Tests | The project’s runner through `npm test` | `go test ./...` | `cargo test --locked` | `dotnet test` |
| Lint and format | ESLint and Prettier, or Biome for both | `gofmt -l .` must print nothing, plus `go vet ./...` | `cargo fmt --check` and `cargo clippy -- -D warnings` | `dotnet format --verify-no-changes` |
| Real keys | `~/.config/<project>/.env`, loaded first with dotenv | `~/.config/<project>/.env`, loaded at start | `~/.config/<project>/.env`, loaded at start | `~/.config/<project>/appsettings.Local.json`, added as an optional file that overrides the defaults |
| Config example | `.env.example` | `.env.example` | `.env.example` | `appsettings.Local.example.json` |
| Sandbox cache folder | `~/.npm`, or the pnpm store | `~/go/pkg/mod` and the Go build cache | `~/.cargo` | `~/.nuget/packages` |
| Credentials to block | `~/.npmrc` | `~/.netrc` | `~/.cargo/credentials.toml` | `~/.nuget/NuGet/NuGet.Config` and `~/.microsoft/usersecrets` |
| Local ports | Only for a dev server, or tests that start one | Tests that use `httptest` listen on local ports | Only for tests that open sockets | `dotnet test` talks to its test host over local ports, so probably needed |

In each of these, the project’s own `.env` stays as the fallback, and the base deny rules already cover `.env` files. .NET needs one extra deny rule for its local settings file, with the example excluded.

### Any other stack

Four rules carry the setup to a stack that is not listed:

1. Install from a lock file in CI, and fail when the lock file is stale.
2. Use one formatter and linter, run with the same commands locally and in CI.
3. Keep real settings in `~/.config/<project>/`, and an example file with placeholders in the repository.
4. Give the sandbox one extra writable path, the package manager’s cache, and block any file where the build tool stores credentials.

If the build cannot run inside the sandbox even with local ports allowed, the fallback is that the agent writes code and CI runs the build. That is slower, so it is worth one early test.

## Learning from mistakes

Each agent session starts fresh, so a mistake that is only fixed will be made again. The setup records each lesson in one tracked file, `docs/lessons.md`, and turns the important ones into checks. This part is a design that has not been run yet; the three examples are real mistakes from the source project.

### When a lesson is written

- A review finds a must-fix problem.
- You correct the agent.
- CI fails on `main`, or a bug is fixed.

### What a lesson looks like

One line each: what went wrong, the rule that prevents it, and what enforces the rule.

| What went wrong | Rule | Enforced by |
| --- | --- | --- |
| Secret files were blocked by listing their names, which left `.env.prod` readable | Block by pattern, with a named exception for the example file | The settings file, plus a test with dummy files |
| A push did not reach GitHub and nobody noticed, so the review started on old code | After every push, compare the local and the remote commit | Written rule only |
| The docs said agents “cannot read” keys, when the guard has known limits | State what was tested and what the limits are | Reviewer check |

### How a lesson gets used

1. The coordinator adds the line in the same pull request that fixes the mistake.
2. Every agent reads the file before starting an issue, and the reviewer checks the pull request against it.
3. A lesson that repeats, or protects something important, is promoted to a test, a lint rule, a CI check or a setting. If only words can carry it, it becomes a line in `CLAUDE.md`, which is an owner-review change.
4. Once a check enforces a lesson, its line is removed. The file stays under about 30 lines, so it keeps being read.

Preferences about how you like to work, such as short replies, are not lessons about the code. Those go in Claude’s own memory.

## What only you can do

Eight steps stay with you, because an agent cannot or must not do them.

- [ ] Create the GitHub repository and open its folder in Claude Code.
- [ ] If you use Jira, connect it to Claude Code, or be ready to create the issues yourself from the agent’s drafts.
- [ ] Answer the prompt’s opening questions: what the product is, which data is sensitive, the issue tracker, the database.
- [ ] Review and merge the setup pull requests that touch `CLAUDE.md`, `.github/` or `.claude/settings.json`.
- [ ] Create accounts and keys for outside services, and put the keys in `~/.config/<project>/` yourself.
- [ ] Start the app yourself whenever real keys are needed.
- [ ] Decide the open sandbox settings, mainly whether agents may use local ports.
- [ ] Turn on branch protection where your plan offers it. The push guard then becomes a second layer.

The agent turns on the push guard in the clone it works in. Any other clone of the repository needs the one command from “Push guard” above.

## The starter prompt

Paste everything in the block below into a new Claude Code session opened in your project folder. It asks its questions first and changes nothing until you approve its plan.

```text
You are setting up this project so that I act as product owner and you do the development. I will not write code here. Build the setup described below. It was built and tested on a Python project on macOS that used GitHub Issues. Everything else here (other stacks, Jira, Linux, the lessons file) is a translation or a design that has not been run, so test each part and tell me plainly what worked and what did not.

HOW TO WORK WITH ME
- Keep replies short and in plain words. Detail goes in issues, pull requests and files.
- Start simple. Explain your approach before you create tooling. Do not add subagents, skills, hooks, dependencies or process beyond what is listed here.
- Stay inside this project folder. Do not explore the rest of my computer.
- Never read, print, log, copy or commit secrets. If a task seems to need a secret value, ask me to set it.
- Ask before destructive or outward-facing actions: deleting data, force-pushing, changing repository or issue tracker settings, publishing, sending messages.
- I give ideas. You write the issue, plan before building, write and run tests, and delegate by difficulty: Haiku for small mechanical changes, Sonnet for ordinary work, Opus for hard or risky work. Brief each agent with the issue, the files, the constraints and what done looks like.
- We work one stage at a time, each in a fresh chat.
- Save these preferences to your project memory so later sessions keep them.

BEFORE YOU CHANGE ANYTHING
1. Read the project: language, build tool, versions, modules, tests, any CI, docs, .gitignore and .claude folder. Do not open files that may hold secrets, such as .env, application-local.* or key stores. Note which tracker tools this session has (the GitHub command line tool, a Jira connector), but create and change nothing yet.
2. Ask me in one message only what you cannot find out yourself:
   - What the product is, in two sentences, and what is out of scope.
   - Which data is sensitive and which rules must never be broken. These become the invariants and the owner-review list.
   - Which database, if any.
   - Whether real keys sit in the project folder today. Do not open them.
   - Which issue tracker: GitHub Issues or Jira. For Jira, the project key and how stages of work are grouped (epics, versions or sprints).
   - Which branch or branches are protected: the repository's default branch unless I name others, such as master, develop or a release branch. And whether GitHub branch protection is available for them.
   - Which models I can use, so you can set the review ladder.
3. Show me a short plan: the issues you will open, in order. Wait for my go-ahead.

PROTECTED BRANCH
This prompt and its files say "main" for the protected branch. Wherever they do, use the branch or branches I named: in CLAUDE.md, in the CI push trigger, in the PROTECTED line of FILE 3, and as the base that issue branches start from and merge into.

STACK
Use the tools the project already has. Where it has none, use these:
- Python: uv with a lock file ("uv sync --locked" in CI); pytest; ruff for lint and format; real settings in ~/.config/<project>/.env, loaded first, with the project's .env as fallback; example file .env.example; cache folder ~/.cache/uv.
- Spring Boot: the Gradle or Maven wrapper; JUnit 5; Spotless with google-java-format; real settings in ~/.config/<project>/application-local.yml, loaded with spring.config.import=optional:file:${user.home}/.config/<project>/application-local.yml; example file application-local.example.yml at the repository root; cache folder ~/.gradle or ~/.m2/repository. In FILE 4 also block ~/.gradle/gradle.properties and ~/.m2/settings.xml in both lists, and add Read(**/application-local.*), Read(!**/application-local.example.yml) and Read(**/application-secrets.*) to the deny list. Gradle talks to its daemon and test workers over local ports; if the build fails on that inside the sandbox, tell me, because sandbox.network.allowLocalBinding is my decision.
- Scala: sbt, with the sbt version pinned in project/build.properties and library versions pinned in the build (sbt has no lock file by default); the project's test framework through "sbt test"; scalafmt ("sbt scalafmtCheckAll scalafmtSbtCheck" in CI, "sbt scalafmtAll scalafmtSbt" to fix), plus Scalafix only if the project already uses it; real settings in ~/.config/<project>/application-local.conf, loaded in code ahead of application.conf; example file application-local.example.conf at the repository root; cache folders ~/.sbt, ~/.ivy2 and the Coursier cache. In FILE 4 also block credential files under ~/.sbt and ~/.ivy2 and ~/.config/coursier/credentials.properties in both lists, and add Read(**/application-local.*) and Read(!**/application-local.example.conf) to the deny list. sbt starts a local server and forked tests talk over local ports; if the build fails on that inside the sandbox, tell me, because sandbox.network.allowLocalBinding is my decision.
- Node.js or TypeScript: the project's package manager with its lock file ("npm ci", or "pnpm install --frozen-lockfile"); the project's test runner through "npm test"; ESLint and Prettier, or Biome if the project uses it, with a check command in CI; real settings in ~/.config/<project>/.env, loaded first with dotenv, with the project's .env as fallback; example file .env.example; cache folder ~/.npm or the pnpm store. In FILE 4 also block ~/.npmrc in both lists. Tests that start a server need local ports.
- Go: Go modules with go.sum ("go mod download" and "go mod verify" in CI); "go test ./..."; gofmt (fail CI when "gofmt -l ." prints anything) and "go vet ./...", plus golangci-lint only if the project already uses it; real settings in ~/.config/<project>/.env, loaded at start, with the project's .env as fallback; example file .env.example; cache folders ~/go/pkg/mod and the Go build cache. In FILE 4 also block ~/.netrc in both lists. Tests that use httptest listen on local ports.
- Rust: Cargo with Cargo.lock ("--locked" on every Cargo command in CI); "cargo test --locked"; "cargo fmt --check" and "cargo clippy -- -D warnings"; real settings in ~/.config/<project>/.env, loaded at start, with the project's .env as fallback; example file .env.example; cache folder ~/.cargo. In FILE 4 also block ~/.cargo/credentials.toml in both lists.
- .NET: NuGet with packages.lock.json ("dotnet restore --locked-mode"); "dotnet test"; "dotnet format --verify-no-changes"; real settings in ~/.config/<project>/appsettings.Local.json, added as an optional JSON file that overrides the defaults; example file appsettings.Local.example.json; cache folder ~/.nuget/packages. In FILE 4 also block ~/.nuget/NuGet/NuGet.Config and ~/.microsoft/usersecrets in both lists, and add the local settings file to the deny list with the example excluded. "dotnet test" talks to its test host over local ports; if it fails on that inside the sandbox, tell me, because sandbox.network.allowLocalBinding is my decision.
- Any other stack: install from a lock file and fail when it is stale; one formatter and linter with the same commands locally and in CI; real settings in ~/.config/<project>/; an example config file with placeholders; the package manager's cache folder as the one extra writable path; and block any file where the build tool keeps credentials.

ISSUE TRACKER
Pull requests, the review label and CI are on GitHub in both cases. Never put secrets or personal data in an issue.
- GitHub Issues: a milestone named "Setup" and one issue per item below. Templates in .github/ISSUE_TEMPLATE: feature.yml, bug.yml, task.yml, and config.yml with blank_issues_enabled: false. Labels: "type: feature", "type: bug", "type: task", one "area: <part>" per part of this system, "priority: must", "priority: should". Branch names use the issue number, and the pull request description says "Closes #<n>".
- Jira: one Jira issue per item below, grouped as I told you. If this session has no Jira connector, tell me, give me each issue's title and text to create myself, and use the keys I give back. Do not change the Jira project's configuration. Put the three issue outlines in docs/issue-outlines.md. Use the project's own issue types, components and priorities. Branch names use the Jira key, the key goes in the pull request title and commit footer, and the description links the issue. After a merge, move the issue to done if you can; otherwise tell me to.
- Issue shapes for both: feature (goal, spec reference, product guide page, acceptance criteria as a checklist, privacy and guardrail impact, area); bug (what happened, steps to reproduce, an internal ID to trace it, area; never personal data); task (what needs doing and why, definition of done).

WHAT TO BUILD
One issue, one branch and one pull request per item, A to H, in this order. Nearly all of them touch CLAUDE.md, .github/ or .claude/settings.json, so they wait for my review and merge. Still get the agent review first.

A. Issue and pull request scaffolding
The tracker setup from ISSUE TRACKER above, one GitHub label named "needs owner review", and .github/pull_request_template.md from FILE 1.

B. CLAUDE.md
Under 100 lines, with these parts in this order: opening paragraph (what the product is, links to the specs, "the specs win over this file"); Goals; Commands (the exact commands to build, run, test, lint, format and migrate); Architecture (stack, layout, invariants enforced in code); behaviour rules if the product has them; design and user experience guidelines only if there is a user interface; Constraints and policies; Repository etiquette. Write the first parts from my answers and from the code. Do not invent product decisions; ask. Use FILE 2 for the last two parts, changing only the bracketed parts and the protected branch name. If the project has no specs, create docs/product-spec.md and docs/tech-spec.md as short skeletons from my answers.

C. Lint and format
Add the formatter and linter from STACK. Reformat the code once, in its own commit, separate from the build change. Show that the reformat changed no behaviour: the tests pass before and after.

D. CI
.github/workflows/ci.yml with one job whose id and name are "test", on every pull request and every push to a protected branch. Read-only contents permission, a timeout, and cancel older runs of the same ref. Steps: check out, set up the runtime with dependency caching, install from the lock file, lint, formatting check, tests. If the project uses a database, add a disposable database service container with a test-only password, and make database tests fail rather than skip in CI. No real secrets in this job, ever. Look up the current major versions of the actions you use; do not guess them.

E. Push guard
Add FILE 3 as .githooks/pre-push, set its PROTECTED line to the protected branch or branches, and make it executable. Run "git config core.hooksPath .githooks" in this clone and add that command to CLAUDE.md. Add tests for the script. Prove it with real pushes to a throwaway local bare repository, making a new commit before each push so the hook really runs: a push to each protected branch is rejected, a push to a feature branch is accepted, a delete of a protected branch is rejected.

F. Secrets outside the project
- Make the app read its real settings from ~/.config/<project>/ first, as STACK describes, and still start with a clear message when the file is missing.
- Add the example config file: every setting, a placeholder value and a comment each. Never a real value.
- .gitignore: ignore the real settings files, .env, .env.*, .secrets/, .claude/settings.local.json and .claude/worktrees/, and keep the example file tracked.
- If real keys sit in the project folder, do not open or move them. Give me the exact commands to move them myself.
- Update the README setup steps.

G. Agent sandbox
Add .claude/settings.json from FILE 4, filled in for this stack. Treat it as a starting point and check the setting names against the Claude Code settings reference for the installed version. Then test it and report each result:
- Using dummy files with fake content only: your Read tool is refused on the key-file patterns and allowed on the example file; a script and a recursive grep are refused on them too.
- Inside the sandbox: git fetch and git push work, the GitHub command line tool works, the build tool can download dependencies, and the build and tests run.
Never weaken or switch off the sandbox to make something pass, and never work around a refusal. If a command the task needs hits a sandbox restriction, tell me which one. Then write the secrets rule in CLAUDE.md with its consequences and its limits: the sandbox is a strong guard, not a hard security boundary; it does not cover connector tools or hooks; if it cannot start, commands run without it.

H. Lessons file
Create docs/lessons.md with a short header and no invented entries. One line per lesson: what went wrong, the rule that prevents it, and what enforces the rule (a test, a check, a setting, or "written rule only"). Link it from CLAUDE.md with the rules from FILE 2. Keep it under about 30 lines.

RULES FOR EVERY PULL REQUEST
- Read docs/lessons.md before starting an issue.
- A fresh agent that did not write the code reviews it against the issue, CLAUDE.md and docs/lessons.md. The reviewer is one model step above the author: Haiku is reviewed by Sonnet, Sonnet by Opus, Opus by the strongest model available, and the strongest model by a fresh copy of itself. Owner-review pull requests are never reviewed below Opus.
- Fix findings with new commits, not force-pushes. The reviewer, not the author, confirms they are closed.
- When a review finds a must-fix problem, when I correct you, or when a bug is fixed, add one line to docs/lessons.md in the same pull request. If the lesson repeats or protects something important, propose a test or check that enforces it, and remove the line once the check exists.
- After every push, confirm that the remote branch points at your local commit.
- Label owner-review pull requests "needs owner review" and tell me in the session, with the link and what to look at. GitHub will not notify me if the pull requests come from my own account.
- Never push to a protected branch. Never bypass a failing check or an open finding.

WHEN YOU ARE DONE
Give me a short report: each pull request with its link and what to look at; what you tested and the result; what you could not test; and the steps only I can do.


===== FILE 1: .github/pull_request_template.md =====
[GitHub Issues: "Closes #"   Jira: "Jira: <KEY-123>" with a link]

## What changed


## How it was tested


## Agent review
Written by:
Reviewed by:
Findings:
Lesson added:

## Checklist
- [ ] Linked to an issue
- [ ] Agent review has no open findings on the latest commit
- [ ] Labelled `needs owner review` if it touches an owner-review area
- [ ] Tests added or updated
- [ ] No secrets or personal data in code, logs, fixtures or screenshots
- [ ] Docs or the example config updated if behaviour or config changed
- [ ] Product guide page and changelog in `docs/product/` updated if users will notice the change
- [ ] `docs/lessons.md` updated if the review found a must-fix problem
===== END FILE 1 =====


===== FILE 2: last two parts of CLAUDE.md =====
## Constraints and policies

- **Never read, print, log, copy or commit secrets.** Do not open `~/.config/<project>/`, [the real settings files], `.env`, `.env.*` (except `.env.example`), `.secrets/`, or key and token files. Do not echo environment variables. If a task seems to need a secret value, ask the user to set it. [After item G is tested, add: how `.claude/settings.json` enforces this in two layers, what that costs, and its limits.] Changes to `.claude/settings.json` are owner-review.
- New config goes into [the example config file] with a placeholder and a comment, never a real value. Update it in the same PR as the code that reads it.
- Use test-mode keys and test data only in local and staging. Never put real personal data in fixtures, logs, issues, PRs or screenshots.
- [Things this product must never do, from the owner's answers.]
- Do not weaken [the product's safety and privacy behaviour] without an issue and spec update.
- Ask before destructive or outward-facing actions: deleting data, force-pushing, changing repository or issue tracker settings, publishing, or sending messages. Creating and updating issues for the work, pushing an issue's branch, opening its PR and merging it under the pull-request rules below need no separate ask.
- Prefer the smallest change that solves the issue. Don't add dependencies, abstractions or features beyond the issue.

## Repository etiquette

**Issue-driven.** Every change starts from [a GitHub issue (templates in `.github/ISSUE_TEMPLATE`) | a Jira issue in project KEY (outlines in `docs/issue-outlines.md`)]. Reference the spec section. No issue, no branch.

**Branching**
- `main` is always releasable. Never push directly to it or force-push it. [If there is no branch protection:] The tracked hook `.githooks/pre-push` rejects pushes to `main` once `core.hooksPath` is set; `git push --no-verify` skips it and it cannot stop a merge on GitHub, so the rule still rests on us.
- Branch from up-to-date `main`, one branch per issue: `<type>/<issue-number-or-key>-<short-slug>`, e.g. `feat/12-order-export` or `feat/ABC-12-order-export`. Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`.
- Keep branches short-lived and small. Rebase on `main` to update; do not merge `main` into a feature branch.

**Commits:** Conventional Commits (`feat(api): ...`), imperative, one logical change each, issue number or key in the body or footer. Never commit secrets, caches or build output.

**Pull requests**
- One PR per issue, titled like the commit, with [`Closes #<n>` | the Jira key in the title and a link to the issue] in the description. Fill in the PR template.
- The `CI / test` check must pass. Include migrations and example-config changes in the same PR.
- **Product guide.** A PR that changes what a user experiences updates the matching page in `docs/product/` and adds one line to `docs/product/changelog.md`, in the same PR. Describe only what is built, in plain Markdown, with no internal design detail, secrets or real personal data. Internal-only changes need no entry.
- **Agent review before merge.** A fresh agent that did not write the code reviews every PR against the issue, this file and `docs/lessons.md`. The reviewer is one model step above the author: Haiku's work is reviewed by Sonnet, Sonnet's by Opus, Opus's by [the strongest model], and [the strongest model]'s by a fresh copy of itself. A PR written by several models is reviewed one step above the strongest author; if the author is unknown, [the strongest model] reviews. Owner-review PRs (below) are never reviewed below Opus. The reviewer also checks whether the PR is an owner-review PR. Address findings with new commits, not force-pushes, once review has started. The reviewer, not the author, confirms findings are closed and re-reviews commits pushed after the review.
- **Lessons.** Read `docs/lessons.md` before starting an issue. When a review finds a must-fix problem, the owner corrects an agent, or a bug is fixed, add one line there in the same PR: what went wrong, the rule that prevents it, and what enforces it. Promote a lesson that repeats or protects something important to a test, check or setting, then remove its line. Keep the file under about 30 lines.
- **Who merges.** The session coordinating the issue (never the reviewer) pushes the branch and opens the PR. Unless it is an owner-review PR (below), that session **squash merges** it into `main` and deletes the branch once the review has no open findings on the head commit and `CI / test` is green. Never bypass failing checks or open findings.
- **Owner review.** These PRs wait for the owner to review and merge: changes to [the product's safety and privacy behaviour]; database migrations; a new external service or data store; changes to a product decision in the product spec or an invariant in the tech spec; and changes to this file, `.github/` or `.claude/settings.json`. Label them `needs owner review` and tell the owner in the session, with the link and what to look at. When unsure whether a PR belongs here, it does.
===== END FILE 2 =====


===== FILE 3: .githooks/pre-push =====
#!/bin/sh
# Rejects any push to a protected branch (CLAUDE.md, Branching).
# Protected branches, separated by spaces. Change this line to match your repository.
PROTECTED="main"
# Enable once per clone: git config core.hooksPath .githooks
# Git passes one line per pushed ref on stdin:
#   <local ref> <local sha> <remote ref> <remote sha>
# A delete and a force-push both reach here with the same remote ref, so one check covers them.

blocked=""
while read -r local_ref local_sha remote_ref remote_sha || [ -n "$remote_ref" ]; do
  for branch in $PROTECTED; do
    if [ "$remote_ref" = "refs/heads/$branch" ]; then
      blocked="$branch"
    fi
  done
done

if [ -n "$blocked" ]; then
  echo "Push to $blocked rejected: open a pull request instead (see CLAUDE.md, Branching)." >&2
  exit 1
fi
exit 0
===== END FILE 3 =====


===== FILE 4: .claude/settings.json (fill in the three placeholders; add the STACK lines) =====
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "enableWeakerNetworkIsolation": true,
    "filesystem": {
      "denyRead": ["~/.config/<project>"],
      "allowRead": ["./<example config file>"],
      "allowWrite": ["<package manager cache folder>"]
    }
  },
  "permissions": {
    "deny": [
      "Read(~/.config/<project>/**)",
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(!**/.env.example)",
      "Read(**/.secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/*.p12)",
      "Read(**/*.pfx)",
      "Read(**/*.p8)",
      "Read(**/*.jks)",
      "Read(**/*.keystore)",
      "Read(**/id_rsa*)"
    ]
  }
}
===== END FILE 4 =====
```

The four files inside the prompt are the ones used on the source project, with product-specific wording replaced by bracketed placeholders. The tracker choice and the lessons lines are additions that have not been run. The push guard is the version with a configurable branch list, tested as described above.

## Known gaps

Eight things are missing or unproven. The first five are not in the prompt, so a new project starts simple; add them as separate issues when you want them.

| Gap | State on the source project | What it would take |
| --- | --- | --- |
| Branch protection | Not available for a private repository on GitHub’s free plan. The push guard stands in. | A plan that offers it, or a public repository, then one repository setting. |
| Secret scanning | Not set up. Nothing checks a commit for a leaked key. | A scanner step in CI, or GitHub’s own scanning where the plan includes it. |
| Dependency updates | Not set up. Libraries are updated by hand. | A dependency update bot, opening pull requests that go through the same review. |
| User interface smoke tests | Planned, not built: an agent driving a browser against the running app. | Local ports allowed in the sandbox, so the agent can run the app. |
| Behaviour test suite | Planned, not built: a scripted suite that must pass when core behaviour changes. | A project-specific suite and a CI step. |
| Lessons file | Designed, not run. | A few weeks of use, to see whether agents read it and whether it stays short. |
| Sandbox on Linux | Not tested. Only macOS was used. | One run on a Linux machine with `bubblewrap` and `socat` installed. |
| Script access to the keys folder | Listed as blocked by the sandbox, but never probed with a real attempt. | One test with a dummy file that you place in that folder. |
