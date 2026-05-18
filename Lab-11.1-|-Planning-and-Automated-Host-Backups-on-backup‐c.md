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
| (all) | Puppet | /etc/puppetlabs/ | Source of truth for config for all managed nodes | rsync-safe |
| (all) | Rsyslog | /etc/rsyslog.d/ | Central logging rules | config-only |
| db-c,app-c,backup-c | NRPE | /etc/nagios/nrpe.cfg | Monitoring agent config | config-only |
| (all) | Node Exporter | /etc/node_exporter/ | Metrics exporter config | config-only |
| (all) | UFW | /etc/ufw/ | Firewall rules | config-only |
| mgmt‑c | Nagios | /etc/nagios4/ | Monitoring definitions, commands, contacts | rsync-safe |
| mgmt‑c | Apache | /etc/apache2/ | Required for Nagios UI and mgmt web services | config-only |
| db‑c | MariaDB (config) | /etc/mysql/ | DB tuning, auth, bind-address | needs-special-handling |
| db‑c | MariaDB (data) | /var/lib/mysql/ | Actual database content | needs-special-handling |
| backup‑c | Prometheus (config) | /etc/prometheus/ | Scrape rules, alerting rules | config-only |
| backup‑c | Prometheus (TSDB) | /var/lib/prometheus/ | Metrics history | tsdb-safe |
| backup‑c | Prometheus (Rule files) | /usr/local/bin/prometheus/ | Config | tsdb-safe |
| backup‑c | Grafana (config) | /etc/grafana/ | Datasources, dashboards, auth | rsync-safe |
| backup‑c | Grafana (data) | /var/lib/grafana/ | Dashboard JSON, users, tokens | rsync-safe |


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


## Task 7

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

