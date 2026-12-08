# Virtual machines and storage architecture

[Back to portfolio](../README.md) · [Physical hardware](hardware.md)

The primary Ubuntu 26.04 host runs KVM/libvirt, ZFS and selected Docker workloads directly on the host. Other workloads run inside guests. ZFS is managed on the physical host, not by the Docker service VM.

## Compute and device assignment

```mermaid
flowchart TB
    subgraph Host["Primary physical host"]
        KVM["KVM / libvirt"]
        Docker["Host Docker workloads"]
        ZFS["Host ZFS"]
        SSD["NVMe mirror"]
        HDD["HDD RAIDZ1"]
        SSD --> ZFS
        HDD --> ZFS
        ZFS --> KVM
        subgraph Guests["Virtual machines"]
            App["Linux service VM"]
            ML["Linux GPU / ML VM"]
            FW["OPNsense routing VM"]
            W["Windows graphics VM"]
            WS["Windows server VM"]
            Dev["Linux development VM"]
        end
        KVM --> App & ML & FW & W & WS & Dev
        P40["Tesla P40"] -->|PCI passthrough| ML
        RTX["RTX 2060"] -->|PCI passthrough| W
        App --> Games["Containerised game services"]
        ML --> Inference["Image ML and local inference"]
    end
```

The routing appliance provides isolated virtual network segments. The diagram omits real interface names, routes, addresses, ingress rules and authentication configuration.

| Guest | Role | Virtual disk backing | Direct device assignment |
| --- | --- | --- | --- |
| Service VM | Linux application and game server containers | SSD mirror; 512 GiB sparse ZVOL | None documented |
| GPU/ML VM | Linux image machine learning and local inference | SSD mirror; 200 GiB ZVOL | Tesla P40 |
| Routing VM | OPNsense virtual networking and isolation | SSD mirror; 16 GiB ZVOL | Virtual interfaces |
| Windows graphics VM | Windows GPU workloads | SSD mirror; 500 GiB and 1 TiB virtual disks | RTX 2060 and associated PCI functions, declared |
| Windows server VM | Separate Windows guest | HDD RAIDZ1; 500 GiB ZVOL | None documented |
| Development VM | Persistent remote engineering workspace; 6 vCPUs, 12 GiB RAM at provisioning | SSD mirror; 100 GiB sparse ZVOL | No GPU passthrough |

Guest disk sizes are nominal capacities, not physical allocation or guaranteed reserved space. The first five guest definitions were documented in the 17 November inventory. The development VM was provisioned and verified on 5 December. This table does not imply every guest is currently running. The GPU/ML guest runs inference separately from the development VM.

## Storage and recovery relationships

```mermaid
flowchart LR
    subgraph Primary["Primary physical host"]
        Mirror["NVMe mirror"]
        HDD["HDD RAIDZ1"]
        VDisk["VM virtual disks"]
        Data["Service and host data"]
        Snap["Local ZFS snapshots"]
        Mirror --> VDisk
        HDD --> VDisk
        Mirror --> Data
        HDD --> Data
        Mirror --> Snap
        HDD --> Snap
    end
    subgraph Secondary["Separate backup / file server"]
        Stage["File staging"]
        Repo["Encrypted Restic repository"]
        Replica["Selected ZFS replicas"]
        Stage --> Repo
    end
    Data -. Selected file exports .-> Stage
    Snap -. Selected replication .-> Replica
```

These are distinct recovery mechanisms. ZFS snapshots retain point-in-time storage state; Restic captures selected files into an encrypted repository. Replication provides another copy for selected storage, but it is not a claim that every dataset is replicated or that all replica schedules are active. The historical records include paused flows and unverified recovery coverage.

Two separate cloud VMs support remote connectivity and gateway roles. The development workstation controls remote work without being required to relay server-to-server backup payloads. Specific public admission, VPN and firewall details remain private.

## Verified engineering examples

- [Backup restoration](backup-restore.md): 72-file bounded restore, including content and metadata checks.
- [Interrupted service update](service-update-rollback.md): isolated rollback exercises for paired service changes.

These tests demonstrate defined recovery scenarios, not complete disaster recovery qualification.
