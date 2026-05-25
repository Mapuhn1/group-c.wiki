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
| (all) | Rsyslog | `/etc/rsyslog.d/`, `/usr/lib/nagios/plugins/` | Central logging rules | rsync-safe |
| (all) | UFW | `/etc/ufw/` | Firewall rules | config-only |
| (all) | Cron | `/etc/cron.d/`, `/var/spool/cron/crontabs/` | Scheduled tasks for all services| rsync-safe |
| (all) | Systemd | `/etc/systemd/system` | Systemd config files | rsync-safe |
| (all) | DNS | `/etc/resolv.conf` | DNS configuration files | rsync-safe |
| db-c,app-c,backup-c | Backup machine SSH keys | `/etc/nagios/nrpe.cfg` | Using SSH keys for backing up to backup machine| rsync-safe |
| mgmt‑c | Puppet | `/etc/puppetlabs/` | Source of truth for config for all managed nodes | rsync-safe |
| mgmt‑c | Puppet | `/opt/puppetlabs` | Puppet binaries | rsync-safe |
| mgmt‑c | Syslog | `/var/log/remote/` | Logs from remote machines | rsync-safe |
| db‑c | MariaDB (config) | `/etc/mysql/` | DB tuning, auth, bind-address | rsync-safe |
| db‑c | MariaDB (data) | `/var/lib/mysql/` | Actual database content | needs-special-handling |
| backup‑c | Prometheus (config) | `/usr/local/bin/prometheus/` | Scrape rules, alerting rules | rsync-safe |
| backup‑c | Prometheus (TSDB) | `/var/lib/prometheus/` | Metrics history | rsync-safe |
| backup‑c | Prometheus (Rule files) | `/usr/local/bin/prometheus/` | Config | rsync-safe |
| backup‑c | Grafana (config) | `/etc/grafana/` | Datasources, dashboards, auth | rsync-safe |
| backup‑c | Grafana (data) | `/var/lib/grafana/` | Dashboard JSON, users, tokens | rsync-safe |
| backup-c | Node Exporter | `/usr/local/bin/node_exporter` | Metrics exporter config | rsync-safe |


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

Modified authorized keys on backup to run from the dedicated host directories on the `backup` user's home directory

<img width="534" height="53" alt="image" src="https://github.com/user-attachments/assets/0a8886e3-3855-4013-89f9-baed7596f5b3" />

Copied another test file to the backup and verified it showed on the backup machine

<img width="533" height="129" alt="image" src="https://github.com/user-attachments/assets/23d69538-5bf6-4f28-baaf-998841b1a0a7" />

<img width="397" height="50" alt="image" src="https://github.com/user-attachments/assets/aa951868-d8d0-4c23-8265-1fbf4e31216b" />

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

Updated Link destination to be an absolute path, and updated sources

<img width="528" height="266" alt="image" src="https://github.com/user-attachments/assets/6934493a-c972-432c-9510-df809165020d" />

Removed the command restrictions

<img width="508" height="105" alt="image" src="https://github.com/user-attachments/assets/2b83f8c5-cfd8-4407-931c-e7f113b970c2" />

Tested the script again and the test file successfully copied to the backup machine.

<img width="533" height="108" alt="image" src="https://github.com/user-attachments/assets/357f59f2-ce31-4232-94e9-e70a4f4f4576" />

<img width="629" height="142" alt="image" src="https://github.com/user-attachments/assets/5aa6390c-cc37-42ed-9f84-d981a94ac3c9" />

<img width="580" height="36" alt="image" src="https://github.com/user-attachments/assets/3a745592-a94e-4087-a8de-38bc38e337b2" />

Tested the script manually and backed up the Puppet directories to the backup machine.

<img width="513" height="263" alt="image" src="https://github.com/user-attachments/assets/8fc6fcee-e627-42e0-acfc-9ad8a6320e37" />

Verified the Puppet directories showed up on the management folder on the backup machine.

<img width="523" height="47" alt="image" src="https://github.com/user-attachments/assets/df3b9fa3-a924-4f05-b9f8-ba0511c34555" />

