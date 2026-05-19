## Task 1

### Host inventories

1. What services run on each machine

- Management machine
  - cron
  - puppet
  - apache
  - nagios4
  - rsyslog
  - inotify
  - node-exporter
  - ufw

- Database machine
  - cron
  - mariadb
  - puppet
  - nagios-nrpe
  - rsyslog
  - node-exporter
  - ufw

- App machine
  - cron
  - puppet
  - nagios-nrpe
  - rsyslog
  - node-exporter
  - ufw

- Backup machine
  - cron
  - prometheus
  - puppet
  - nagios-nrpe
  - rsyslog
  - grafana
  - node-exporter
  - ufw

## Task 2

### Inventory table

| Host(s) | Service |  Data path | Why it matters? | Tag |
|-------|-----|------------|------------|------------|
| (all) | Puppet | `/etc/puppetlabs/` | Source of truth for config for all managed nodes | rsync-safe |
| (all) | Rsyslog | `/etc/rsyslog.d/` | Central logging rules | config-only |
| db-c,app-c,backup-c | NRPE | `/etc/nagios/nrpe.cfg` | Monitoring agent config | config-only |
| (all) | Node Exporter | `/etc/node_exporter/` | Metrics exporter config | config-only |
| (all) | UFW | `/etc/ufw/` | Firewall rules | config-only |
| (all) | Cron | `/etc/cron.d/`, `/var/spool/cron/crontabs/` | Scheduled tasks for all services| config-only |
| mgmt‑c | Nagios | `/etc/nagios4/` | Monitoring definitions, commands, contacts | rsync-safe |
| mgmt‑c | Apache | `/etc/apache2/` | Required for Nagios UI and mgmt web services | config-only |
| db‑c | MariaDB (config) | `/etc/mysql/` | DB tuning, auth, bind-address | rsync-safe |
| db‑c | MariaDB (data) | `/var/lib/mysql/` | Actual database content | needs-special-handling |
| backup‑c | Prometheus (config) | `/etc/prometheus/` | Scrape rules, alerting rules | config-only |
| backup‑c | Prometheus (TSDB) | `/var/lib/prometheus/` | Metrics history | tsdb-safe |
| backup‑c | Prometheus (Rule files) | `/usr/local/bin/prometheus/` | Config | tsdb-safe |
| backup‑c | Grafana (config) | `/etc/grafana/` | Datasources, dashboards, auth | rsync-safe |
| backup‑c | Grafana (data) | `/var/lib/grafana/` | Dashboard JSON, users, tokens | rsync-safe |


## Task 3

Created a backup user on backup machine 

<img width="799" height="23" alt="image" src="https://github.com/user-attachments/assets/6bca96c1-45e2-462e-9c00-50911d5fd21e" />


Then set it so theres a locked password for the user 

<img width="455" height="18" alt="image" src="https://github.com/user-attachments/assets/6c50b96b-b78c-41ed-8b7e-a5116c5fc570" />

Created the subdirectories

<img width="843" height="83" alt="image" src="https://github.com/user-attachments/assets/874f8d02-bf33-4b4d-99e9-cbb8b8830490" />



## Task 4

Generated backup SSH key on the management machine

<img width="628" height="798" alt="image" src="https://github.com/user-attachments/assets/eb616743-7116-4c28-9d2f-e0108943f414" />

Generated the remaining keys on the database and app machines

<img width="640" height="532" alt="image" src="https://github.com/user-attachments/assets/b08b2be7-6fb3-47ab-84e1-d0b22fe569b4" />

## Task 5

Copied the SSH keys from the app, database and management machines into the backup machine

<img width="640" height="742" alt="image" src="https://github.com/user-attachments/assets/1d9adb64-4a22-48f7-9b15-54673decfeeb" />

Viewed authorized keys on the backup machine 

<img width="640" height="169" alt="image" src="https://github.com/user-attachments/assets/4db27791-bf9b-49ef-8a5e-bf9bf038fefe" />

Created `authorized_keys` file on the backup user's home directory

<img width="640" height="85" alt="image" src="https://github.com/user-attachments/assets/917b3e80-c7fa-4b16-9155-bcf7418c3085" />

Copied the mgmt-c, app-c, db-c keys from the `group-c` user's home directory on to the backup user's home directory on the backup machine.

<img width="640" height="240" alt="image" src="https://github.com/user-attachments/assets/d64783a1-1a77-47f4-a53a-80ca0223ccfd" />

Changed permissions of the backup user's `.ssh` directory

<img width="640" height="64" alt="image" src="https://github.com/user-attachments/assets/c1550fb5-0c2a-4fb9-b79d-0962f5aaa3ee" />

Tested login from the backup@backup-c on the app machine:

<img width="640" height="64" alt="image" src="https://github.com/user-attachments/assets/8229f3de-d95f-453b-9a9a-2bbf69c7037a" />

