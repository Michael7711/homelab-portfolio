# Homelab portfolio

I use my Linux homelab to run services and work through the problems that come with maintaining them. These notes show how I test whether data can be recovered and whether a service change can be undone.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <img src="assets/architecture-light.png" width="432" alt="A Linux host runs a KVM virtual machine for Docker services. Two recovery layers cover workload data: ZFS snapshots and encrypted Restic file backups.">
</picture>

This diagram shows the layers covered by the case studies. Linux and KVM provide virtualisation, and selected workloads run in Docker inside a service virtual machine (VM). At the storage layer, ZFS snapshots preserve a point in time. At the file layer, encrypted Restic backups let me retrieve selected files into a separate recovery workspace.

## Selected case studies

- [Proving a backup can restore](docs/backup-restore.md) — A targeted Restic restore exposed a file-selection bug. After fixing it, I verified the contents and metadata of the full 72-file sample.
- [Rolling back a partial service update](docs/service-update-rollback.md) — I interrupted a paired Minecraft proxy update in an isolated lab and checked that recovery returned both proxies to the previous release.
