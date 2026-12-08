# Physical hardware

[Back to portfolio](../README.md) · [Virtual infrastructure](architecture.md)

The hardware inventory below is a public-safe summary of the physical device observations on 17 November 2026. It omits serial numbers, hardware addresses, PCI bus addresses, management endpoints and physical location. Later changes are identified separately.

## Primary server

```mermaid
flowchart TB
    Board["ASUS PRIME Z790-P WIFI"]
    CPU["Intel Core i7-14700K<br/>20 cores / 28 threads"]
    RAM["4 × 32 GiB DDR5<br/>128 GiB"]
    Board --- CPU
    Board --- RAM
    subgraph NVMe["NVMe endpoints"]
        OS["Synology SNV3410 400 GB"]
        N1["WD_BLACK SN850X 2 TB"]
        N2["WD_BLACK SN850X 2 TB"]
    end
    Board --- OS
    Board --- N1
    Board --- N2
    OS --> Root["Ubuntu OS · LVM / ext4"]
    N1 --> Mirror["ZFS SSD mirror"]
    N2 --> Mirror
    Board --- SATA["Onboard Intel SATA AHCI"]
    SATA --- HDD["4 × HGST 8 TB HDD"]
    HDD --> Raid["ZFS RAIDZ1"]
    Board --- P40["Tesla P40 24 GB"]
    Board --- RTX["RTX 2060"]
    Board --- NIC["Broadcom dual-port 10 GbE"]
    Board --- Onboard["Realtek 2.5 GbE / Intel Wi-Fi"]
    CPU --- IGPU["Intel UHD 770 · host graphics"]
    P40 --> ML["GPU compute VM"]
    RTX --> Win["Windows graphics VM"]
```

This graph expresses observed device connections and intended roles, not motherboard lane allocation or the current negotiated PCIe link widths. The precise slot and cable arrangement should be checked physically.

| Component | Specification | Purpose |
| --- | --- | --- |
| Motherboard | ASUS PRIME Z790-P WIFI | Main platform and onboard controllers |
| Processor | Intel Core i7-14700K; 8 performance cores and 12 efficiency cores, 28 threads | Host workloads and KVM guests |
| Memory | 4 × 32 GiB DDR5, 128 GiB installed; observed at 4200 MT/s | Shared host and VM memory budget |
| Integrated graphics | Intel UHD 770 | Host graphics |
| Compute GPU | NVIDIA Tesla P40, 24 GB VRAM | PCI passthrough to Linux GPU/ML guest |
| Graphics GPU | NVIDIA GeForce RTX 2060 | PCI passthrough declared for Windows graphics guest, including associated audio, USB and UCSI functions |
| Network expansion | Broadcom BCM57412 dual-port 10 GbE | Host network interfaces |
| Onboard network | Realtek RTL8125 2.5 GbE, Intel Wi-Fi | Additional host network interfaces |
| OS SSD | Synology SNV3410 400 GB NVMe | EFI, boot and LVM/ext4 Ubuntu root |
| VM SSD pool | 2 × 2 TB WD_BLACK SN850X NVMe | Mirrored ZFS storage, including VM disks |
| HDD pool | 4 × 8 TB HGST HUS728T8TAL SATA HDD | ZFS RAIDZ1 storage, datasets and selected virtual disks |

All observed internal HDDs use the onboard Intel SATA AHCI controller. No separate HBA was identified in those paths. The SSD mirror replaced an older independent-pool layout; neither mirror member is a spare.

### Chassis and cooling

The earlier physical inventory recorded a Jonsbo D41 Mesh ATX case, Thermalright 1000 W Gold power supply and Arctic Liquid Freezer III 360 top radiator. Additional fans provide airflow around the GPUs and HDDs. The passively cooled Tesla P40 uses a custom duct and dedicated fan. Exact current fan placement, wiring and airflow have not been physically reverified since that historical inventory.

## Separate backup and file server

```mermaid
flowchart TB
    B["HP Z240 Tower"]
    B --- C["Intel Core i7-6700<br/>4 cores / 8 threads"]
    B --- M["32 GiB DDR4"]
    B --- O["Samsung 256 GB NVMe"]
    O --> OS["Debian · ext4"]
    B --- S["Onboard SATA controller"]
    S --- D1["Single 3 TB HDD"]
    S --- D2["3 × 3 TB HDD"]
    D1 --> Scratch["Scratch pool · no redundancy"]
    D2 --> Pool["ZFS RAIDZ1"]
    B --- U["USB storage"]
    U --- Stage["4 TB staging disk"]
    U --- Repo["4 TB encrypted Restic repository disk"]
```

| Component | Specification and purpose |
| --- | --- |
| Platform | HP Z240 Tower workstation |
| Processor | Intel Core i7-6700, 4 cores / 8 threads, Intel HD Graphics 530 |
| Memory | 4 × 8 GiB DDR4, observed at 2133 MT/s |
| Network | Intel I219-LM onboard Ethernet |
| Boot storage | Samsung SM961/PM961 family 256 GB NVMe, Debian ext4 root |
| Scratch storage | Single 3 TB Seagate HDD; no vdev redundancy |
| File/storage pool | 3 × 3 TB HDD, two Seagate and one Hitachi, ZFS RAIDZ1 |
| Removable storage | Two separate 4 TB WD USB disks, one staging area and one encrypted Restic repository |

The two machines serve different purposes: compute and primary storage on the first, separate file storage and selected recovery copies on the second. Redundancy is not a substitute for a verified backup.

## Evidence boundaries

Hardware models, controller relationships and storage assignments derive from the documented November inventory. Exact physical bay positions, PCIe lane routing and cable labels remain unverified. The diagrams intentionally do not claim live health or current utilisation.
