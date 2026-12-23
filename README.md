# hook-email

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-email?label=version&color=blue)](https://github.com/SemRels/hook-email/releases/latest)
[![CI](https://github.com/SemRels/hook-email/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-email/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-email)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-email/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-email)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-email)](https://api.reuse.software/info/github.com/SemRels/hook-email)

Sends a release notification email with the new version and changelog details.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-email`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)); it runs as a hooks
plugin (`HooksPlugin.OnSuccess`). Install the binary in `~/.semrel/plugins/` or
anywhere on your `$PATH`.

## Installation

```sh
semrel plugin install @semrel/hook-email
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-email/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-email:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-email:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-email/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-email"
    phase: release
    args:
      smtp_host: "smtp.example.com"
      smtp_port: "587"
      smtp_user: "semrel-bot"
      smtp_pass: "${SMTP_PASSWORD}"
      from: "semrel@example.com"
      to: "team@example.com,ops@example.com"
      subject_template: "Release {{ .TagName }} is live"
      tls: "true"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment of the
semrel process (for example as a CI secret) instead of using `args`; `args`
take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `smtp_host` | `SEMREL_PLUGIN_SMTP_HOST` | Required | SMTP server hostname. | None |
| `smtp_port` | `SEMREL_PLUGIN_SMTP_PORT` | Optional | SMTP server port. | 587 |
| `smtp_user` | `SEMREL_PLUGIN_SMTP_USER` | Required | SMTP username used for authentication. | None |
| `smtp_pass` | `SEMREL_PLUGIN_SMTP_PASS` | Required | SMTP password used for authentication. | None |
| `from` | `SEMREL_PLUGIN_FROM` | Required | From address for the release email. | None |
| `to` | `SEMREL_PLUGIN_TO` | Required | Comma-separated list of recipient email addresses. | None |
| `subject_template` | `SEMREL_PLUGIN_SUBJECT_TEMPLATE` | Optional | Custom subject template for the release email. | Built-in subject |
| `tls` | `SEMREL_PLUGIN_TLS` | Optional | Enable or disable TLS for the SMTP connection. | true |

## Release context used

semrel sends the release context with every gRPC call. The plugin reads these
values from that context only, never from the process environment.

| Value | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_CHANGELOG` | Generated changelog text for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Testing

Call the plugin through semrel to try a configuration without a full release:

```sh
semrel plugin call ./bin/plugin --phase release --version 1.4.0 --dry-run \
  --arg smtp_host=smtp.example.com --arg from=semrel@example.com \
  --arg to=team@example.com
```

`--dry-run` prints the rendered message and destination (the password is
masked). Drop it to send the email for real.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported. Running the binary
directly prints a hint and exits with code 2; `plugin --version` prints the
plugin version.

## Example behavior

On a real release, the plugin sends an email that includes the new version, tag
name, and changelog. In dry-run mode it reports what would be sent without
sending the message.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-email/
