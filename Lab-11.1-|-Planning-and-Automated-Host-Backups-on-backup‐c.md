## Host inventories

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

## Inventory table

| Host | Service |  Data path | Why it matters? | Tag |
|-------|-----|------------|------------|------------|
| (all) | Puppet | /etc/puppetlabs/ | Source of truth for config for all managed nodes | rsync-safe |
| (all) | Rsyslog | /etc/rsyslog.d/ | Central logging rules | config-only |
| (all) | NRPE | /etc/nagios/nrpe.cfg | Monitoring agent config | config-only |
| (all) | Node Exporter | /etc/node_exporter/ | Metrics exporter config | config-only |
| (all) | UFW | /etc/ufw/ | Firewall rules | config-only |
| mgmt‑c | Nagios | /etc/nagios4/ | Monitoring definitions, commands, contacts | rsync-safe |
| mgmt‑c | Apache | /etc/apache2/ | Required for Nagios UI and mgmt web services | config-only |
| mgmt‑c | Inotify monitor | /var/log/inotify/ | File‑change audit trail | log-rotate |
| db‑c | MariaDB (config) | /etc/mysql/ | DB tuning, auth, bind-address | needs-special-handling |
| db‑c | MariaDB (data) | /var/lib/mysql/ | Actual database content | needs-special-handling |
| backup‑c | Prometheus (config) | /etc/prometheus/ | Scrape rules, alerting rules | config-only |
| backup‑c | Prometheus (TSDB) | /var/lib/prometheus/ | Metrics history | tsdb-safe |
| backup‑c | Prometheus (Rule files) | /usr/local/bin/prometheus/ | Config | tsdb-safe |
| backup‑c | Grafana (config) | /etc/grafana/ | Datasources, dashboards, auth | rsync-safe |
| backup‑c | Grafana (data) | /var/lib/grafana/ | Dashboard JSON, users, tokens | rsync-safe |






## Task 1

## Task 2

## Task 3

## Task 4

## Task 5

## Task 6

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

