# Git reference fixture

actionlint tests resolve the refs and objects of this repository on github.com. The repository is archived, so its refs and objects do not change.

## Refs

| Ref                           | Target                                              |
| ----------------------------- | --------------------------------------------------- |
| `refs/heads/master`           | master commit                                       |
| `refs/heads/shared`           | master commit                                       |
| `refs/heads/v1`               | branch commit                                       |
| `refs/tags/v1`                | master commit                                       |
| `refs/tags/v1-annotated`      | annotated tag of the master commit                  |
| `refs/tags/v1-nested`         | annotated tag of `v1-annotated`                     |
| `refs/tags/heads/shared`      | branch commit                                       |
| `refs/tags/off-branch`        | annotated tag of a commit that no branch contains   |
| `refs/tags/off-branch-commit` | the commit that no branch contains                  |
| `refs/tags/tree`              | root tree of the master commit                      |
| `refs/tags/tree-tag`          | annotated tag of the root tree of the master commit |
| `refs/tags/blob`              | this file at the master commit                      |

GitHub rejects branch and tag names that start with `refs/`, so `refs/tags/refs/heads/shared` cannot exist here.

## Action directories

| Directory                    | Contents                                |
| ---------------------------- | --------------------------------------- |
| `/`                          | composite action                        |
| `dockerfile-only`            | `Dockerfile`, mode 100644               |
| `dockerfile-only-lowercase`  | `dockerfile`, mode 100644               |
| `dockerfile-only-executable` | `Dockerfile`, mode 100755               |
| `nested/dockerfile-only`     | `Dockerfile`, mode 100644               |
| `dockerfile-and-manifest`    | Docker action manifest and `Dockerfile` |
| `dockerfile-symlink`         | `Dockerfile` as a symbolic link         |
| `dockerfile-directory`       | `Dockerfile` as a directory             |
| `no-action`                  | neither a manifest nor a `Dockerfile`   |

`.github/workflows/reusable.yml` is a reusable workflow. `renovate.json` turns Renovate off.
