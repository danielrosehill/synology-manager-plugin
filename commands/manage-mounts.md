---
description: View, add, or remove NFS/SAMBA mounts between the local machine and the NAS.
argument-hint: "[list|mount <share> <local-path>|unmount <local-path>]"
allowed-tools: Bash, Read, Write
---

# Manage NAS Mounts

Read `context/nas-profile.md` to get the configured NAS IP and SSH user.

Based on the argument provided:

## list
Show current mounts to/from the NAS:

```bash
mount | grep <nas-ip>
```

Update `context/mounts/current.txt` with the output.

## mount <share> <local-path>
Mount a NAS shared folder to a local path:

```bash
# Create mount point if it doesn't exist
mkdir -p <local-path>

# For NFS:
sudo mount -t nfs <nas-ip>:/volume1/<share> <local-path>

# For SAMBA/CIFS:
sudo mount -t cifs //<nas-ip>/<share> <local-path> -o username=<user>
```

After mounting, verify with `mount | grep <nas-ip>` and update `context/mounts/current.txt`.

## unmount <local-path>
Unmount a previously mounted NAS share:

```bash
sudo umount <local-path>
```

After unmounting, update `context/mounts/current.txt`.

---

If no argument is provided, list current mounts and ask the user what they would like to do.

If `context/nas-profile.md` is not yet populated, prompt the user to run `/first-run` first.
