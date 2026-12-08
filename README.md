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

## Architecture · recovery view

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <img src="assets/architecture-light.png" width="432" alt="A Linux host runs a KVM virtual machine for Docker services. Two recovery layers cover workload data: ZFS snapshots and encrypted Restic file backups.">
</picture>

This conceptual diagram shows the recovery-related layers covered by the case studies, rather than the complete network or physical topology. Linux and KVM provide virtualisation, and selected workloads run in Docker inside a service virtual machine (VM). At the storage layer, ZFS snapshots preserve a point in time. At the file layer, encrypted Restic backups let me retrieve selected files into a separate recovery workspace.

## Selected case studies

- [Proving a backup can restore](docs/backup-restore.md) — A targeted Restic restore exposed a file-selection bug. After fixing it, I verified the contents and metadata of the full 72-file sample.
- [Rolling back a partial service update](docs/service-update-rollback.md) — I interrupted a paired Minecraft proxy update in an isolated lab and checked that recovery returned both proxies to the previous release.

## Scope

This is a curated engineering portfolio, not a deployment guide or a complete infrastructure inventory. Host identities, network addresses, access policies and operational configuration are intentionally omitted. The case studies describe bounded exercises; they do not establish full disaster recovery or uninterrupted production service.
