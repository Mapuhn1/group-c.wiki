## Dry running backups

Make sure to dry run host backups on per host before actually backing up. For example backing up `app-c` from `backup-c`. 

```bash
sudo rsync -avz --dry-run --numeric-ids 
-e "ssh -i /root/.ssh/id_ed25519_backup"     
backup@backup-c:/home/backup/$(hostname)/<job>/<timestamp>/
\ <target_path>

```
> Replace <job> with specified job name for example `puppet`
> Replace <timestamp> with `current` or timestamp such as `2026-05-20_23-01-07`

## All machines

## mgmt-c

### Puppet `/etc/puppetlabs`

Puppet modules and environment config and Puppet `site.pp`

```bash
## Dry run the current backup
sudo rsync -avz --dry-run --numeric-ids 
-e "ssh -i /root/.ssh/id_ed25519_backup"     
backup@backup-c:/home/backup/$(hostname)/puppet-etc/current/
\ /etc/puppetlabs/code/

## Dry run from a specific timestamp
sudo rsync -avz --dry-run --numeric-ids 
-e "ssh -i /root/.ssh/id_ed25519_backup"     
backup@backup-c:/home/backup/$(hostname)/puppet-etc/2026-05-20_23-01-07/
\ /etc/puppetlabs/code/
```

## app-c

## db-c

## backup-c