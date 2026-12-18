# Swap Migration (SD → NVMe)
18-03-2026
## Context

The Raspberry Pi 2B (1GB RAM) was experiencing system instability under load, DNS resolution failures, unresponsive containers, Tailscale disconnections, and eventual full system hangs requiring manual reboot.

## Root Cause

Grafana dashboards showed sustained high RAM usage with swap utilization reaching ~24%. Since swap was allocated on the SD card, the slow I/O throughput created a bottleneck under memory pressure.

![Grafana](https://raw.githubusercontent.com/daffwt221/homelab-raspberry-network-stack/main/img/grafana_monitor_18-03-2026.png)

System logs confirmed unclean filesystem unmounts and journal recovery on boot, consistent with swap-induced I/O stalls leading to system freezes.

Root cause: memory pressure → swap thrashing on SD card → I/O saturation → system hang.

## Fix

These steps describe the March 2026 migration. See the [December follow-up](#follow-up-2026-12-18)
for the current Raspberry Pi OS setup.

Migrated swap from SD card to NVMe-attached storage.

1. Disabled default SD-based swap:

```bash
sudo dphys-swapfile swapoff
sudo systemctl disable dphys-swapfile
```

2. Created a 512M swapfile on NVMe:

```bash
sudo fallocate -l 512M /mnt/nvme/swapfile
sudo chmod 600 /mnt/nvme/swapfile
sudo mkswap /mnt/nvme/swapfile
sudo swapon /mnt/nvme/swapfile
```

3. Persisted across reboots:

```bash
echo "/mnt/nvme/swapfile none swap sw 0 0" | sudo tee -a /etc/fstab
```

4. Reduced swappiness to minimize unnecessary swap usage:

```bash
# /etc/sysctl.conf
vm.swappiness=10
```

## Result

Swap usage dropped significantly post-migration. System remains stable under normal workload, with no further unresponsive episodes or unclean shutdowns. SD card I/O load reduced.

## Takeaways

- 1GB of RAM is tight when running multiple containers, swap placement matters a lot
- SD card swap is unusable under sustained memory pressure due to I/O limitations
- Grafana + Prometheus monitoring was critical for identifying the root cause

## Follow-up (2026-12-18)

The Pi now uses zram at priority 100 and keeps the existing 512 MiB NVMe
swapfile at priority 10. The default `rpi-swap` configuration had been using
`/var/swap` on the SD card as zram writeback storage. The drop-in at
`/etc/rpi/swap.conf.d/90-zram-only.conf` sets `Mechanism=zram`, which keeps zram
in RAM. `vm.swappiness=10` is set in `/etc/sysctl.d/90-swappiness.conf`.

The [playbook swap tasks](../../ops/swap/tasks.yml) make this reproducible.
They use the existing `nvme_uuid` in the local `group_vars/all.yml` to validate
the active and persistent NVMe mounts, reuse the existing swapfile, and add
the following entry to `/etc/fstab` for the next boot.

```fstab
/mnt/nvme/swapfile none swap sw,pri=10,nofail 0 0
```

With the NVMe absent at boot, the Pi can still use zram. A disk disconnect
while pages are already on NVMe remains an I/O failure. See the
[NVMe USB power incident](nvme-usb-power-instability.md) for that failure mode.

After applying the playbook and rebooting, verify the swap devices and config.

```bash
swapon --show
cat /sys/block/zram0/backing_dev
sysctl vm.swappiness
```

With the NVMe connected, expect only `/dev/zram0` (priority 100) and
`/mnt/nvme/swapfile` (priority 10), with `backing_dev` set to `none` and
`vm.swappiness` set to `10`.
