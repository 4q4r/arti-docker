<div align="center">

# 🐳 arti-docker

**A minimal, security-hardened Docker image for Arti — the Tor Project's Rust implementation of a Tor client.**

Fully static musl binary · distroless runtime · non-root · multi-arch (amd64 / arm64) · rebuilt from upstream `main`

[![Docker Image Size](https://img.shields.io/docker/image-size/whn0thacked/arti-docker?style=for-the-badge&logo=docker&logoColor=white&color=blue)](https://hub.docker.com/r/whn0thacked/arti-docker)
[![Docker Pulls](https://img.shields.io/docker/pulls/whn0thacked/arti-docker?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/whn0thacked/arti-docker)
[![Architecture](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-important?style=for-the-badge)](#)
[![Security: non-root](https://img.shields.io/badge/security-non--root-success?style=for-the-badge)](#-security-hardening)
[![Base Image](https://img.shields.io/badge/base-distroless%2Fstatic%3Anonroot-blue?style=for-the-badge)](https://github.com/GoogleContainerTools/distroless)
[![Upstream](https://img.shields.io/badge/upstream-Arti%20(Tor%20Project)-7D4698?style=for-the-badge)](https://gitlab.torproject.org/tpo/core/arti)

[Docker Hub](https://hub.docker.com/r/whn0thacked/arti-docker) · [Quick Start](#-quick-start) · [Configuration](#-configuration) · [Architecture](#-architecture) · [Security](#-security-hardening) · [Build](#-build)

</div>

---

## 📑 Table of Contents

- [Important Notice](#-important-notice)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Onion Services](#-onion-services)
- [Security Hardening](#-security-hardening)
- [Build](#-build)
- [Testing](#-testing)
- [License](#-license)
- [Useful Links](#-useful-links)

---

## ⚠️ Important Notice

Arti is a Tor client. Using Tor may be restricted, monitored, or illegal depending on your jurisdiction. Operating Tor relays, bridges, or onion services carries additional legal and operational considerations.

**You are responsible for compliance with local laws** and for safe deployment (firewalling, access control, logging, monitoring).

Arti is under **active development** by The Tor Project. While functional, it may not yet have full feature parity with the C Tor implementation. Check the [upstream status](https://gitlab.torproject.org/tpo/core/arti) before production use.

---

## 🗺️ Architecture

```mermaid
flowchart TB
    subgraph CI["GitHub Actions — every 6 h · Dockerfile/workflow push · manual dispatch"]
        Check["Read upstream HEAD<br/>gitlab.torproject.org/tpo/core/arti"] --> Compare{"New commit<br/>vs state.json?"}
        Compare -- yes --> Buildx["buildx multi-arch<br/>linux/amd64 · linux/arm64"]
        Compare -- no --> Skip["Skip build"]
    end

    subgraph Stages["Two-stage Dockerfile"]
        Builder["build — dhi.io/alpine-base:3.23-dev<br/>rustup nightly · cargo -p arti --all-features<br/>-Z build-std · strip · readelf static assert"] --> Runtime["runtime — gcr.io/distroless/static:nonroot<br/>/usr/local/bin/arti · USER nonroot (65532)"]
    end

    Buildx --> Stages
    Stages --> Hub[("Docker Hub<br/>latest · YYYYMMDD · sha-HASH")]
    Buildx --> State["Commit state.json<br/>upstream commit metadata"]

    Hub --> App["arti container<br/>read-only rootfs · cap_drop ALL"]
    App --> Ports["9050/tcp — SOCKS5<br/>9053 tcp+udp — DNS over Tor<br/>9150/tcp — exposed, not configured"]
    App --> Volume[("Named volume<br/>/tmp/arti — cache + state")]
```

The workflow polls the upstream GitLab API on a `0 */6 * * *` schedule, compares the newest `main` commit with `.github/arti-docker/state.json`, and builds only when it changed. A successful build pushes three tags (`latest`, `YYYYMMDD`, `sha-HASH`), records the upstream commit in `state.json`, and commits that state back to the repository.

---

## 📂 Project Structure

```text
arti-docker/
├── Dockerfile                          # Two-stage build: Alpine/musl builder → distroless runtime
├── README.md                           # This document
├── LICENSE                             # GNU GPL v3.0
└── .github/
    ├── workflows/
    │   └── arti-docker-build.yml       # 6-hourly upstream check, multi-arch build & push
    └── arti-docker/
        └── state.json                  # Last built upstream commit, author, date, build timestamp
```

There is no application source in this repository: the image compiles the upstream `tpo/core/arti` tree at build time and pins the exact upstream commit through the `ARTI_REF` build argument.

---

## ✨ Features

- **🔐 Secure by default:** Distroless runtime + non-root user + static binary.
- **🏗 Multi-arch:** Supports `amd64` and `arm64`.
- **📦 Fully static binary:** Statically linked against musl — no dynamic libc, no dynamic linker, no shared-library dependencies. The build fails if `readelf` finds a program interpreter.
- **🌐 Full-featured:** Built with `--all-features` — SOCKS proxy, DNS resolver, onion services (client & server), pluggable transports, RPC, key management.
- **🧾 Config-driven:** Mount a TOML config or configure entirely via CLI flags.
- **🔄 Auto-updated:** CI checks for new upstream `main` commits every 6 hours and rebuilds automatically.
- **🧰 Build-time pinning:** Upstream repo/ref are configurable via build args; CI pins `ARTI_REF` to the exact upstream commit SHA.
- **🧩 Auditable record:** Each build mirrors the upstream commit metadata into `.github/arti-docker/state.json`.

---

## 🚀 Quick Start

### Docker Compose (recommended)

Create `docker-compose.yml`:

```yaml
services:
  arti:
    image: whn0thacked/arti-docker:latest
    container_name: arti
    restart: unless-stopped
    environment:
      RUST_LOG: "info"
    ports:
      - "127.0.0.1:9050:9050/tcp"
      # - "127.0.0.1:9053:9053/tcp"
      # - "127.0.0.1:9053:9053/udp"
    volumes:
      - arti-data:/tmp/arti
    tmpfs:
      - /tmp:rw,nosuid,nodev,noexec,size=16m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.1"
          memory: 128M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
        compress: "true"
    stop_grace_period: 30s

volumes:
  arti-data:
```

```bash
docker compose up -d
```

Verify:

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
# {"IsTor":true,"IP":"xxx.xxx.xxx.xxx"}
```

### Docker Run (one-liner)

```bash
docker run -d --name arti \
  -p 127.0.0.1:9050:9050 \
  -v arti-data:/tmp/arti \
  --read-only --tmpfs /tmp:rw,nosuid,nodev,noexec,size=64m \
  --security-opt no-new-privileges:true --cap-drop ALL \
  --memory 512m --cpus 1.0 \
  --restart unless-stopped \
  whn0thacked/arti-docker:latest
```

The named volume is mounted at `/tmp/arti` — the data root the image configures. Mounting it at `/var/lib/arti` has no effect, and running with only a `/tmp` tmpfs (no volume) makes Arti re-bootstrap from scratch on every restart.

---

## ⚙️ Configuration

### Environment Variables

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `RUST_LOG` | No | `info` (built-in) | Log level filter. Supports per-module granularity. |

**`RUST_LOG` examples:**

| Value | Effect |
|---|---|
| `info` | Default — recommended for production |
| `debug` | Verbose — troubleshooting |
| `warn` | Quiet — only problems |
| `arti=debug,tor_proto=info` | Per-module granularity |
| `trace` | Extreme verbosity (development only) |

### CLI Parameters (Global)

| Parameter | Short | Description |
|---|---|---|
| `--config FILE` | `-c` | Load configuration from file. Can be specified multiple times. |
| `--option KEY=VALUE` | `-o` | Override config values using TOML syntax. Can be specified multiple times. |
| `--log-level LEVEL` | `-l` | Override log level (`trace`, `debug`, `info`, `warn`, `error`). |
| `--disable-fs-permission-checks` | — | Disable filesystem permission checks (enabled by default in this image). |

### CLI Parameters (`proxy` subcommand)

| Parameter | Short | Description |
|---|---|---|
| `--socks-port PORT` | `-p` | Override SOCKS listen port (default: `9050`). |
| `--dns-port PORT` | — | Override DNS listen port (default: `9053`). |

### Subcommands

| Subcommand | Description |
|---|---|
| `proxy` | Run the SOCKS/DNS proxy **(default)**. |
| `keys list` | List all keys. |
| `keys list-keystores` | List key storage backends. |
| `keys check-integrity` | Verify key integrity. |
| `hsc key get` | Get onion service key. |
| `hsc key list` | List onion service keys. |
| `hss` | Hidden service server operations. |

### Ports

| Port | Protocol | Purpose |
|---:|---|---|
| `9050` | TCP | SOCKS5 proxy — main Tor entry point. |
| `9053` | TCP/UDP | DNS resolver — anonymized DNS queries over Tor. |
| `9150` | TCP | Exposed by the image for the Tor Browser convention; **nothing listens on it** unless you add a listener (for example `-o 'proxy.socks_listen=["0.0.0.0:9150"]'`). |

### Volumes

| Container Path | Purpose | Backup |
|---|---|---|
| `/tmp/arti` | Runtime data root configured by the image: `storage.cache_dir=/tmp/arti/cache`, `storage.state_dir=/tmp/arti/state`. Mount a named volume here to keep directory cache and state across restarts. | Optional |
| `/tmp/arti/state` | State directory set by the image. Persist it together with the keystore — losing the onion-service keys means losing the `.onion` address. | **Critical** |
| `/etc/arti.toml` | Configuration file (optional — mount from host as read-only). | Optional |

If you relocate the keystore with the `[storage.keystore]` configuration, mount that path as a volume instead.

### Container Behavior

- **ENTRYPOINT:** `/usr/local/bin/arti`
- **CMD (default):**

```text
proxy --disable-fs-permission-checks \
  -o "proxy.socks_listen=[\"0.0.0.0:9050\"]" \
  -o "proxy.dns_listen=[\"0.0.0.0:9053\"]" \
  -o "storage.cache_dir=\"/tmp/arti/cache\"" \
  -o "storage.state_dir=\"/tmp/arti/state\""
```

The container runs a SOCKS5 proxy on `9050` and a DNS resolver on `9053`, listening on all interfaces inside the container. Cache and state are redirected into `/tmp/arti`, which is why the root filesystem can stay read-only.

Override by passing your own arguments:

```bash
docker run ... whn0thacked/arti-docker:latest proxy -c /etc/arti.toml
docker run ... whn0thacked/arti-docker:latest proxy --socks-port 1080
docker run ... whn0thacked/arti-docker:latest keys list
```

---

## 🧠 Usage

### Custom config file

```bash
docker run -d --name arti \
  -p 127.0.0.1:9050:9050 \
  -v ./arti.toml:/etc/arti.toml:ro \
  -v arti-data:/tmp/arti \
  --read-only --tmpfs /tmp:rw,nosuid,nodev,noexec,size=64m \
  --security-opt no-new-privileges:true --cap-drop ALL \
  whn0thacked/arti-docker:latest \
  proxy --disable-fs-permission-checks -c /etc/arti.toml
```

### CLI overrides (no config file needed)

```bash
docker run -d --name arti \
  -p 127.0.0.1:9050:9050 \
  -p 127.0.0.1:9053:9053 \
  whn0thacked/arti-docker:latest \
  proxy \
  --disable-fs-permission-checks \
  -o 'proxy.socks_listen=["0.0.0.0:9050"]' \
  -o 'proxy.dns_listen=["0.0.0.0:9053"]' \
  -l debug
```

### DNS resolution over Tor

```bash
# Enable DNS port in compose or docker run:
# -p 127.0.0.1:9053:9053/tcp -p 127.0.0.1:9053:9053/udp

dig @127.0.0.1 -p 9053 torproject.org
nslookup torproject.org 127.0.0.1 -port=9053
```

### Use with applications

```bash
# curl
curl --socks5-hostname 127.0.0.1:9050 https://example.onion

# Environment variable (works with many apps)
ALL_PROXY=socks5h://127.0.0.1:9050 curl https://check.torproject.org/api/ip

# proxychains
echo "socks5 127.0.0.1 9050" >> /etc/proxychains.conf
proxychains curl https://check.torproject.org/api/ip

# Firefox: Settings → Network → Manual Proxy → SOCKS Host: 127.0.0.1:9050
# ✅ Check "Proxy DNS when using SOCKS v5"
```

---

## 🧅 Onion Services

### Running an onion service

Create `arti.toml` with onion service config (see [upstream docs](https://tpo.pages.torproject.net/core/arti/)):

```bash
docker run -d --name arti-hs \
  -v ./arti.toml:/etc/arti.toml:ro \
  -v arti-data:/tmp/arti \
  --read-only --tmpfs /tmp:rw,nosuid,nodev,noexec,size=64m \
  --security-opt no-new-privileges:true --cap-drop ALL \
  whn0thacked/arti-docker:latest \
  proxy --disable-fs-permission-checks -c /etc/arti.toml
```

### Key management

```bash
docker run --rm whn0thacked/arti-docker:latest keys list
docker run --rm whn0thacked/arti-docker:latest keys list-keystores
docker run --rm whn0thacked/arti-docker:latest keys check-integrity

# With the data volume mounted:
docker run --rm -v arti-data:/tmp/arti \
  whn0thacked/arti-docker:latest hsc key list
```

> **Warning:** back up the volume that holds Arti's state and keystore before recreating the container. If the onion-service keys are lost, the `.onion` address cannot be recovered.

---

## 🛡️ Security Hardening

The image and the examples in this README apply the following hardening measures:

| Measure | Description |
|---|---|
| **Distroless base** | No shell, no package manager, no utilities — minimal attack surface |
| **Non-root** | Runs as UID/GID 65532 (`nonroot`), matching the distroless `nonroot` account |
| **Static binary** | No dynamic linker, no shared libraries; the build asserts this with `readelf` |
| **Read-only FS** | Root filesystem is read-only; cache, state and `/tmp` live on tmpfs or a volume |
| **No capabilities** | All Linux capabilities dropped (`cap_drop: ALL`) |
| **No privilege escalation** | `no-new-privileges` prevents setuid/setgid abuse |
| **Resource limits** | CPU and memory limits prevent DoS |
| **Log rotation** | Prevents disk exhaustion |
| **SIGINT shutdown** | Graceful shutdown via `STOPSIGNAL SIGINT` |
| **Localhost binding** | Ports bound to `127.0.0.1` by default in examples |

---

## 🛠️ Build

This Dockerfile supports pinning upstream Arti source:

| Build arg | Default | Description |
|---|---|---|
| `ARTI_REPO` | `https://gitlab.torproject.org/tpo/core/arti.git` | Upstream Arti repository |
| `ARTI_REF` | `main` | Branch, tag, or commit to build; CI pins the upstream commit SHA |

The builder stage is `dhi.io/alpine-base:3.23-dev` with a minimal nightly Rust toolchain; the runtime stage is `gcr.io/distroless/static:nonroot` carrying the static `arti` binary, a CA bundle, and the writable `/tmp/arti` data root.

### Multi-arch build

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t whn0thacked/arti-docker:latest \
  --push .
```

### Build a specific commit

```bash
docker buildx build \
  --build-arg ARTI_REF=ba4163ed943a67cd8a55f7291797fb22a788f950 \
  -t whn0thacked/arti-docker:dev \
  --push .
```

### Local test build

```bash
docker buildx build --load -t arti:test .
docker run --rm arti:test --version
```

> **Note:** First build takes **15–40 minutes** due to LTO, `build-std`, and all features. Subsequent builds are faster thanks to BuildKit cache.

---

## 🧪 Testing

This repository ships no test suite of its own. Correctness is enforced by the build and by runtime smoke checks:

```bash
# Build locally (fails if the binary is dynamically linked)
docker buildx build --load -t arti:test .

# Distroless has no shell — exec the binary directly
docker run --rm arti:test --version

# SOCKS5 round-trip through the published image
docker run -d --rm --name arti-smoke -p 127.0.0.1:9050:9050 \
  -v arti-smoke-data:/tmp/arti whn0thacked/arti-docker:latest
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
docker rm -f arti-smoke
```

The CI workflow builds both architectures (`linux/amd64`, `linux/arm64`) and pushes only after the Dockerfile compiles; the upstream revision is recorded in `.github/arti-docker/state.json` and mirrored into `org.opencontainers.image.revision`.

---

## 📄 License

This Dockerfile, CI pipeline, and associated documentation are licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html).

Arti itself is licensed under **MIT OR Apache-2.0** by [The Tor Project](https://www.torproject.org/). This repository does not vendor Arti source: the image compiles the upstream tree at build time, and the upstream commit is pinned in `.github/arti-docker/state.json` (see [state.json](.github/arti-docker/state.json) for the current revision).

---

## 🔗 Useful Links

- **Arti upstream:** <https://gitlab.torproject.org/tpo/core/arti>
- **Arti documentation:** <https://tpo.pages.torproject.net/core/arti/>
- **Arti example config:** <https://gitlab.torproject.org/tpo/core/arti/-/raw/main/crates/arti/src/arti-example-config.toml>
- **Tor Project:** <https://www.torproject.org/>
- **Distroless images:** <https://github.com/GoogleContainerTools/distroless>
- **Docker Hub:** <https://hub.docker.com/r/whn0thacked/arti-docker>
