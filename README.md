<p align="center">
  <img src="img/logo/logo2.png" alt="Homelab Logo" width="340"/>
</p>

<h1 align="center">Homelab Stack</h1>

<p align="center">
  <strong>Containerized Network & Monitoring Stack on Low-Resource Hardware</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/daffwt221/homelab-raspberry-network-stack/main/cpu.json&cacheSeconds=60" />
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/daffwt221/homelab-raspberry-network-stack/main/ram.json&cacheSeconds=60" />
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/daffwt221/homelab-raspberry-network-stack/main/updated.json&cacheSeconds=60" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-Raspberry%20Pi%202B-red" />
  <img src="https://img.shields.io/badge/Docker-Enabled-blue" />
  <img src="https://img.shields.io/badge/Monitoring-Prometheus%20%2B%20Grafana-green" />
  <img src="https://img.shields.io/badge/Network-Tailscale-purple" />
  <img src="https://img.shields.io/badge/Storage-NVMe-critical" />
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#stack">Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#monitoring">Monitoring</a> •
  <a href="#design-rationale">Design</a> •
  <a href="#threat-model">Security</a>
</p>

---

## Overview

Homelab built on a Raspberry Pi 2B running as an always-on infrastructure node. The Pi handles DNS filtering, overlay networking, containerized services, lightweight NAS storage, and infrastructure monitoring, all without exposing any public ports.

---

## Stack

### Hardware

- Raspberry Pi 2B (1GB RAM, always-on)
- NVMe drive (container volumes and persistent data)

### Networking

- Tailscale (WireGuard-based mesh VPN)
- Subnet router for `192.168.1.0/24`
- Exit node capability for full-tunnel routing
- Split DNS routing for internal services

### Private HTTPS access

Internal services are exposed through a Caddy reverse proxy using private HTTPS.

DNS resolution is handled by Pi-hole with the `home.arpa` namespace:

- `grafana.home.arpa`
- `4get.home.arpa`
- `portainer.home.arpa`
- `prometheus.home.arpa`

Pi-hole resolves service names to the Raspberry Pi Tailscale address, and Caddy routes HTTPS requests to the correct local Docker service.

Caddy uses an internal CA for TLS certificates trusted by local clients.

---

### Internal DNS

Services use the reserved `home.arpa` namespace.

Ansible provisions Pi-hole and Unbound, internal DNS names, upstream resolution,
web settings and required blocklists through [ops/pihole](ops/pihole/README.md).

DNS lookup:

`Client → Tailscale DNS → Pi-hole → Raspberry Pi Tailscale IP`

Examples:

- <https://grafana.home.arpa>
- <https://4get.home.arpa>
- <https://portainer.home.arpa>
- <https://prometheus.home.arpa>
- <https://node-exporter.home.arpa>
- <https://pihole.home.arpa>

### Containers

- Docker
- Portainer (management UI)

### Monitoring components

- Prometheus + Node Exporter → Grafana
- Tracks CPU, memory, disk, network, and load metrics

### Services

