## Host inventories

1. What services run on each machine

- Management machine
  - cron
  - puppet
  - apache
  - nagios4
  - rsyslog
  - inotify

- Database machine
  - cron
  - mariadb
  - puppet
  - nagios-nrpe
  - rsyslog

- App machine
  - cron
  - puppet
  - nagios-nrpe
  - rsyslog

- Backup machine
  - cron
  - prometheus
  - puppet
  - nagios-nrpe
  - rsyslog

## Inventory table

| Host | Service |  Data path | Why it matters? | Tag |
|-------|-----|------------|------------|
| mgmt-c | Puppet | /etc/puppetlabs/ | Source of truth for config for the managed machines    | [rsync-safe]  |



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