Created the wrapper script directory on the database

<img width="529" height="99" alt="image" src="https://github.com/user-attachments/assets/917e95a1-04ba-47bd-a9e5-c7490c3f6122" />

Copied the wrapper script on the management machine over to the `group-c` home directory on the database machine.

<img width="529" height="248" alt="image" src="https://github.com/user-attachments/assets/3f25c855-4409-4ec0-9db0-ea50dc92dc4f" />

Moved the wrapper from the `group-c` home directory to the dedicated `/usr/local/lib/backup/` directory on the database machine

<img width="529" height="100" alt="image" src="https://github.com/user-attachments/assets/891b0b49-673e-40c6-b8ab-22dcb092bd1a" />

Changed the script to be executable

<img width="415" height="196" alt="image" src="https://github.com/user-attachments/assets/70e84c8f-c4b0-498c-87ee-07a590bb9793" />

Ran the backup script on the database machine

<img width="457" height="330" alt="image" src="https://github.com/user-attachments/assets/4b3904d5-45b5-4ad1-911b-d4b5b3d582a6" />

Verified the backup of the database config was successful

<img width="521" height="56" alt="image" src="https://github.com/user-attachments/assets/8de05202-dcd4-4902-9ca6-84236c793f00" />



## Task 8

Wrote an exclude list
 
<img width="703" height="218" alt="image" src="https://github.com/user-attachments/assets/fce33c34-3920-4c80-b8f3-2b06ec8f755d" />


## Task 9

Wrote the backup `mgmt` script with designated services listed in the inventory table and made it executable : `sudo chmod +x /usr/local/bin/backup-mgmt-c.sh`

<img width="668" height="430" alt="image" src="https://github.com/user-attachments/assets/414fb8a6-63df-43dd-85a3-76b1d7fd6f45" />


## Task 10

Created the database backup script

<img width="529" height="411" alt="image" src="https://github.com/user-attachments/assets/33b5a839-20ec-4e74-a951-597c53416777" />

Added the remaining `rsync-safe` backups to the database backup script ERB template 

<img width="593" height="554" alt="image" src="https://github.com/user-attachments/assets/9ad21e34-2a4c-4c4f-a96c-41f32eb8c99b" />

Created the app backup script ERB template for the app machine

<img width="451" height="195" alt="image" src="https://github.com/user-attachments/assets/ff083c93-6022-4cb7-99b4-fc51e6c2e816" />



## Task 11

Wrote the ERB template for the backup script for the backup machine.

<img width="437" height="236" alt="image" src="https://github.com/user-attachments/assets/24eed1cb-ed0a-4bdb-a9a2-4ca8edd18e5e" />


## Task 12

## Task 13

Created the module directory for the backups  

<img width="527" height="53" alt="image" src="https://github.com/user-attachments/assets/f0ce89e6-7de6-4f98-9cee-8f7827d92b8f" />

Copied the shared wrapper to the files folder on the `backup` module

<img width="525" height="64" alt="image" src="https://github.com/user-attachments/assets/f3e1935d-dd38-4f85-9ce3-71a05a5bc7aa" />

Initial draft of the `backup` module structure

<img width="363" height="140" alt="image" src="https://github.com/user-attachments/assets/0bfced30-58ff-4454-9b77-1d3485a1474c" />

## Task 14

Content for the `init.pp` manifest

<img width="467" height="172" alt="image" src="https://github.com/user-attachments/assets/7b09023d-2cab-4ae2-8146-0c9d6ea5acaa" />

## Task 15

Wrote the content for the `common.pp` manifest

<img width="490" height="485" alt="image" src="https://github.com/user-attachments/assets/c55c7d0f-0009-4d95-a05a-eba1a0262193" />

## Task 16

Wrote role-specific manifest for `mgmt-c`

<img width="490" height="485" alt="image" src="https://github.com/user-attachments/assets/531d3d6b-aa78-47d7-ad97-a727e12ec60c" />

Created role-specific manifest for `app-c`

<img width="407" height="287" alt="image" src="https://github.com/user-attachments/assets/edd07ea3-06df-4fef-bf8b-7c147ac556c8" />

