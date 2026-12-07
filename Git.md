<!-- markdownlint-disable MD041 -->

![Git Cheatsheet](img/Git-1.png)

![Git Cheatsheet](img/Git-2.png)

![Git Cheatsheet](img/Git-3.png)

## Naming conventions

### Branch prefixes

| Prefix | Use it for | SDD process | `<KEY>` |
| --- | --- | --- | --- |
| `feat` | Code: new behavior | Yes | Required |
| `fix` | Code: a bug fix | Yes | Required |
| `hotfix` | Code: an urgent fix, in Simplified Git Flow only. Its PR targets the production branch | Yes | Required |
| `spec` | Specifications: the spec PR, before the implementation | Yes | Required |
| `chore` | Maintenance that does not change the code or the tests | No | Optional |
| `docs` | Documentation, but not the specifications (they use `spec`) | No | Optional |
| `refactor` | A change to the code structure, with the same behavior | No | Optional |
| `test` | Tests only, or a temporary branch to try something | No | Optional |
| `ci` | The CI and CD configuration (CDS) | No | Optional |
| `build` | The build system or the dependencies | No | Optional |
| `poc` | A proof of concept | No | Optional |

### Commit types

| Type | Use it for | Example | Version bump |
| --- | --- | --- | --- |
| `feat` | New behavior that a user or a client can see | `feat(api): add the quota endpoint` | minor |
| `fix` | A bug fix: the code now does what the spec says | `fix(order): reject a negative amount` | patch |
| `docs` | Documentation only, specs included: `.feature`, `openapi.yaml`, ADRs, runbooks | `docs(spec): add the quota scenarios` | patch |
| `style` | Format only: spaces, line breaks, lint fixes. No change to logic | `style: apply gofmt` | patch |
| `refactor` | A change to the code structure, with the same behavior | `refactor(order): extract the validator` | patch |
| `perf` | The same behavior, faster or with fewer resources | `perf(db): add an index on orders.status` | patch |
| `test` | Add or fix tests only | `test(order): cover the error path` | patch |
| `build` | The build system or the dependencies: `Makefile`, `go.mod`, Dockerfile | `build: bump the Go version to 1.23` | patch |
| `ci` | The CI configuration: pipelines, CDS workflows | `ci: run the lint step on each PR` | patch |
| `chore` | Other maintenance that does not change the code or the tests | `chore: update .gitignore` | patch |
| `revert` | Undo an earlier commit | `revert: feat(api): add the quota endpoint` | patch |
