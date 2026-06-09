Ever since our backups have been implemented, there has been a major problem regarding total disk space on the backup machine.
There were multiple times were I had to delete backups of the management machine whenever the backup machine's disk space was near full.

Today I discovered the main culprit of those backup problems. The remote log backups were the largest and bulkiest backups of the management machine.

Size of all the different management machine backups.

<img width="548" height="249" alt="image" src="https://github.com/user-attachments/assets/f5b949d5-18a7-4e85-be50-1935646b8d26" />

Size of all the management machine remote log backups.

<img width="657" height="117" alt="image" src="https://github.com/user-attachments/assets/47d429dc-afaa-43ea-b641-3037299a158a" />

Temporarily disabled the backup of the remote logs in the management backup script template:
`/etc/puppetlabs/code/modules/backup/templates/backup-mgmt-c.sh.erb`

<img width="836" height="191" alt="image" src="https://github.com/user-attachments/assets/1ebc7319-3dd9-4bac-aa4a-674bbe19a3e7" />

Applied the Puppet config to the management server

<img width="1014" height="302" alt="image" src="https://github.com/user-attachments/assets/ef411125-da10-447c-8e2c-c562037e7f39" />


