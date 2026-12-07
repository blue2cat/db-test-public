# db-test-public

Minimal pnpm project with a v13 lockfile, for testing [dependabot/dependabot-core#17142](https://github.com/dependabot/dependabot-core/pull/17142).

`pnpm-workspace.yaml` opts into the v13 format (`lockfile.format: v13`), which pnpm 12.19+ writes. `etag` is pinned to 1.7.0, so Dependabot should propose an update to the latest 1.x.
