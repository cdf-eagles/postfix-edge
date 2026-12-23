# Configuration

The [README](../README.md#settings) lists the environment variables. The
entrypoint builds `main.cf` from them at every start.

To print the resulting configuration without starting Postfix, give a command
after the image:

```sh
podman run --rm -e POSTFIX_EDGE_DOMAINS=example.internal -e POSTFIX_EDGE_TLS=none \
  ghcr.io/cdf-eagles/postfix-edge:latest postconf -n
```

## Defaults

[`main.cf.defaults`](../rootfs/etc/postfix-edge/main.cf.defaults) holds the
fixed settings. Together with the environment variables they enforce:

- Only clients in `POSTFIX_EDGE_MYNETWORKS` may send.
- Only recipients in `POSTFIX_EDGE_DOMAINS` are accepted, not in their
  subdomains, so the image is never an open relay.
- Local delivery and mail for other domains go to Postfix's `error` transport.
- STARTTLS is optional unless `POSTFIX_EDGE_TLS=encrypt`. Only Transport Layer
  Security (TLS) 1.2 and later are accepted.
- `VRFY` and Simple Authentication and Security Layer (SASL) authentication are
  off, and `HELO` or `EHLO` is required.
- Postfix logs to standard output.

## Check the client address

Check which client address Postfix sees before you widen
`POSTFIX_EDGE_MYNETWORKS`: read the `connect from` lines in the log.

Some port forwarding rewrites the source address, such as Docker's userland
proxy, or rootless Podman's `rootlessport` with slirp4netns. Every client then
appears to come from an address inside the container's network, and **a
`mynetworks` that covers that address admits everyone**.

## Overrides

Files named `*.cf` in `/etc/postfix-edge/main.cf.d/` set or replace any Postfix
parameter, including the defaults above. They apply in name order, after the
environment variables. Each line is `name = value`; blank lines and lines
starting with `#` are skipped.

## Volumes

| Path | Holds |
| --- | --- |
| `/etc/postfix-edge/tls` | Certificate and key, read-only. A Kubernetes `kubernetes.io/tls` Secret mounted here matches the default file names |
| `/etc/postfix-edge/main.cf.d` | Optional overrides, read-only, for example from a ConfigMap |
| `/var/spool/postfix` | The mail queue. Mount a persistent volume so queued mail survives a restart |

At every start the entrypoint creates missing queue directories and gives the
queue to the image's own `postfix` and `postdrop` user and group IDs, which can
change between builds.

## Capabilities

The container runs as root, and Postfix starts its services as the `postfix`
user. With `--cap-drop ALL`, add back:

| Capability | Needed to |
| --- | --- |
| `CHOWN`, `FOWNER` | Create the queue directories and set their owners and modes |
| `SETUID`, `SETGID` | Drop to the `postfix` user |
| `DAC_OVERRIDE` | Let Postfix's master process reach the queue |
| `NET_BIND_SERVICE` | Bind port 25, where the runtime does not already allow unprivileged ports |

## Health check

The image declares a health check that runs `postfix-edge-healthcheck` every 30
seconds. It passes when Postfix's master process runs and port 25 completes a
Simple Mail Transfer Protocol (SMTP) handshake. Read the result with either
engine:

```sh
docker inspect --format '{{.State.Health.Status}}' postfix-edge
podman healthcheck run postfix-edge && echo healthy
```

- Podman reads a health check only from an image in Docker format. The published
  images are; build your own with `podman build --format docker`.
- A backend outage does not fail the check, so it never restarts Postfix while
  mail waits in the queue.
- `postfix-edge-healthcheck --backend` also requires the backend to answer
  `LHLO`, for an `inet:` target only. Use it as a readiness probe, **never as a
  liveness probe**, which would restart Postfix during a backend outage.
- Each check adds a `connect` and a `disconnect` line to the log.
