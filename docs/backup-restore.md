# Proving a backup can restore

Before accepting a candidate Restic backup, I wanted evidence that I could retrieve specific files and verify them against the originals. The sample included database exports and service configuration needed for recovery.

## Decision

I chose a bounded restore from one pinned snapshot into an isolated workspace. A snapshot listing could establish that a path was present in the backup. Restoring it exercised the actual file-selection and extraction steps. A complete application rebuild would also test database import and service startup, but would require a separate environment and a broader drill.

The first pass missed a service configuration file whose name contained a literal backslash. Restic's pattern matching interpreted it as an escape. I switched to literal path selection and ran the original sample again against the same snapshot.

## Result

All 72 files in the sample restored. Their SHA-256 checksums, exact paths, sizes, permission modes and modification times matched the staged originals. A separate check also decoded one database export and parsed the other as a database archive.

The drill verified file recovery for that sample. Database import, application startup and preservation of Linux file ownership were outside its scope.

[Back to the homelab portfolio](../README.md)