Got prompted for a password all though earlier the backup user 

Formatted the keys in the backup user's `.ssh` directory to only allow access to the backup machine from just the other machines.

## Task 6

- Created a temp file on management server
- Tried to copy it to the backup but failed

<img width="640" height="103" alt="image" src="https://github.com/user-attachments/assets/c242ac52-8b27-42ee-b5b9-44b1f2887198" />

Removed old `root` key-pairs on the management, database and app machines

<img width="1121" height="620" alt="image" src="https://github.com/user-attachments/assets/26f70dd7-e08f-4e76-ba6b-caef03c87a50" />

Generated new SSH key pairs on the management, database and app machines

```bash
sudo ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519_backup -C "root@mgmt-c-backup" -N ""
```

- Copied new public keys into the `authorized_keys` file in the `backup` user's home directory
- Set permissions on the `.ssh` directory on the backup user's home directory

<img width="540" height="193" alt="image" src="https://github.com/user-attachments/assets/c5df14f1-44ce-4204-837e-02af16b8f061" />

Formatted new SSH keys

<img width="750" height="55" alt="image" src="https://github.com/user-attachments/assets/3efa8554-3fb1-4526-8d1f-b2732dddf4fa" />

Tried to `rsync` a file from the management machine onto the backup machine, but failed

<img width="596" height="41" alt="image" src="https://github.com/user-attachments/assets/9056ae7f-4f2b-4362-b577-72ca4eeff120" />

Created temporary password for `backups` user

<img width="283" height="58" alt="image" src="https://github.com/user-attachments/assets/402b395a-d4ad-458d-9531-21a9c6dbdb40" />

Generated SSH keys again using the `ssh-copy-id` command

<img width="601" height="675" alt="image" src="https://github.com/user-attachments/assets/0a9677be-dfd7-4c18-99ec-84e26f607b52" />

Verified keys showed up in the `/home/backup/.ssh/authorized_keys` file

Reverted keys to old format

Did a test `rsync` from the management machine and ran into a permissions problem with the `mgmt-c` directory on the backup user's home directory

<img width="597" height="194" alt="image" src="https://github.com/user-attachments/assets/80be0f2e-34ad-4642-95b2-8078c8d60a1e" />

Changed ownership of the `mgmt-c` directory to be owned by the `backup` user

<img width="487" height="132" alt="image" src="https://github.com/user-attachments/assets/9f6cbf37-8ba9-42d0-abc8-f477c730badb" />

Tested the `rsync` command again and file succesfully transferred

<img width="598" height="132" alt="image" src="https://github.com/user-attachments/assets/b2740809-647d-4f3b-8bfc-b343f6f3f0a1" />

Verified the file was received on the backup machine

<img width="435" height="76" alt="image" src="https://github.com/user-attachments/assets/5c2b11bc-8060-42c5-b34b-71308d94a4b0" />

Added to the `authorized_keys` file on the backup machine and added the `rsync` only keys

<img width="933" height="49" alt="image" src="https://github.com/user-attachments/assets/c1e9f82c-25f8-4231-8ecc-35cc4949c8a6" />

Modified the key entries to use the `--server flag`

<img width="933" height="49" alt="image" src="https://github.com/user-attachments/assets/6085e952-4707-45e0-9e67-8aee04b5846e" />

Successfully copied another test file from the management machine:

<img width="514" height="108" alt="image" src="https://github.com/user-attachments/assets/3d8336e4-3009-4880-86ca-795a2517f8e1" />

<img width="451" height="43" alt="image" src="https://github.com/user-attachments/assets/2cfcfae2-2fa7-4e24-b272-8eca8679852e" />

Tried copying a test file from the app machine but got a permissions error on the `/home/backup/app-c` subdirectory




## Task 7

On management machine, created the backup directory under `usr/local/lib/backup`

<img width="592" height="66" alt="image" src="https://github.com/user-attachments/assets/1f3997a1-fed1-46c6-8e3a-c68fe86c7621" />

Created the script file using : `sudo nano /usr/local/lib/backup/rsync-to-backup.sh`

Wrote the script 

<img width="805" height="896" alt="image" src="https://github.com/user-attachments/assets/5e8f7b64-ca24-4f83-b99a-487a2d332839" />

Set permissions so only root user can read, write and execute

<img width="889" height="87" alt="image" src="https://github.com/user-attachments/assets/d8d71e15-4353-4986-84f7-2b73d44b5c7f" />

Ran the script, and encountered an error

<img width="573" height="306" alt="image" src="https://github.com/user-attachments/assets/12c2cbbc-9eb4-47c6-9b3e-485025c5d602" />





## Task 8



## Task 9

## Task 10

## Task 11

## Task 12

## Task 13

## Task 14

## Task 15

## Task 16

## Task 17

## Task 18

