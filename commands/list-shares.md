---
description: List all shared folders on the NAS and refresh the volume snapshot in context.
allowed-tools: Bash, Write
---

# List Shared Folders

Read `context/nas-profile.md` to get the configured NAS IP and SSH user, then list shared folders:

```bash
# List top-level shared folders on volume1
ssh <user>@<nas-ip> "ls -la /volume1/"

# If additional volumes exist, list them too
ssh <user>@<nas-ip> "df -h | grep volume"
```

Display the results clearly, then save the `ls -la /volume1/` output to `context/volumes/volume1-snapshot.txt` with a timestamp header.

If additional volumes (volume2, volume3, etc.) are detected, list and snapshot them as well, saving each to `context/volumes/volume<N>-snapshot.txt`.

If `context/nas-profile.md` is not yet populated, prompt the user to run `/first-run` first.
