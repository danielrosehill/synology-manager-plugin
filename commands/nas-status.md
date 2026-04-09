---
description: Query the NAS for current disk usage, RAID status, and running services, then update the storage report in context.
allowed-tools: Bash, Read, Write, Edit
---

# NAS Status

Read `context/nas-profile.md` to get the configured NAS IP and SSH user, then run the following commands via SSH and display a summary:

```bash
# Disk usage
ssh <user>@<nas-ip> "df -h"

# RAID status
ssh <user>@<nas-ip> "cat /proc/mdstat"

# Running services (Synology)
ssh <user>@<nas-ip> "synoservice --list 2>/dev/null | head -40"

# System load
ssh <user>@<nas-ip> "uptime && free -h"
```

After displaying the results, update `context/storage-report.md` with the current disk usage figures and timestamp.

If `context/nas-profile.md` is not yet populated, prompt the user to run `/first-run` first.
