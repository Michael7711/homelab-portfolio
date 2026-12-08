# Homelab portfolio

I build and maintain a personal Linux homelab to explore virtualisation, storage, infrastructure automation and service reliability. This portfolio documents selected engineering decisions and the checks used to validate them.

[Personal portfolio](https://michael7711.github.io/) · [GitHub profile](https://github.com/Michael7711)

## Engineering focus

| Area | Technologies and approach |
| --- | --- |
| Compute | Linux, KVM virtual machines and Docker workloads |
| Storage and recovery | ZFS snapshots, encrypted Restic backups and bounded restore tests |
| Service lifecycle | Versioned configuration, staged updates, checkpoints and rollback rehearsals |
| Operations | Git-based documentation, runbooks and explicit validation before accepting changes |

## Architecture

My lab consists of a primary virtualisation and storage server, a separate backup and file server, and cloud virtual machines for remote connectivity.

```mermaid
flowchart TB
    Client["Mac development workstation"]
    Cloud["Cloud VMs: connectivity and gateway"]
    subgraph Primary["Primary server · Ubuntu / KVM"]
        Host["Core i7-14700K · 128 GiB DDR5"]
        VMs["Virtual machines and host containers"]
        SSD["2 × 2 TB NVMe · ZFS mirror"]
        HDD["4 × 8 TB HDD · RAIDZ1"]
        GPU["Tesla P40 / RTX 2060 passthrough"]
        Host --> VMs
        SSD --> VMs
        HDD --> VMs
        GPU --> VMs
    end
    subgraph Secondary["Backup and file server · Debian"]
        Backup["Core i7-6700 · 32 GiB DDR4"]
        Local["HDD storage and separate USB disks"]
        Backup --> Local
    end
    Client -. Management .-> Primary
    Cloud -. Connectivity .-> Primary
    Primary -. Selected backups and replication .-> Secondary
```

- [Physical hardware and device connections](docs/hardware.md): motherboards, processors, memory, NVMe, SATA disks, PCIe cards, cooling and GPU assignments.
- [Virtual machines and storage architecture](docs/architecture.md): guest roles, virtual disks, host services, networking and recovery boundaries.

The diagrams show documented relationships rather than a live network map. Hardware observations are dated, and planned or unverified relationships are labelled separately.

## Selected case studies

- [Proving a backup can restore](docs/backup-restore.md) — A targeted Restic restore exposed a file-selection bug. After fixing it, I verified the contents and metadata of the full 72-file sample.
- [Rolling back a partial service update](docs/service-update-rollback.md) — I interrupted a paired Minecraft proxy update in an isolated lab and checked that recovery returned both proxies to the previous release.

## Scope

This is a curated engineering portfolio, not a deployment guide or a complete infrastructure inventory. Host identities, network addresses, access policies and operational configuration are intentionally omitted. The case studies describe bounded exercises; they do not establish full disaster recovery or uninterrupted production service.

## Licence

Original documentation and diagrams are available under the [MIT licence](LICENSE). Personal identity and any third-party material are excluded.
