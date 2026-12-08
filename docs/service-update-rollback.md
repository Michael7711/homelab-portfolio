# Rolling back a partial service update

I rehearsed an update to a Minecraft protocol compatibility plugin shared by two Velocity proxies. Velocity sits between players and the game servers. The failure I wanted to exercise was a restart halfway through the update, with the two proxies left on different versions.

## Decision

Updating each proxy independently would simplify the individual restart, but recovery would have to infer which changes had finished. I chose to treat the pair as one change. A checkpoint preserved the previous plugin files, and a journal on disk recorded whether the operation was still applying or had finished. That gave rollback a recovery point and a record it could use after an interruption.

## Result

In an isolated runtime exercise, both proxies started on the previous version. I changed one proxy, leaving the other on the previous version, then restored both and checked that they started again. The game lobby stayed up throughout.

In a separate controller exercise, I interrupted the update after one replacement and interrupted rollback again. On retry, both previous sets of plugin files were restored and the journal recorded the rollback as complete.

The runtime and controller exercises covered different parts of recovery. An integrated rehearsal with actual player sign-in and routing remained open, so these results were evidence for rollback behaviour in the lab.

[Back to the homelab portfolio](../README.md)
