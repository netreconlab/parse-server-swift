# CLAUDE.md

## Project overview

ParseServerSwift is a Swift package for writing Parse Cloud Code in Swift instead of JavaScript.
It is a Vapor server that registers Hook Functions and Hook Triggers with one or more Node.js parse-servers.
It is built on Parse-Swift and is used as a library by other Vapor projects.

- **Platforms / deployment targets:** `Package.swift` declares iOS 13, Mac Catalyst 13, macOS 10.15, tvOS 13, watchOS 6. The Docker image runs on Ubuntu noble.
- **Swift version:** tools version 6.0. Linux CI and the Dockerfile use Swift 6.4.2.
- **Xcode version:** 27.2 in CI.
- **Swift language mode:** Swift 6 (from tools version 6.0), with the `ExistentialAny` upcoming feature.
- **Server framework:** Vapor 4. No app UI; one Leaf view in `Resources/Views/index.leaf`.
- **Persistence:** none in this package. Data is stored through the Parse Server.
- **Dependencies:** Swift Package Manager.
  - `vapor` (from 4.122.0, up to next major)
  - `Parse-Swift`, netreconlab fork (from 6.1.0, up to next major)

## System context

- **Part of:** a Parse stack. This server connects to a Node.js parse-server. `docker-compose.yml` runs it with `netreconlab/parse-hipaa` and `netreconlab/hipaa-postgres`.
- **Languages here:** Swift (`Sources/`, `Tests/`). JavaScript and shell in `parse/` configure the local Parse Server. Bash in `Scripts/`.
- **Contracts shared with other components:**
  - Webhook authentication: the `X-Parse-Webhook-Key` header (`Utility/Constants.swift`). The key must match the Parse Server's `webhookKey`.
  - Hook request and response types come from Parse-Swift.
  - Models such as `Models/User.swift` must match the classes on the Parse Server.
- **Oldest app and server versions still supported:** TODO: which parse-server and client SDK versions must keep working?
- **Data about people:** TODO: what data about people does a deployment store, send, or log, and what rules apply (for example HIPAA)?
  - The `User` model handles Parse user records.
  - The example routes log whole hook requests and query results at `info` level (`routes.swift`).

## Deployment

- **Images:** `Dockerfile` builds with `swift:6.4.2-noble` and runs on `ubuntu:noble` as the `vapor` user, on port 8080.
  - TODO: are images published? If so, to which registry, with which tags and architectures? No workflow in `.github/workflows/` pushes one.
- **Local stack:** `docker-compose.yml`. The file says it is for testing, not production.
- **Documentation:** publishing a GitHub release runs `.github/workflows/release.yml`, which deploys the DocC site with `Scripts/update-gh-pages-documentation-site`.
- **Secrets:** environment variables or `.env` files (see "Data and dependencies").
- **Health and rollback:** `routes.swift` has no health route. The server checks Parse Server health at startup.
  - TODO: is this project deployed anywhere by its maintainers? If so, how is it watched and rolled back?

## Architecture

- **Library and executable:** logic is in the `ParseServerSwift` library. The `App` target (`Sources/App/entrypoint.swift`) starts it.
- **Startup:** `parseServerSwiftConfigure` builds the configuration, calls `initialize`, then registers routes. `initialize` must run before routes are added.
- **Configuration:** `ParseServerConfiguration` comes from `PARSE_SERVER_SWIFT_*` environment variables or from initializer arguments.
  - It is held in one global, `Parse.configuration`. `setConfiguration` throws if it is already set.
- **Hook routes:** `RoutesBuilder` extensions in `Extensions/` add a `POST` route and register the hook on the Parse Servers.
- **Hook state:** the `Hooks` actor records registered functions and triggers so `deleteHooks` can remove them.
- **Multiple servers:** `PARSE_SERVER_SWIFT_URLS` is comma separated. The last URL is the primary one. `options(req)` picks the server that matches the request URI.
- **Coding:** Parse-Swift encoders and decoders are set as Vapor's global JSON coders (`Parse.swift`).
- **Parse-Swift setup:** queries are sent with `POST` and the local cache is not used.

## Layout

- `Sources/ParseServerSwift/`: the library.
  - `configure.swift`, `Parse.swift`, `ParseServerConfiguration.swift`: startup and configuration.
  - `routes.swift`: example routes (`exampleRoutes`).
  - `Extensions/`: Vapor and Parse-Swift extensions, including hook registration.
  - `Models/`: `User`, `GameScore`, `Hooks`; function parameters in `Models/Parameters/`.
  - `Utility/`: helper functions and constants.
  - `Documentation.docc/`: DocC tutorials and their code samples.
- `Sources/App/`: executable entry point.
- `Tests/ParseServerSwiftTests/`: tests.
- `parse/`: Parse Server configuration and cloud code for the compose stack.
- `Scripts/`: documentation generation and publishing.
- `Public/`, `Resources/`: static files and views.

