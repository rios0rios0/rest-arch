# Copilot Instructions for rest-arch

## Project Overview

`rest-arch` is a RESTful architecture reference **library** built with **Java 21** and **Spring Boot 4.1**. It provides an abstract `RestService<T>` base class that encapsulates common patterns for consuming REST APIs (GET, POST, JSON deserialization, error handling), intended to be extended by concrete service classes in applications that integrate with external REST backends. This is a library JAR, not a bootable application — there is no `spring-boot-maven-plugin`.

## Repository Structure

```
.github/
  skills/
    code-review/SKILL.md      # Repo-tailored PR review skill
  workflows/
    default.yaml              # CI/CD pipeline (delegates to shared pipeline)
    claude-mention.yaml       # Claude on @-mentions (delegates to shared pipeline)
    claude-review.yaml        # Claude PR review (delegates to shared pipeline)
src/
  main/
    java/com/services/
      ObjectNotFoundException.java  # Custom exception for 404 responses
      RestService.java              # Abstract generic REST client base class
    resources/
      application.properties   # Spring Boot application configuration (port 8080)
  test/
    java/com/
      ApplicationTest.java     # Spring Boot application entry point for tests
.changes/unreleased/           # Pending chlog changelog fragments
pom.xml                        # Maven project descriptor
AGENTS.md                      # Shared AI agent instructions (CLAUDE.md only imports it)
CONTRIBUTING.md                # Contribution guidelines and development workflow
CHANGELOG.md                   # Version history, generated from the chlog fragments
```

## Technology Stack

- **Language**: Java 21
- **Framework**: Spring Boot 4.1.1 (Spring Framework 7.0.9, spring-boot-starter-web)
- **Build**: Apache Maven
- **HTTP clients**: Spring `RestTemplate`, OkHttp 5.x, Apache HttpComponents Client 5.x
- **JSON**: Jackson 3 under the `tools.jackson.core` group (`jackson-annotations` keeps its old coordinates), Gson — all Spring Boot managed
- **Utilities**: Guava, Joda-Time
- **Testing**: JUnit 4, spring-boot-starter-test
- Exact versions live in `pom.xml`; automated updates bump them weekly.
- **CI/CD**: GitHub Actions — delegates to `rios0rios0/pipelines/.github/workflows/maven-library.yaml@main`

## Build, Test, and Run Commands

```bash
# Install dependencies and compile (runs tests by default)
mvn clean install

# Run only the test suite
mvn test

# Package the library JAR without running tests
mvn package -DskipTests
```

## Architecture and Design Patterns

- **Abstract generic service**: `RestService<T extends Serializable>` uses Java generics and reflection to auto-resolve the entity type at construction time. Concrete subclasses annotated with `@Service` inherit typed `getForEntity`, `getForList`, `postForEntity`, and `postForList` methods.
- **Configuration via `@Value`**: The base URL for the remote REST API is injected through `${app.restservice.base}`, which the consuming application must define; this library's `application.properties` does not set it.
- **Package-private API**: `RestService`, its constructor, and its `get*`/`post*` methods are package-private (only `verifyMap` is public), so concrete subclasses must live in package `com.services`.
- **Centralized error handling**: `HttpClientErrorException` is caught in `getRequest`/`postRequest`; 404 errors throw an `ObjectNotFoundException` with a localized message; any other 4xx is logged and the call returns `null`. 5xx errors (`HttpServerErrorException`) are not caught and propagate to the caller.
- **Internationalization**: Error messages are resolved via `MessageSource` using the current locale (`LocaleContextHolder`).
- **Date normalisation in query params**: `verifyMap` serialises `Date` values as `yyyy-MM-dd` strings before appending them to query strings.

## CI/CD Pipeline

The `.github/workflows/default.yaml` triggers on pushes and PRs to `main`, on all tags, and on manual dispatch. It reuses the organisation-wide reusable workflow at `rios0rios0/pipelines/.github/workflows/maven-library.yaml@main`, which handles compilation, testing, and artefact publishing automatically.

## Dependency Security

- The build wires in OWASP `dependency-check-maven` (12.2.0) with `failBuildOnCVSS=7` and a `dependency-check-suppression.xml`. Run the scan with `mvn dependency-check:check` (requires `NVD_API_KEY`, which CI supplies as a secret).
- `pom.xml` `<properties>` pin overrides on top of the Spring Boot 4.1.1 managed versions (`tomcat`, `logback`, `log4j2`, `httpcore5`/`httpclient5`) specifically to remediate CVEs. `spring-framework` is intentionally left un-pinned — Boot 4.1.1 manages 7.0.9, which is the release that already clears the flagged `spring-core` CVEs. The inline comments are authoritative — some pins carry "do NOT bump" warnings (notably `log4j2` must stay on stable `2.26.1` rather than a `3.0.0-beta*`). Do not suggest raising these to "latest" without checking the comment; a naive upgrade reintroduces known vulnerabilities.

## Development Workflow

1. Fork the repository and create a feature branch: `git checkout -b feat/my-change`
2. Build and verify: `mvn clean install`
3. Run tests: `mvn test`
4. Commit as `type(scope): message` in simple past tense with a lowercase first word (e.g. `fix(security): stopped Dependency-Check from passing without scanning`), following the [rios0rios0 Git Flow guide](https://github.com/rios0rios0/guide/wiki/Git-Flow)
5. Open a pull request against `main`

## Coding Conventions

- `@SuppressWarnings("unchecked")` is used on the abstract class due to the generic type-cast in the constructor.
- Package root is `com`; services live under `com.services`.
- Logging uses SLF4J (`LoggerFactory.getLogger(getClass())`).
- `null` checks prefer `Objects.isNull` / `Objects.nonNull` over direct `== null` comparisons.
- Commented-out code (e.g., `putForEntity`, `delete`) is retained as reference; remove or implement when adding new HTTP verb support.

## Common Tasks

### Adding a new REST entity service
1. In the consuming application (not this library), create a class in package `com.services` annotated with `@Service` — `RestService` and its methods are package-private.
2. Extend `RestService<YourEntity>` where `YourEntity implements Serializable`.
3. Use the inherited `getForEntity`, `getForList`, `postForEntity`, `postForList` methods, passing relative URL paths.

### Changing the base URL
Set `app.restservice.base` in the consuming application's configuration. Do not add a value to this library's `src/main/resources/application.properties` — it would ship inside the JAR as a hard-coded host.

### Releasing a new version
1. Create a branch `bump/x.x.x`.
2. Compile the fragments pending under `.changes/unreleased/` into a version section with `chlog batch auto && chlog merge` — never edit `CHANGELOG.md` by hand (AutoBump does this for you: it reads the fragments directly).
3. Open a PR against `main`; merge it.
4. Create a Git tag via the [GitHub tags page](https://github.com/rios0rios0/rest-arch/tags).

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