Created role-specific manifest for `db-c`

<img width="407" height="287" alt="image" src="https://github.com/user-attachments/assets/60e77839-0ab3-4291-902e-6d398bdd3fdb" />

Created role-specific manifest for `backup-c`

<img width="407" height="287" alt="image" src="https://github.com/user-attachments/assets/9b69889f-4094-4c61-87b3-4a937fe00450" />



## Task 17

Added a `backup` class for the management node

<img width="365" height="155" alt="image" src="https://github.com/user-attachments/assets/f840ae0c-b47f-4bda-962a-edf6ac1c9307" />

## Task 18

Verified the the crontab entry for the backup script was present

<img width="539" height="89" alt="image" src="https://github.com/user-attachments/assets/ccfd07cc-f1b4-44a7-8b0a-beac97ccc5b2" />

Performed a force run of the backup script, and verified the most recent Puppet backup appeared on the designated `mgmt-c` directory on the backup machine.

<img width="889" height="789" alt="image" src="https://github.com/user-attachments/assets/69f25d11-6f26-4e4d-bedb-d302819f0103" />

Listed the Backup Puppet module structure using the `tree` command

<img width="368" height="219" alt="image" src="https://github.com/user-attachments/assets/c48dc7f1-5874-45ca-a887-44921425aadc" />

Ran the Puppet agent, and got the previous Prometheus related error Hazel encountered

<img width="590" height="328" alt="image" src="https://github.com/user-attachments/assets/436688a1-8486-4c17-b2e7-86609d1e95d1" />

Local version of the backup management script not the same as the ERB template

<img width="495" height="113" alt="image" src="https://github.com/user-attachments/assets/6d124015-e4da-448d-8371-6928f237d119" />

Commented out Prometheus class declarations in the main `site.pp`

<img width="554" height="464" alt="image" src="https://github.com/user-attachments/assets/0a8e8a7e-695b-4738-84fd-220d86352f83" />

The Prometheus related error disappeared and the backup management script contents changed on Management machine

<img width="676" height="324" alt="image" src="https://github.com/user-attachments/assets/aa88c565-583e-4543-9658-e59cc9340f67" />

Verified local script contents actually changed.

<img width="518" height="229" alt="image" src="https://github.com/user-attachments/assets/3084266b-1040-4930-957f-4db45ba8841f" />

<img width="463" height="51" alt="image" src="https://github.com/user-attachments/assets/72866abc-1eb0-4f95-b246-6e8649b6d4ff" />

Ran backup management script manually and successfully backed up to backup machine

<img width="910" height="669" alt="image" src="https://github.com/user-attachments/assets/0117904b-f9ca-4798-835a-2b008c07521d" />

Added the Backup class to the remaining nodes in the main `site.pp`

<img width="520" height="614" alt="image" src="https://github.com/user-attachments/assets/1b35a3ca-1ad8-4350-b5d2-0528ba4ec0db" />

Ran Puppet agent on the app machine, and verified the following files were created:
- Exclude list
- Rsync script for backing up to the backup machine
- Backup script for the app machine

<img width="577" height="160" alt="image" src="https://github.com/user-attachments/assets/4866fcb8-efd0-4d41-b646-dca3bda93865" />

Manually ran the script on the app machine

<img width="577" height="515" alt="image" src="https://github.com/user-attachments/assets/4d784572-dca2-4d1a-89b7-7863085f5145" />

Verified the backup directories showed up on the backup machine

<img width="298" height="40" alt="image" src="https://github.com/user-attachments/assets/af725556-0ae0-48ee-b633-581387d507f5" />

Verified backup destinations per host showed up on the backup machine

<img width="484" height="115" alt="image" src="https://github.com/user-attachments/assets/155e2f35-9b81-46d9-9dea-158ec6e97314" />

Present Issues:
- Some of the backed up directories, such as the `apache` directory on the database machine are empty as the Apache2 directory does not exist on the machine.

- When backing up the backup machine, I get prompted for a password for the backup user each time as the specified private key in the `rsync` backup script doesn't exist.