- Pi-hole (DNS filtering + query logging)
- [4get](https://git.lolcat.ca/lolcat/4get) (self-hosted search frontend)

### Resilience

- log2ram (optional; reduces SD card writes by buffering logs in RAM)
- Watchdog (automatic reboot on system hang)

### Provisioning

- Ansible (automated setup and deployment)

---

## Incidents & Troubleshooting

| Incident | Root Cause | Doc |
|---|---|---|
| Host unreachable, Docker/SSH/Tailscale unavailable, metrics curl failures | USB resets and NVMe I/O errors that can leave ext4 read-only | [nvme-usb-power-instability.md](docs/troubleshooting/nvme-usb-power-instability.md) |
| System instability, DNS failures, container hangs | Swap thrashing on SD card under memory pressure | [swap-migration.md](docs/troubleshooting/swap-migration.md) |
| Docker containers unresponsive despite showing as Up | Memory pressure causing inconsistent Docker state | [docker-unresponsive-incident.md](docs/troubleshooting/docker-unresponsive-incident.md) |

---

## Getting Started

### Configuration

Before deploying, create your local Ansible config from the example:

```bash
cp group_vars/all.yml.example group_vars/all.yml
```

Then edit `group_vars/all.yml` to match your setup:

```yaml
user: pi
compose_path: /home/pi/homelab-stack
compose_file: docker-compose.yml

nvme_uuid: YOUR_NVME_FILESYSTEM_UUID
docker_data_root: /mnt/nvme/docker
service_bind_address: 127.0.0.1
enable_log2ram: false

tailscale_authkey: XXXXX
tailscale_hostname: homelab-pi
tailscale_advertise_routes: 192.168.1.0/24
tailscale_advertise_exit_node: true
```

With healthchecks enabled, set `nvme_uuid` to the filesystem UUID reported by
`findmnt -n -o UUID --mountpoint /mnt/nvme`. If the local DNS prerequisites
are still being set up, set `install_homelab_healthcheck: false` until they are ready.

You can generate a Tailscale auth key at [login.tailscale.com/admin/settings/keys](https://login.tailscale.com/admin/settings/keys).
The auth key can also be supplied with the `TAILSCALE_AUTHKEY` environment variable for the first provisioning run.

By default, the playbook binds the HTTP backends that Caddy proxies to
`127.0.0.1` and Caddy's HTTPS listener to the node's Tailscale IPv4 address.
The phone photo intake listens separately on port `2222` for SFTP and uses
`photo_backup_bind_address` to control its bind address.

log2ram is disabled by default because it is not supplied by every Raspberry Pi
OS package source. To enable it, first configure a trusted repository that
provides the `log2ram` package, then set `enable_log2ram: true`. The playbook does
not add a Debian repository to Raspberry Pi OS.

Prometheus config and alert rules live in `prometheus/` and are copied by the playbook.

Pull requests are checked by the validation workflow in
`.github/workflows/validate.yml`. It validates shell scripts, YAML, Docker
Compose, Ansible syntax, Prometheus configuration, and the host healthcheck
test suite. See
[validation-ci.md](docs/validation-ci.md).

Container data is stored under `docker_data_root`, so Caddy, Grafana, Prometheus,
and Portainer state can live on NVMe instead of the SD card. Volume permissions
are set automatically by the playbook. No manual `chown` is required.

Image versions and memory limits are defined in [docker-compose.yml](docker-compose.yml)
and the [Caddy Dockerfile](caddy/Dockerfile). The limits are tuned for the Pi 2B
with 1 GB of RAM. Grafana uses the standard image with the bundled Prometheus
data source plugin. Automatic plugin preinstallation is disabled so startup can
proceed without a download from the plugin catalog.

Healthchecks are configured for Caddy, Prometheus, Node Exporter, Grafana, and
Portainer. Check their status after deployment with:

```bash
docker compose ps
```

After provisioning, the host-level `homelab-healthcheck.timer` checks containers,
local DNS, the NVMe mount, SSH, and Tailscale. It attempts service recovery and
saves bounded diagnostic logs, including container logs before restarts.
Containers that Docker reports as `starting` can finish starting before their
HTTP probes count towards recovery. A critical container that stays unhealthy
after a restart attempt can still count towards the host reboot threshold.

Eligible host reboots share a persistent cooldown of 10, 20, then 30 minutes
after boot. Limits apply per recovery episode, and 30 minutes of continuously
healthy checks reset the counters. Storage faults such as ext4 errors or a
read-only mount block automatic reboots. See the
[healthcheck guide](ops/healthcheck/README.md) for limits, setup, and diagnostics.

Thermal and NVMe SMART samples are logged by
`/etc/systemd/system/homelab-thermal-monitor.timer` and exported to Prometheus
through Node Exporter's textfile collector. Logs are kept under
`/var/log/homelab-thermal/thermal.log`; source files live under
`ops/thermal-monitor/`.

The 4get scraper service is behind the optional Compose profile. To include it, run Compose with `--profile optional`.

### Phone photo backups

FolderSync uploads phone photos and videos over encrypted SFTP to the
`photo-backup-sftp` container on port 2222. Uploads are stored on the NVMe;
the container has a 128 MiB memory limit and key-only authentication.
See [photo backup setup](ops/photo-backup/README.md) and the
[data flow](ops/photo-backup/flow.md) for provisioning and phone configuration.
Keep uploads one-way, disable remote deletion, and retain another independent
backup before deleting originals or cloud copies.

### Automated provisioning (Ansible)

Run provisioning on the Raspberry Pi. The inventory uses a local connection.
Install the declared Ansible collections before running the playbook.

```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook -i inventory.ini playbook.yml
```

The playbook handles installing Docker, Docker Compose, Tailscale, Samba, and
SMART tooling. It configures Tailscale authentication, IPv4 and IPv6
forwarding for advertised routes, the hardware watchdog, and optional log2ram.
It copies the Prometheus configuration and deploys the container stack. The
host healthcheck timer is enabled at the end of provisioning when configured.
The playbook also installs the thermal monitor.

After the first Tailscale run, approve the advertised subnet route and exit node in the Tailscale admin console if required by your tailnet policy.

For unattended access to the Pi, open [Machines](https://login.tailscale.com/admin/machines), find `homelab`, and choose **Disable key expiry** from its menu. If the Pi still shows `Logged out`, reauthenticate it once over the local network.

### Manual deployment

If Docker and persistent storage are already set up, bring up the stack directly.
Set up the [SFTP directories and authorized keys](ops/photo-backup/README.md)
before starting the photo intake container.

```bash
cp .env.example .env
$EDITOR .env
docker compose up -d
```

For manual deployment, keep `SERVICE_BIND_ADDRESS=127.0.0.1` and set
`TAILSCALE_IP` in `.env` to the output of `tailscale ip -4`. Persistent data is
stored under `DOCKER_DATA_ROOT` from `.env`.

### Trust the private CA

Caddy issues certificates from its private internal CA. After the first start,
copy the generated root certificate out of the container:

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
```

Import that certificate into the operating system or browser trust store, then
verify the connection:

```bash
curl --cacert ./caddy-root.crt https://grafana.home.arpa
```

---

## Architecture

The Pi serves as subnet router, exit node, DNS server (Pi-hole), reverse proxy (Caddy), Docker host, and monitoring node.

```mermaid
flowchart LR
    Client[Remote client<br/>Laptop or phone]
    Phone[Phone with FolderSync]

    subgraph Pi[Raspberry Pi 2B]
        TS[Tailscale<br/>subnet router and exit node]
        DNS[Pi-hole and Unbound<br/>via Ansible]
        Caddy[Caddy HTTPS<br/>internal CA]
        Apps[Docker services<br/>Grafana, Prometheus, Node Exporter, Portainer<br/>4get optional]
        Photo[Photo intake<br/>SFTP on port 2222]
        Host[Host services<br/>Samba, log2ram, watchdog]
    end
    LAN[Home LAN<br/>192.168.1.0/24]
    Internet[Internet]

    Client -->|Encrypted overlay| TS
    TS -->|DNS query for *.home.arpa| DNS
    DNS -.->|Returns Pi Tailscale IP| Client
    TS -->|HTTPS| Caddy
    Caddy -->|Loopback-only backends| Apps
    Phone -->|Key-only SFTP| Photo
    TS -->|Subnet route| LAN
    TS -->|Exit-node traffic| Internet
```

### Traffic flow

```text
DNS lookup:    Client → Tailscale DNS → Pi-hole → Raspberry Pi Tailscale IP
HTTPS request: Client → Tailscale overlay → Caddy → Docker service
```

Application and monitoring services run in Docker. Tailscale, Samba, the
hardware watchdog, optional log2ram, and the current Pi-hole/Unbound setup run on the host.
No router port forwarding is required; remote HTTPS access is bound to the
Tailscale interface.

---

## Monitoring

Metrics pipeline: `Node Exporter → Prometheus → Grafana`

Prometheus scrapes itself at `http://localhost:9090/metrics` and Node Exporter
at `http://node-exporter:9100/metrics` over the Compose network. The Caddy
`home.arpa` URLs serve HTTPS clients using the Tailscale and Pi-hole DNS path.
Grafana queries Prometheus at `http://prometheus:9090` over the Compose network.

If the `node` target is down, run these checks on the Raspberry Pi from the
deployment directory (the default is `/mnt/nvme/homelab-raspberry-network-stack`).

```bash
docker compose exec prometheus wget -qO /dev/null -S http://node-exporter:9100/metrics
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
```

From another directory, pass `-f /path/to/docker-compose.yml` after
`docker compose`. After editing the mounted configuration and passing
validation, run `docker compose restart prometheus`. In Prometheus Targets,
confirm that both jobs are UP, then query `node_uname_info{job="node"}` in
Grafana Explore.

If only Grafana returns `502` after a cold start, check `docker compose ps grafana`
and `docker compose logs --tail=80 grafana`. The healthcheck allows five minutes
for startup on the Pi 2B. Once Grafana listens, `curl -fsS http://127.0.0.1:3000/api/health`
should report `"database": "ok"`. If several services are down, check Docker and
`/mnt/nvme` first. See [Incidents & Troubleshooting](#incidents--troubleshooting).

Basic Prometheus alert rules are included for unreachable Node Exporter, high memory usage, swap usage, low disk space, and sustained load.

The GitHub Actions badge update workflow runs through the private homelab network using Tailscale, internal DNS resolution, and Caddy HTTPS validation.

See [`GitHub Actions Metrics Pipeline`](docs/github-actions-pipeline.md) for the complete architecture and security model.

---

## Network Behavior

**Normal operation:** Devices connect via Tailscale mesh. Traffic is peer-to-peer where possible. DNS queries go through Pi-hole.

**Restricted networks (e.g. university Wi-Fi):** Exit node is enabled, routing all traffic through the Pi. DNS filtering stays active.

No router port forwarding is required. Caddy listens on the Tailscale address
and its HTTP backends use loopback by default. If Tailscale is unreachable, use
SSH over the LAN when available and run `tailscale status` on the Pi. A
`Logged out` state requires reauthentication even when Docker is healthy.

---

## Design Rationale

The overlay VPN handles remote access. Caddy is the HTTPS entry point for the
web services and their backends use loopback. Docker provides service isolation and portability, while Portainer is
treated as a privileged administration component because it can access the
Docker socket. Prometheus + Grafana provide system visibility, optional log2ram
can reduce SD card wear, and the hardware watchdog provides automatic recovery from hangs.
Ansible keeps the setup reproducible and version-controlled.

---

## Threat Model

| Threat | Mitigation |
|---|---|
| Automated internet scans | No public inbound ports |
| Open port exposure | Overlay VPN (Tailscale) for all access |
| Unencrypted traffic on public Wi-Fi | Exit node + WireGuard encryption |
| DNS tracking / malicious domains | Pi-hole DNS filtering |
| Container breakout / Docker socket abuse | Loopback-only backends, tailnet-restricted management access, and explicit treatment of Portainer as a privileged component |
| Management plane exposure | Bind Caddy to the Tailscale IP and keep backend services on loopback |

---

## Limitations

- Pi 2B: constrained CPU and 1GB RAM
- USB 2.0 bottleneck for NVMe storage
- Single point of failure (no redundancy)
- Dependent on Tailscale's coordination server
- Not suitable for compute-heavy workloads
- Portainer requires Docker socket access, which should be treated as highly privileged
- DNS deployment requires outbound recursive DNS access and successful blocklist downloads
- The local `fourget-armhf` image must be built separately before enabling the optional profile

---

## TODO

- [x] Container memory limits (`mem_limit` / `--memory`)
- [x] NVMe-backed container data paths
- [x] Prometheus alert rules
- [x] Tailscale subnet route / exit node provisioning
- [x] Provision phone photo intake with FolderSync and containerized SFTP
- [x] Private HTTPS reverse proxy with Caddy
- [x] Internal DNS with Pi-hole + home.arpa
- [ ] NAS backup automation
- [ ] Expand homelab with an additional node (offload heavy services)
- [x] Infrastructure as Code (Ansible / Docker Compose versioning)
