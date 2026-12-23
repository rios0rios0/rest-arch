# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is not edited by hand. Every change writes its own fragment under
`.changes/unreleased/` with [chlog](https://github.com/luizjhonata/chlog), and a release compiles
the pending fragments into a version section here — so two branches each adding an entry no
longer touch the same lines, and a rebase that used to conflict on this file now conflicts on
nothing.

When a new release is proposed:

1. Create a new branch `bump/x.x.x` (this isn't a long-lived branch!!!);
2. The fragments pending under `.changes/unreleased/` are compiled into a version section by `chlog batch auto && chlog merge` (AutoBump does this for you — it reads the fragments directly);
3. Open a Pull Request with the bump version changes targeting the `main` branch;
4. When the Pull Request is merged, a new Git tag must be created using [GitHub environment](https://github.com/rios0rios0/rest-arch/tags).

Releases to productive environments should run from a tagged version.
Exceptions are acceptable depending on the circumstances (critical bug fixes that can be cherry-picked, etc.).

## [Unreleased]

## [0.5.0] - 2026-12-23

### Added

- added `.github/CODEOWNERS` naming `@rios0rios0` the code owner of every path, so the code-owner review the default branch requires needs the owner's approval

### Changed

- changed the Maven dependency `joda-time:joda-time` from `2.15.1` to `2.15.2`
- changed the transitive Java dependencies to their latest versions

## [0.4.9] - 2026-12-09

### Changed

- changed the transitive Java dependencies to their latest versions
- refreshed `AGENTS.md` and `.github/copilot-instructions.md` to document the `type(scope): message` past-tense commit format and to list the Claude workflows and the code-review skill
- updated the shared ignore rules of `rios0rios0/pipelines` in `.gitignore`

### Security

- suppressed CVE-2026-54399 and CVE-2026-54428 against `httpcore5` and `httpcore5-h2` `5.5` as a documented false positive: both were fixed in `5.4.3` and `5.5-beta2`, but NVD lists the vulnerable `5.5-alpha1` and `5.5-beta1` pre-releases under CPEs that `dependency-check` also matches against the `5.5` release; the rule covers exactly `5.5`, so a later version retires it

## [0.4.8] - 2026-11-16

### Changed

- changed the transitive Java dependencies to their latest versions

## [0.4.7] - 2026-11-04

### Changed

- changed the Maven dependency `com.google.guava:guava` from `33.7.2-jre` to `33.8.0-jre`
- changed the Maven dependency `com.squareup.okhttp3:okhttp` from `5.5.0` to `5.5.1`
- changed the Maven dependency `joda-time:joda-time` from `2.15.0` to `2.15.1`
- moved the agent instructions from `CLAUDE.md` to `AGENTS.md`, keeping a `CLAUDE.md` that imports it
- refreshed `AGENTS.md`, `.github/copilot-instructions.md`, the code-review skill, `README.md`, and `CONTRIBUTING.md` to drop stale dependency versions and `mvn spring-boot:run`, and to document that `app.restservice.base` comes from the consuming application, that `RestService` is package-private, and that the consuming application must declare a `RestTemplate` bean and define the `exception.*` message keys

### Fixed

- fixed OWASP Dependency-Check passing without scanning: removed `failOnError=false`, under which a failed NVD download skipped the analysis and the build still succeeded, and removed `nvdApiDelay=6000`, a 6-second pause between NVD API calls that the client's own rate limiting already makes unnecessary

### Security

- stopped passing the NVD API key's value into the Dependency-Check plugin configuration, where `mvn -X` printed it (GHSA-qqhq-8r2c-c3f5); the plugin now reads it from `NVD_API_KEY` by name through `nvdApiKeyEnvironmentVariable`

## [0.4.6] - 2026-10-14

### Changed

- changed the transitive Java dependencies to their latest versions

## [0.4.5] - 2026-10-07

### Changed

- changed the Java dependencies to their latest versions

## [0.4.4] - 2026-09-30

### Changed

- changed the Java dependencies to their latest versions

## [0.4.3] - 2026-09-23

### Changed

- changed the Java dependencies to their latest versions

### Fixed

- fixed the rios0rios0 Git Flow guide link in `CLAUDE.md` and `.github/copilot-instructions.md` to the flat `/wiki/Git-Flow` wiki path

## [0.4.2] - 2026-09-08

### Changed

- changed both `chlog new` examples in the AI-assistant instruction block of `CLAUDE.md` and `.github/copilot-instructions.md` to `--body '<past-tense description>'`: changelog bodies here are written in simple past tense, and the body is single-quoted because it carries backticks that a double-quoted shell argument would command-substitute, and added the line telling the reader to write an apostrophe inside the single-quoted body as `'\''`, since bodies here carry possessives, and switched the one other hand-written `chlog new` example in `.github/skills/code-review/SKILL.md` to the same single-quoted body argument
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to reflect the upgrade to Spring Boot `4.1.1` (Spring Framework `7.0.9`, Jackson 3 under `tools.jackson.core`) and the current dependency pins

### Fixed

- regenerated 1 hand-written changelog fragment with `chlog new`, keeping its kind and body, so the filename prefix and the `time` field come from chlog's own clock like every other fragment's

## [0.4.1] - 2026-09-03

### Security

- suppressed CVE-2022-31691 against `spring-boot-devtools` as a documented false positive. The advisory covers Spring Tools 4 for Eclipse (<= 4.16.1) and the VSCode extensions Spring Boot Tools, Concourse CI Pipeline Editor, Bosh Editor and Cloudfoundry Manifest YML Support (<= 1.40.0) -- every affected product is an IDE or an editor extension, and none of them is the `spring-boot-devtools` Maven artifact. The scanner reads the artifact name onto the `vmware:spring_tools` CPE, and Spring Boot's own `4.1.1` happens to fall inside that IDE's `4.16.1 and below` range, so it surfaced the moment the parent moved to Boot 4. No upgrade clears it, because no release of `spring-boot-devtools` was ever affected.
- upgraded Spring Boot from `3.5.14` to `4.1.1`, which is what reaches Spring Framework `7.0.9`. `spring-core` `6.2.19` is affected by CVE-2026-47890, CVE-2026-47891, CVE-2026-47892, CVE-2026-47893, CVE-2026-59282 and CVE-2026-59283 (four of them 9.8), every one of which is fixed only in `6.2.20` or `7.0.9` -- and `6.2.20` was never published, so the `6.2` line has no remedy at all. Boot `4.1.1` manages `7.0.9`, so the framework override is gone rather than raised. The jump carries Jackson 3: `jackson-databind` and `jackson-core` moved to the `tools.jackson.core` group while `jackson-annotations` kept its coordinates, and `RestService` moved with them -- its `readValue` no longer declares a checked exception, so the `IOException` catch went and `JsonParseException` became the unchecked `JacksonException`. `tomcat` stays overridden at `11.0.25`: Boot `4.1.1` manages `11.0.24`, which still carries CVE-2026-66299 and two others. `log4j2` stays at `2.26.1` over Boot's `2.25.5`, and `logback` at `1.6.3` over Boot's `1.5.38`, both being the newest stable.

## [0.4.0] - 2026-08-28

### Added

- added the Claude automated code review and `@claude` mention responder workflows, `claude-review.yaml` and `claude-mention.yaml`, matching the `reusable-claude-review.yaml` / `reusable-claude-mention.yaml` definitions they call in `rios0rios0/pipelines`, authenticating with the `CLAUDE_CODE_OAUTH_TOKEN` secret

### Fixed

- restored the `.changes/unreleased/` directory with a `.gitkeep`, so the release tooling keeps recognising this project as [chlog](https://github.com/luizjhonata/chlog)-based after a release consumes the last fragment. Git tracks files rather than directories, so the bump commit that removed the final fragment removed the directory too, and the next run read the empty `[Unreleased]` section as "nothing to release"
- restored the `id-token: write` permission on both Claude workflow callers. Without it the caller grants less than the reusable workflow declares, which GitHub rejects before the job starts -- runs ended in `startup_failure`. The action needs the scope because `setupGitHubToken()` exchanges a GitHub OIDC token for the GitHub App token it posts with, unless a `github_token` is passed explicitly.

### Removed

- removed the unused `id-token: write` permission from the Claude workflow callers, and changed `claude-review.yaml`'s display name to `Claude Review` so it matches its file name and its `Claude Mention` sibling. `anthropics/claude-code-action` needs `id-token: write` only for workload identity federation or the Bedrock / Vertex / Foundry OIDC paths; these authenticate with `claude_code_oauth_token`, so the scope allowed minting OIDC tokens for any audience without ever being used.

## [0.3.0] - 2026-08-26

### Added

- added a tailored `code-review` skill under `.github/skills/` so GitHub Copilot reviews changes against the [rios0rios0/guide](https://github.com/rios0rios0/guide/wiki) standards and this repository's own load-bearing invariants

### Changed

- changed the changelog to [chlog](https://github.com/luizjhonata/chlog) fragments: a change now writes its own YAML file under `.changes/unreleased/` through `chlog new --kind <Kind> --body "..."`, and `CHANGELOG.md` is GENERATED from them at release time by `chlog batch auto && chlog merge`. That is the one thing a single shared file cannot do — two branches each adding an entry no longer touch the same lines, so a rebase that used to conflict on `CHANGELOG.md` now conflicts on nothing. The `[Unreleased]` section was empty, so nothing had to be carried across. AutoBump already reads the fragments directly, so the release flow is unchanged.

### Fixed

- fixed the `main` pipeline, which every repository's `sast:gitleaks` job had been failing since the code-review skill landed: the skill's own security bullet listed credential prefixes verbatim to warn against writing them, and the scanner's second pass matches those prefixes on their own, so the warning tripped the rule it was describing. The bullet now names the vendors instead, and the commit that carried the original wording is allowlisted by fingerprint in `.gitleaksignore`, because the scan walks the whole history reachable from `HEAD` and no edit at the tip can clear a past commit. No credential was ever committed.

### Security

- bumped Apache HttpComponents Client to 5.6.4 and Tomcat to 11.0.25, clearing the three CVEs that had been failing the `main` pipeline's `sca:dependency-check` job. CVE-2026-71290 (9.1) is the one that mattered here: `HostnameVerificationPolicy#BUILTIN` has no effect on the *async* HttpClient, so anyone able to intercept the connection could impersonate the server by presenting a valid certificate issued for some other domain — and consuming REST APIs over that client is the whole point of this library. Alongside it, CVE-2026-64607 (5.3) leaks the connection whenever a `Content-Encoding` body fails to decode, exhausting the pool over time, and CVE-2026-66299 (7.5) is uncontrolled resource consumption in Tomcat's WebSocket *example* webapp, which this library never ships — it is flagged because the scanner matches the Tomcat CPE, not the shipped classes. Only those four artifacts changed version; the resolved dependency set is otherwise byte-identical, so the bump dragged in no new transitive dependency of its own.

## [0.2.9] - 2026-07-27

### Changed

- changed the Java dependencies to their latest versions
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the OWASP dependency-check security gate and the pinned CVE-remediation version overrides in `pom.xml`

### Security

- bumped `httpcore5` to `5.4.3` and `httpclient5` to the matching `5.6.2` to remediate the memory-exhaustion denial-of-service vulnerabilities **CVE-2026-54399** (HTTP/1.1 parser) and **CVE-2026-54428** (HTTP/2 HPACK decoder)
- bumped `spring-framework` to `6.2.19` to remediate 16 `spring-core` vulnerabilities (**CVE-2026-41838** through **CVE-2026-41855**, including the critical JMS Jackson deserialization flaw **CVE-2026-41855**)
- re-pinned `log4j2` to the stable `2.26.1` to remediate **CVE-2026-34477**, **CVE-2026-34479** and **CVE-2026-49844** (`2.26.0` remained affected by the latter); an automated dependency bump had again reverted the version to the `3.0.0-beta3` pre-release, which reintroduced the CVEs and silently dropped `log4j-api` back to the vulnerable `2.24.1`
- suppressed **CVE-2026-53914** for `kotlin-stdlib` (transitive via `okhttp`) as a documented false positive: the flaw is in the Kotlin compiler's build cache, not the runtime standard library this project ships, and no stable fixed release (Kotlin `2.4.20`) exists yet — only pre-releases

## [0.2.8] - 2026-06-30

### Changed

- changed the Java dependencies to their latest versions

### Security

- re-pinned `log4j2` to the stable `2.26.0` to remediate **CVE-2026-34477** and **CVE-2026-34479**; an automated dependency bump had reverted the version to the `3.0.0-beta3` pre-release, reintroducing both vulnerabilities

## [0.2.7] - 2026-06-22

### Changed

- changed the Java dependencies to their latest versions

## [0.2.6] - 2026-06-18

### Changed

- changed the Java dependencies to their latest versions
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to correct the OkHttp version (`5.3.2` → `5.4.0`)

## [0.2.5] - 2026-06-09

### Changed

- changed the Java dependencies to their latest stable versions
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to reflect the Spring Boot parent bump from `3.4.13` to `3.5.14`

### Security

- kept `log4j2.version` pinned to `2.26.0` instead of the auto-updated `3.0.0-beta3`: Spring Boot silently ignores the `3.x` pre-release override and falls back to the CVE-affected `log4j-api` `2.24.x` (`CVE-2026-34477`, `CVE-2026-34479`)

## [0.2.4] - 2026-06-03

### Security

- bumped `spring-boot-starter-parent` from `3.4.13` to `3.5.14` to remediate `CVE-2026-40972` and `CVE-2026-40973` (HIGH severity in Spring Boot `3.4.x`)
- overrode `log4j2.version` to `2.26.0` to remediate `CVE-2026-34477` and `CVE-2026-34479` in `log4j-api 2.24.3` shipped by Spring Boot `3.5.14`

### Changed

- bumped `jackson-bom.version` from `2.21.3` to `2.22.0`
- bumped `logback.version` from `1.5.32` to `1.5.34`

### Fixed

- fixed ProGuard dead-code false positive for `RestService` by adding `.proguard-keep.pro` keep rules; the abstract class is intended to be subclassed by library consumers at runtime

## [0.2.3] - 2026-05-29

### Changed

- changed the Java dependencies to their latest versions

## [0.2.2] - 2026-05-19

### Changed

- changed the Java dependencies to their latest versions
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to fix Joda-Time version (2.14.1 → 2.14.2) and CI workflow name (java-maven.yaml → maven-library.yaml)

## [0.2.1] - 2026-04-29

### Changed

- changed the Java dependencies to their latest versions

## [0.2.0] - 2026-04-28

### Added

- added `CLAUDE.md` with build commands, architecture notes, and conventions for Claude Code sessions

### Changed

- refreshed `.github/copilot-instructions.md` to reflect Java 21, Spring Boot 3.4, updated dependency versions, and library (non-bootable) project status

## [0.1.1] - 2026-04-15

### Changed

- changed the Java dependencies to their latest versions

## [0.1.0] - 2026-03-13

### Added

- added GitHub Actions workflow for CI/CD pipeline

### Changed

- changed Apache HttpComponents from `4.x` to `5.x` for compatibility with Spring Boot `3.x`
- changed dependency versions to use Spring Boot managed versions where possible (`spring-context-support`, Jackson, Gson)
- changed Java version from `1.8` to `21` to match CI environment
- changed OkHttp from `4.9.2` to `4.12.0`, Guava from `32.0.0-jre` to `33.4.0-jre`, Joda-Time from `2.9.9` to `2.13.0`, JUnit from `4.13.1` to `4.13.2`
- changed Spring Boot parent from `2.1.0.RELEASE` to `3.4.13` to resolve dependency vulnerabilities

### Fixed

- fixed `CVE-2020-29582` false positive for `kotlin-stdlib` by adding a `dependency-check` suppression file
- fixed `CVE-2025-68161` by overriding `log4j2.version` to `2.25.3` (Socket Appender TLS hostname verification)
- fixed CI `maven-verify` and `sast:codeql` failures by removing `spring-boot-maven-plugin` since this is a library project, not a bootable application
- fixed OWASP Dependency-Check build failure by adding the `dependency-check-maven` plugin with NVD API configuration
- fixed package declarations in `RestService.java` and `ObjectNotFoundException.java` to match directory structure (`com.services` instead of `com`)
- fixed Trivy SCA vulnerabilities by overriding tomcat (`10.1.52`), logback (`1.5.32`) and jackson-bom (`2.18.6`) managed versions

### Removed

- removed `spring-boot-maven-plugin` from build configuration (unnecessary for a library project)
- removed Travis CI configuration in favor of GitHub Actions
