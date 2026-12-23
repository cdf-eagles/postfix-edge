# postfix-edge

[![CI](https://github.com/cdf-eagles/postfix-edge/actions/workflows/ci.yaml/badge.svg)](https://github.com/cdf-eagles/postfix-edge/actions/workflows/ci.yaml)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
[![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE)

A container image that runs [Postfix](https://www.postfix.org/) as an inbound edge mail transfer agent (MTA). It accepts mail on port 25 for your domains, from trusted networks only, and hands it to a mailbox server such as Stalwart, Dovecot, or Cyrus IMAP over the Local Mail Transfer Protocol (LMTP).

It delivers nowhere else and offers no authentication: authenticated submission (ports 465 and 587) belongs on the mailbox server.

## Documentation

- [Configuration](docs/configuration.md): defaults, overrides, volumes, capabilities, and the health check
- [Example pod](examples/pod.yaml) for `podman kube play` or Kubernetes
- [Contributing](CONTRIBUTING.md) and [changelog](CHANGELOG.md)

## Image

```sh
podman pull ghcr.io/cdf-eagles/postfix-edge:latest
```

Built for `linux/amd64` and `linux/arm64` on Alpine Linux, on every push to `main` and weekly for Alpine's security fixes.

| Tag | Newest build of |
| --- | --- |
| `latest` | The image |
| `<postfix version>`, such as `3.11.8` | That Postfix release |
| `<postfix version>-<YYYYMMDD>.<run>`, such as `3.11.8-20261127.4` | One build, by the number of its continuous integration (CI) run; never moved. A re-run adds `-<attempt>`. **Pin this tag, or a digest, in production.** |
| `latest-amd64`, `latest-arm64` | One architecture |

Verify the image's build provenance with the GitHub command-line tool:

```sh
gh attestation verify oci://ghcr.io/cdf-eagles/postfix-edge:latest --repo cdf-eagles/postfix-edge
```

## Run

This joins an existing pod, `mail`, that publishes port 25 and holds a backend listening for LMTP on port 24:

```sh
podman run -d --name postfix-edge --pod mail \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add FOWNER \
  --cap-add SETUID --cap-add SETGID --cap-add NET_BIND_SERVICE \
  -e POSTFIX_EDGE_DOMAINS=example.internal \
  -e POSTFIX_EDGE_MYNETWORKS="127.0.0.0/8 192.0.2.0/24" \
  -v /path/to/tls:/etc/postfix-edge/tls:ro \
  -v postfix-queue:/var/spool/postfix \
  ghcr.io/cdf-eagles/postfix-edge:latest
```

Keep `/var/spool/postfix` on a persistent volume, or queued mail is lost with the container.

> [!WARNING]
> Before you widen `POSTFIX_EDGE_MYNETWORKS`, check which client address Postfix sees, in the log's `connect from` lines. Port forwarding that rewrites the source address can make the setting [admit everyone](docs/configuration.md#check-the-client-address).

## Settings

The container exits with code 64 and a message when a setting is missing or malformed.

| Variable | Default | Meaning |
| --- | --- | --- |
| `POSTFIX_EDGE_DOMAINS` | required | Domains to accept mail for, separated by commas or spaces |
| `POSTFIX_EDGE_HOSTNAME` | `mail.<first domain>` | Host name in the banner and `Received:` headers |
| `POSTFIX_EDGE_LMTP` | `inet:127.0.0.1:24` | Backend: `inet:<host>:<port>` or `unix:<path>` |
| `POSTFIX_EDGE_MYNETWORKS` | `127.0.0.0/8` | Networks allowed to send, in Postfix `mynetworks` syntax; all others are refused |
| `POSTFIX_EDGE_TLS` | `may` | Transport Layer Security (TLS): `may` offers STARTTLS, `encrypt` requires it before `MAIL`, `none` turns it off. `may` and `encrypt` need the certificate and key |
| `POSTFIX_EDGE_TLS_CERT` | `/etc/postfix-edge/tls/tls.crt` | Certificate chain, in Privacy-Enhanced Mail (PEM) format |
| `POSTFIX_EDGE_TLS_KEY` | `/etc/postfix-edge/tls/tls.key` | Private key, in PEM format |
| `POSTFIX_EDGE_VERIFY_RECIPIENTS` | `yes` | `yes` refuses recipients the backend does not know. `no` accepts them, and Postfix sends a bounce when the backend refuses |

Set any other Postfix parameter with an [override file](docs/configuration.md#overrides).

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE).

The published image also contains software under its own licenses:

- Postfix: IBM Public License 1.0 or Eclipse Public License 2.0, at the recipient's choice
- Alpine Linux packages, among them BusyBox and apk-tools (GNU General Public License 2.0), musl (MIT), and OpenSSL (Apache 2.0)

It holds no Linux kernel. To list every package in an image with its license:

```sh
podman run --rm --entrypoint apk ghcr.io/cdf-eagles/postfix-edge:latest list --installed
```

The source of each package is in Alpine's [aports repository](https://gitlab.alpinelinux.org/alpine/aports) on the branch of the image's Alpine release (`3.24-stable`), whose build files name each upstream source archive. Postfix's own source is at [postfix.org](https://www.postfix.org/).
