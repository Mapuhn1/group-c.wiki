## Dry running backups

## 🧪 1. Dry‑Run a Restore (No Files Written)
Dry‑runs let you preview what would be restored without modifying anything.

## 1.1 Dry‑run the current snapshot
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/<job>/current/ \
  <target_path>/
```
## 1.2 Dry‑run a specific timestamp
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/<job>/<timestamp>/ \
  <target_path>/
```

Replace:

job → e.g., puppet-etc, cron, mariadb-config

timestamp → e.g., 2026-05-20_23-01-07

target_path → where you want the restore to go (e.g., /etc/puppetlabs/code/)

# 📦 2. Performing an Actual Restore (Writes Files)
Once the dry‑run output looks correct, remove --dry-run:

```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/<job>/<timestamp>/ \
  <target_path>/
## This will restore the backup snapshot into the target directory.
```

# 🖥️ 3. Host‑Specific Examples
Below are examples for each machine, using real paths from your environment.

## mgmt‑c
Puppet /etc/puppetlabs
Dry‑run current snapshot
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/puppet-etc/current/ \
  /etc/puppetlabs/
```

Dry‑run specific timestamp
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/puppet-etc/2026-05-20_23-01-07/ \
  /etc/puppetlabs/
```

Actual restore
```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/puppet-etc/current/ \
  /etc/puppetlabs/
```

## app‑c
Example: restoring /etc/cron.d

Dry‑run

```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/cron/current/ \
  /etc/cron.d/
```
Actual restore

```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/cron/current/ \
  /etc/cron.d/
```

## db‑c
Example: restoring MariaDB config /etc/mysql/

Dry‑run
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/mariadb-config/current/ \
  /etc/mysql/
```

Actual restore
```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/mariadb-config/current/ \
  /etc/mysql/
```
## backup‑c
Example: restoring Prometheus config

Dry‑run
```bash
sudo rsync -avz --dry-run --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/prometheus-config/current/ \
  /usr/local/bin/prometheus/
```
Actual restore

```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/$(hostname)/prometheus-config/current/ \
  /usr/local/bin/prometheus/
```

## Restore drill: 27/05/2026

- Performed a backup of the `/etc/hosts` file which created a temporary directory `/tmp/hosts`

<img width="383" height="99" alt="image" src="https://github.com/user-attachments/assets/bc355164-9b22-412d-9a37-5b0a1b505be0" />

- Verified the contents of the temp hosts file

<img width="373" height="189" alt="image" src="https://github.com/user-attachments/assets/5cbc5dc9-722b-4646-8721-5c9fd1ab5373" />

- Copied the contents of the temp hosts file to the actual hosts file and printed its contents

<img width="360" height="173" alt="image" src="https://github.com/user-attachments/assets/db4ba3c7-67b9-4bd4-af14-46318a7dd54b" />