## Build and test

```bash
# Lint, as CI does
swiftlint --strict

# Build and test (macOS CI)
swift test --enable-code-coverage

# Build and test (Linux CI)
swift test --build-system native --enable-test-discovery --enable-code-coverage

# Run the server on macOS
swift run

# Run the local stack
docker-compose up

# Generate documentation (uses xcodebuild and xcrun)
Scripts/generate-documentation
```

- **Test framework:** XCTest with XCTVapor.
- Tests use `ParseServerSwift.initialize(..., testing: true)`, which skips the health check.
- `testCheckServerHealth` expects the connection to `localhost:1337` to fail.
- Codecov targets (`.codecov.yml`): project 33, patch 17.
- Run the relevant test command before claiming a task is done.

## Swift conventions

- Prefer Swift Concurrency (async/await) over completion handlers.
- Do not silence concurrency diagnostics with `@unchecked Sendable`, `nonisolated(unsafe)`, or `@preconcurrency` without a comment explaining why it is safe.
- Use actors for shared mutable state, as `Hooks` does.
- Prefer structures over classes unless reference semantics or subclassing is necessary.
- Prefer protocol-oriented design over class inheritance.
- Mark classes `final` unless inheritance is intended.
- Use dependency injection for testability.
- No force unwraps, `try!`, or `as!` outside tests.
- Log with the swift-log loggers already in use (`req.logger`, `app.logger`, `configuration.logger`), not `print`.
- Public API has `/** */` doc comments with `- parameter`, `- returns`, and `- throws`.
- Code must build on Linux as well as Apple platforms.
- New logic comes with tests.

Hook routes:

- Start each hook route with `checkHeaders(req)` and return its error if there is one.
- Send errors by returning `ParseHookResponse(error:)`. Do not throw them.
- Use `parseRequest.options(req)` to query with the caller's credentials. Use `.usePrimaryKey` only when the route needs to bypass them.

## Data and dependencies

- Changes to `User` or other models must stay compatible with the Parse Server's classes. TODO: how are schema changes migrated?
- New Swift packages need a reason in the PR description and a version range. `Package.resolved` is committed.
- Dependabot updates GitHub Actions and Docker only. TODO: who updates Swift packages, and when?
- Secrets never go in source or committed files.
  - The server reads `PARSE_SERVER_SWIFT_APPLICATION_ID` and `PARSE_SERVER_SWIFT_PRIMARY_KEY` (both required), plus `PARSE_SERVER_SWIFT_MAINTENANCE_KEY` and `PARSE_SERVER_SWIFT_WEBHOOK_KEY`.
  - CI uses the `CODECOV_TOKEN` repository secret.
  - `.gitignore` covers `.env.*` but not `.env`. A maintainer should check the root `.env` for real credentials.
  - A maintainer should check `docker-compose.yml`, which has keys and passwords written into it, and the badge URL token in `README.md`.

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`feat(hooks): add a trigger route`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `config`, `routes`, `hooks`, `models`, `utility`, `app`, `docs`, `docker`, `ci`, `deps`.
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.

## CHANGELOG.md

Every pull request with a user-facing change adds an entry to `CHANGELOG.md`
in the same PR, under the `### main` section at the top, in the style of the
entries already there (`__Features__`, `__Fixes__`).

- Needs an entry: `feat`, `fix`, `perf`, and any breaking change (`!`).
- No entry needed: `docs`, `style`, `refactor`, `test`, `build`, `ci`,
  `chore`, unless users would notice the change.

## Quirks and gotchas

- If no webhook key is configured, `checkHeaders` accepts requests that have no `X-Parse-Webhook-Key` header. TODO: should the key be required?
- Hooks are registered in an unawaited `Task`, so a route can exist before its hook does. Failures may only appear in the log.
- `Hooks` stores one function and one trigger per server URL, so later registrations replace earlier ones. TODO: is it intended that `deleteHooks` removes only the last of each?
- If Parse-Swift setup or the health check fails, `initializeServer` deletes hooks and shuts the app down without rethrowing.
- `ParseHookFunction.fetch` sends `.PUT`, not `.GET`. TODO: is this intended?
- `Parse.configuration` is `nonisolated(unsafe)` and implicitly unwrapped, with no comment explaining why it is safe. Reading it before setup crashes.
- `README.md` does not list `PARSE_SERVER_SWIFT_MAINTENANCE_KEY`.
- `README.md` asks for ParseServerSwift from 1.0.2, but the newest release in `CHANGELOG.md` is 0.1.0. TODO: is the changelog behind?
- `.github/pull_request_template.md` has UI, localization, and persisted-model items. TODO: should they stay for a server package?

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
