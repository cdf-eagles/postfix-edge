# Contributing

Pull requests are squash merged into `main`, which publishes the image.

## Checks

Set `PIP_UPLOADED_PRIOR_TO=P7D`, install the tools in `ci/requirements.txt` with
`pip`, in a virtual environment outside the clone, then run:

```sh
python3 -m py_compile tests/*.py
shellcheck -s sh scripts/*.sh rootfs/usr/local/bin/*
yamllint --strict .
pre-commit run --all-files
```

`pre-commit install` adds a push hook that refuses commits holding a secret.

## Smoke test

`scripts/smoke-test.sh` runs the image with a small Local Mail Transfer Protocol
(LMTP) server and checks the refusals, STARTTLS, delivery, the health check, an
old queue volume, and a clean stop. It needs Podman or Docker, and `openssl`:

```sh
podman build --format docker -t localhost/postfix-edge:dev .
sh scripts/smoke-test.sh localhost/postfix-edge:dev
```

It uses Podman when installed; `ENGINE=docker` selects Docker.

## Continuous integration

Jobs of the continuous integration (CI) workflow, `.github/workflows/ci.yaml`,
which runs on pull requests, on pushes to `main`, weekly, and on demand:

| Job | Does |
| --- | --- |
| Lint | shellcheck, yamllint, a compile of the test scripts, and the pre-commit hooks |
| Secret scan | gitleaks over the checked-out commit's history |
| Build and test | Builds the image and runs the smoke test, on native amd64 and arm64 runners |
| Snyk | Fails on a high or critical issue in `ci/requirements.txt`, a scan error, or a missing `SNYK_TOKEN` |
| Publish | On `main` only, after every job above passes: pushes both architectures, creates the tags, and attests the multi-architecture index. Never on a pull request |
| Tool drift | Weekly; opens an issue when Python, gitleaks, or the Snyk command-line tool is behind its latest release |

The tags follow Postfix's version; the image has none of its own. The label
`org.opencontainers.image.revision` and the index's build provenance attestation
name the commit.

### Tool versions

| Tools | Pinned in | Updated by |
| --- | --- | --- |
| Alpine base image, by digest | `Dockerfile` | Dependabot |
| Smoke test's Python image | `tests/Dockerfile` | Dependabot |
| Python tools | `ci/requirements.txt` | Dependabot |
| Hooks, among them hadolint and actionlint | `.pre-commit-config.yaml` | Dependabot |
| Actions, by commit | `.github/workflows/ci.yaml` | Dependabot |
| Python, and gitleaks and the Snyk command-line tool with checksums | `.github/workflows/ci.yaml` | Hand |

### Package cooldown

CI installs no Python package released less than seven days ago
(`PIP_UPLOADED_PRIOR_TO` in `ci.yaml`), and Dependabot's version updates wait the
same seven days.

Its security updates do not wait, so CI fails on one for a Python package until
the release is seven days old. To merge it sooner, push a commit to its branch
that sets `PIP_UPLOADED_PRIOR_TO` to `P0D` in `ci.yaml`, and restore `P7D` once
the release is seven days old.

### Secrets

`SNYK_TOKEN` must be both an Actions and a Dependabot secret, because
Dependabot's pull requests cannot read Actions secrets.
