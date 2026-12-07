# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## What this is

`rest-arch` is a Java 21 / Spring Boot 4.1 **library** (not a bootable application). It provides an abstract `RestService<T extends Serializable>` base class for consuming REST APIs. There is no `spring-boot-maven-plugin` — you cannot run `mvn spring-boot:run`.

## Build and test

```bash
mvn clean install   # compile + test
mvn test            # tests only
mvn package -DskipTests  # JAR without tests
```

## Architecture

- `RestService<T>` resolves its generic type via reflection at construction time. Concrete subclasses inherit typed `getForEntity`, `getForList`, `postForEntity`, `postForList` methods.
- Base URL injected via `@Value("${app.restservice.base}")`; the consuming application defines it. This library's `application.properties` does not set it, and must not (a value there ships a hard-coded host in the JAR).
- `RestService`, its constructor, and its `get*`/`post*` methods are package-private (only `verifyMap` is public), so consumer subclasses must live in package `com.services`. Every non-private member is consumer-facing API.
- `ObjectNotFoundException` thrown on 404; error messages resolved through `MessageSource` + `LocaleContextHolder`.
- Package root is `com`; services live under `com.services`.

## Key dependencies

Spring Boot 4.1.1 (Spring Framework 7.0.9), OkHttp 5.x, Apache HttpComponents Client 5.x, Guava, Joda-Time, JUnit 4; exact versions live in `pom.xml` and move with every automated bump. Jackson is Jackson 3 — `jackson-databind`/`jackson-core` live under the `tools.jackson.core` group (`jackson-annotations` kept its old coordinates), all managed by the Spring Boot parent's `tools.jackson:jackson-bom`. `RestService` imports `tools.jackson.*`. Gson is also Spring Boot managed.

## Dependency security

- OWASP `dependency-check-maven` (12.2.0) is wired into the build with `failBuildOnCVSS=7` and a `dependency-check-suppression.xml`. Run it with `mvn dependency-check:check` (needs `NVD_API_KEY`; CI passes it as a secret).
- Several versions are pinned in `pom.xml` `<properties>` (`tomcat`, `logback`, `log4j2`, `httpcore5`/`httpclient5`) to override the Spring Boot 4.1.1 managed versions and clear flagged CVEs. `spring-framework` is deliberately **not** overridden — Boot 4.1.1 already manages 7.0.9, the release that remediates the flagged `spring-core` CVEs (reaching it is why the parent moved to Boot 4). Read the inline comments before changing any pin — some carry explicit "do NOT bump" warnings (e.g. `log4j2` must stay on stable `2.26.1`, not a `3.0.0-beta*`, which reintroduces the CVEs). A blind dependency upgrade will regress the security posture.

## Conventions

- Commit subjects are `type(scope): message` in simple past tense with a lowercase first word (e.g. `chore(deps): updated Java dependencies`), following [rios0rios0 Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow).
- `null` checks use `Objects.isNull` / `Objects.nonNull`.
- SLF4J logging via `LoggerFactory.getLogger(getClass())`.

## CI

GitHub Actions (`.github/workflows/default.yaml`) delegates to `rios0rios0/pipelines/.github/workflows/maven-library.yaml@main`.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
