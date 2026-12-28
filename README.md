# ci-security-baseline

[![ci](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml)

Minimal DevSecOps baseline for container repositories:

- **Gitleaks** secret detection in CI and [`.pre-commit-config.yaml`](./.pre-commit-config.yaml)
- **Hadolint** Dockerfile linting
- **Non-root container assertion** via `docker inspect`
- **Trivy** filesystem vulnerability & misconfig scan
- Reusable workflow at [`.github/workflows/reusable-security.yml`](./.github/workflows/reusable-security.yml)

## Reuse in another repository

```yaml
jobs:
  security:
    uses: qwertqaze102-prog/ci-security-baseline/.github/workflows/reusable-security.yml@main
    with:
      image: ghcr.io/org/my-service:1.0.0
      dockerfile: Dockerfile
```

## License

MIT
