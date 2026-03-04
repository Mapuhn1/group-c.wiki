# Lab 2.2

March 5 2026 10:30AM - 

## Samuel

Downloaded the VM renaming script to the new management machine and changed the hostname via the script

used the command: 
```bash
curl -O https://raw.githubusercontent.com/Mapuhn1/group-c/main/Lab1.2/rename_vms.sh
```

<img width="1040" height="455" alt="image" src="https://github.com/user-attachments/assets/67706f00-7c64-428e-ac46-bab3b45cd96d" />

**SSHed** into the app and backup VMs

<img width="1166" height="676" alt="image" src="https://github.com/user-attachments/assets/e8655fb7-5b00-4d5a-a96f-998335b65522" />

Verified Ubuntu Versions on app and backup machines
<img width="1172" height="777" alt="image" src="https://github.com/user-attachments/assets/71491dcd-2606-49ff-b565-0b087a6aa958" />

Renamed the backup and app hostnames

<img width="1182" height="792" alt="image" src="https://github.com/user-attachments/assets/f5e46845-4b2f-470c-9b5d-33852aa19012" />

Local IP addresses for each VM

```
10.2.0.4 backup-c.oe2.org.nz backup-c
10.2.0.5 mgmt-c.oe2.org.nz mgmt-c
10.2.0.6 db-c.oe2.org.nz db-c
10.2.0.7 app-c.oe2.org.nz app-c
```

Renamed backup and app VMs to have old hostnames

<img width="1167" height="732" alt="image" src="https://github.com/user-attachments/assets/d1e55ac6-97a1-4e1c-a3a4-191f991fcf51" />

Edited host files for app and backup VMs

<img width="1177" height="352" alt="image" src="https://github.com/user-attachments/assets/dd979528-3800-43e3-beb0-d74718138415" />

Updated repositories for app and backup VMs

<img width="1170" height="790" alt="image" src="https://github.com/user-attachments/assets/030fec50-b190-4a42-9d30-802a472a77db" />

Added the Puppet repository, Puppet server and dependencies

<img width="538" height="330" alt="image" src="https://github.com/user-attachments/assets/abca636e-b9c2-4dce-a6dc-7c7196ee416e" />


## Hazel

**Updated new management VM password**

<img width="276" height="98" alt="image" src="https://github.com/user-attachments/assets/4ffe0700-e703-4d46-85d3-e53674916fe8" />
