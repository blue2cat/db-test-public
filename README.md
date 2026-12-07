# db-test-public

Minimal pnpm project with a v13 lockfile, for testing [dependabot/dependabot-core#17142](https://github.com/dependabot/dependabot-core/pull/17142).

`pnpm-workspace.yaml` opts into the v13 format (`lockfile.format: v13`), which pnpm 12.19+ writes. `etag` is pinned to 1.7.0, so Dependabot should propose an update to the latest 1.x.

`debug` is pinned to 4.3.4 and depends on `ms` 2.1.2, so the lockfile has a transitive dependency. Bumping `debug` to the latest 4.x should also move `ms` to 2.1.3.
