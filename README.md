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
- CodeQL and Dependabot are managed separately from these CI workflows.
