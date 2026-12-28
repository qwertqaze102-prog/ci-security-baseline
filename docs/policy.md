# Security Gate Policy

This repository enforces baseline static and container checks on every push and pull request.

## Gates

| Gate | Tool | Failure Mode |
| :--- | :--- | :--- |
| Secret detection | `gitleaks` | Hard fail (`--exit-code 1`) using `.gitleaks.toml` |
| Dockerfile lint | `hadolint` | Hard fail on policy violations |
| Non-root runtime | `docker inspect` | Fails if `.Config.User` is empty, `0`, or `root` |
| FS vuln/misconfig | `trivy fs` | Reports `HIGH,CRITICAL` (`--exit-code 0` in template; switch to `1` once baseline waivers are recorded) |

## Local reproduction

```bash
docker run --rm -v "$PWD:/repo:ro" zricethezav/gitleaks:latest detect --source=/repo --config=/repo/.gitleaks.toml --no-git --exit-code 1
docker run --rm -i hadolint/hadolint:v2.18.0 < sample-app/Dockerfile
docker run --rm -v "$PWD:/src:ro" aquasec/trivy:latest fs --scanners vuln,misconfig --severity HIGH,CRITICAL /src
```

## Waivers

Keep every allowlist entry narrow, documented with reason, and paired with a review date.
