> [!NOTE]
> [Ticket 136](https://request.op-bit.nz/Ticket/Display.html?id=136)

## Summary

ocuser01 reported inability to access their OwnCloud account on 2026-06-10, along with loss of uploaded files including a confidential data folder, data schema and SSH keys.

---

## Actions Taken

### 1. Account Access

ocuser01's password was reset using the OwnCloud CLI:

```bash
sudo -u www-data php /var/www/owncloud/occ user:resetpassword ocuser01
```

Account access was successfully restored. ocuser01 can now log in with the new temporary password.

### 2. File Recovery Investigation

The following locations were checked for recoverable file data:

- `/var/www/owncloud/data/ocuser01/files/` on app-c — directory absent; wiped by the sabotage incident
- `/home/backup/app-c/` on backup-c — contains only `/etc` config snapshots, no OwnCloud file data
- Full filesystem search on app-c for relevant file types (`.jpg`, `.png`, `.pdf`, `.wav`) — no files belonging to ocuser01 found

The MariaDB backup on backup-c (`all-databases_2026-06-09_12-00-12.sql`) contains OwnCloud database records including file metadata, but the physical file contents are absent from disk and cannot be restored from database records alone.

**Conclusion: file data is unrecoverable.**

---

## Outcome

| Item | Outcome |
|---|---|
| Account access | Restored via password reset |
| Confidential data folder | Unrecoverable — no file backup existed |
| Data schema file | Unrecoverable — no file backup existed |
| SSH keys | Unrecoverable — no file backup existed |

---

## Root Cause

The backup strategy covered MariaDB (db-c) and `/etc` config files (mgmt-c, app-c) but did not include the OwnCloud data directory (`/var/www/owncloud/data/`) on app-c. When the sabotage incident wiped this directory, no file-level backup existed to restore from.

---

## Recommendations

| # | Recommendation | Effort |
|---|---|---|
| 1 | Add rsync backup of `/var/www/owncloud/data/` on app-c to backup-c | Medium |
| 2 | Test OwnCloud file restore as part of future recovery drills | Low |