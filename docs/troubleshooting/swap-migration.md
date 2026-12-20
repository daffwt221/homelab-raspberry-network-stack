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

These steps describe the March 2026 migration. See the [December follow-up](#follow-up-2026-12-20)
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

## Follow-up (2026-12-20)

The Pi initially used zram with a lower-priority NVMe swapfile. On December 20,
the USB connection failed and swapoff returned an I/O error. The logs do not
establish how many pages were on the NVMe at the time.

The [swap tasks](../../ops/swap/tasks.yml) configure 512 MiB of logical zram
capacity with disk writeback disabled and set `vm.swappiness=10`. They remove
the old NVMe swap entry from `/etc/fstab` and leave the file on disk.
The change takes effect on the next planned reboot. Docker still needs the
[NVMe volume](nvme-usb-power-instability.md).

After reboot, verify that only `/dev/zram0` is active, its size is 512 MiB,
its backing device is `none`, and swappiness is 10.

```bash
swapon --show
cat /sys/block/zram0/backing_dev
sysctl vm.swappiness
```
