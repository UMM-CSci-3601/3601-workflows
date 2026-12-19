# 3601 Shared Workflows

Reusable GitHub Actions workflows for the CSci 3601 course repositories
(`fullstack-lab`, `backend-lab`, and
`3601-iteration-template-from-subrepos`).

The top-level repositories each have a single caller workflow,
`.github/workflows/ci.yml`, that invokes the workflows here with
`uses: UMM-CSci-3601/3601-workflows/.github/workflows/<name>.yml@main`.
Because callers reference `@main`, changes merged here take effect on
the next run in every caller repository, including copies of the
iteration template created for student teams.

## Workflows

- `server-build.yml` (`gradle-build`): builds and tests the server with
  Gradle and MongoDB 7.
- `client-test.yml` (`ng-test`): runs the Angular unit tests with Node
  26 and headless Chrome.
- `client-lint.yml` (`ng-lint`): runs the Angular linter with Node 26.
- `e2e.yml` (`ng-e2e`): starts the server and runs the Cypress
  end-to-end tests.
- `codeql.yml` (`analyze`): runs CodeQL security analysis for the
  languages requested by the caller.

In reusable-workflow runs, GitHub names each check using both the caller
job ID and the called job ID, producing `gradle-build / gradle-build`,
`ng-test / ng-test`, `ng-lint / ng-lint`, and `ng-e2e / ng-e2e`.
Required status-check contexts in each repository's ruleset and
`.github/settings.yml` must use those full names. Keep the caller and
called job IDs stable so the check names remain predictable.

## Notes

- Caller repositories own their own triggers (`on:`) and choose which
  workflows to call. `backend-lab` has no client, so it only calls
  `server-build.yml`.
- The called workflows operate on the caller repository's checkout.
  They request only `contents: read` permissions, and the server jobs
  explicitly use Java 25 via `actions/setup-java`.
- The `prefer-google-maven` composite action installs a Gradle init
  script used by the workflows that invoke Gradle, adding Google's
  Maven Central mirror ahead of the repository's normal Maven Central
  repository, which remains as a fallback for artifacts the mirror does
  not yet have.
- `validate.yml` runs `actionlint` on pull requests and pushes to
  `main`. The `Protect main` ruleset should require its `validate`
  check.
- `CODEOWNERS` assigns the Faculty team as owners for changes here.
  `Protect main` should require code-owner review.
- Dependabot checks for updates to GitHub Actions used by the shared
  workflows.
- Each top-level repository owns its CodeQL triggers in a separate
  `.github/workflows/codeql.yml`. Those callers run on pull requests,
  pushes to `main`, a weekly schedule, and manual dispatch, and request
  `actions: read`, `contents: read`, and `security-events: write` for the
  CodeQL job. `fullstack-lab` and the iteration template analyze
  `java-kotlin` and `javascript-typescript`;
  `backend-lab` analyzes `java-kotlin`. The shared workflow uses the
  default security query suite and explicitly sets up Temurin Java 25
  for the Java build. Maintainability feedback comes from the language
  linters, not CodeQL.
- Dependabot in the caller repositories is managed separately from
  these CI workflows.
