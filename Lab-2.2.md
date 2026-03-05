# Lab 2.2

March 5 2026 10:30AM - 

## Samuel

## Section 1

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

## Section 2

Updated repositories for app and backup VMs

<img width="1170" height="790" alt="image" src="https://github.com/user-attachments/assets/030fec50-b190-4a42-9d30-802a472a77db" />

Added the Puppet repository, Puppet server and dependencies

<img width="538" height="330" alt="image" src="https://github.com/user-attachments/assets/abca636e-b9c2-4dce-a6dc-7c7196ee416e" />

Added Puppet binaries to **PATH**

<img width="466" height="35" alt="image" src="https://github.com/user-attachments/assets/5df01377-9eb9-46d0-adb4-c3aae7a95761" />

Added appropriate entries to Puppet server config file

<img width="687" height="367" alt="image" src="https://github.com/user-attachments/assets/c1bdc025-cb34-428d-84af-1880261bca56" />

Checked amount of free RAM on management VM

<img width="697" height="50" alt="image" src="https://github.com/user-attachments/assets/d8c6afb4-c016-4777-bc0e-31cd0482bf32" />


Added RAM arguments to the JVM (Java Virtual Machine)

<img width="531" height="91" alt="image" src="https://github.com/user-attachments/assets/e1eeb70c-ea92-4334-a633-65215707a607" />

Task 8: Created the initial Manifest file

<img width="641" height="200" alt="image" src="https://github.com/user-attachments/assets/8af2ee88-f8ce-434a-8d83-36a9c6ed72c7" />

Task 9: Started and Enabled the Puppet Server
<img width="967" height="440" alt="image" src="https://github.com/user-attachments/assets/62ece3ca-a325-49c4-a8e8-e0139cd3b6ef" />

Tested the local Puppet agent

<img width="565" height="147" alt="image" src="https://github.com/user-attachments/assets/9c1684d4-56f9-4473-9c40-c934de6437c5" />

Signed the agent certificate from the database server on the management server

<img width="967" height="242" alt="image" src="https://github.com/user-attachments/assets/bc5471eb-c992-4c72-a101-d2466ce1c7f6" />

## Section 4

Uninstalled `vim` from `db-c`

<img width="551" height="502" alt="image" src="https://github.com/user-attachments/assets/e98d0711-8d9a-43f7-a1a3-1816a292dffa" />

Added code block for inside the Puppet Manifest file on the management VM

<img width="377" height="91" alt="image" src="https://github.com/user-attachments/assets/7c72b6cd-e356-4a17-8d55-bf20c8650645" />

Reinstalled `vim` on the database VM by running the manifest file stored on the management VM.
Verified `vim` was installed

<img width="546" height="256" alt="image" src="https://github.com/user-attachments/assets/59f7de6a-52e8-4f21-8196-cc5fb909ff7a" />

Ran the agent a second time on the database VM, without removing `vim`

<img width="557" height="163" alt="image" src="https://github.com/user-attachments/assets/b69ccc62-f6d9-4287-8fe8-f078cf1ef9c7" />

**a)** Zero resources were changed when running the Puppet agent a second time, without uninstalling `vim`. This shows that idempotency in Puppet means no matter how many times a configuration is run, the system state remains the same with no unintended changes. Basically the Puppet manifest will only need to run and install `vim` only when it is uninstalled.

**b)** Removed `vim` from the database VM again, to then run the manifest to install `vim` again

<img width="557" height="533" alt="image" src="https://github.com/user-attachments/assets/2a220cc6-6dcb-4f47-8443-8876c55030b2" />


## Hazel

**Updated new management VM password**

<img width="276" height="98" alt="image" src="https://github.com/user-attachments/assets/4ffe0700-e703-4d46-85d3-e53674916fe8" />

Backup Server 

Verifying the ubuntu version => shows as `noble 24.04`

<img width="245" height="82" alt="image" src="https://github.com/user-attachments/assets/764ddd4a-1576-4733-bf4b-ecde392c7913" />

**Task2: Renamed the db server using the correct naming convention** 

<img width="622" height="209" alt="image" src="https://github.com/user-attachments/assets/cb67af6a-9b5b-4c12-9b8f-4e8650c22fa0" />

**Task3: Configuring /etc/hosts on DB server**

<img width="533" height="264" alt="image" src="https://github.com/user-attachments/assets/867e74dc-e28d-43fe-b546-5893348f9be2" />

**Configuring /etc/hosts on Management server**

<img width="426" height="255" alt="image" src="https://github.com/user-attachments/assets/b1b93063-04ac-4bdd-84b1-4d8538e0fc7e" />

**Pinging the other servers from management**

<img width="520" height="431" alt="image" src="https://github.com/user-attachments/assets/58dbc491-b0ab-4147-bf54-43b2406558c0" />

**Task4: Updated Management and Backup servers**

<img width="937" height="366" alt="image" src="https://github.com/user-attachments/assets/b6803685-aa2b-435b-b2eb-344f8d8341f7" />


**Testing bi-directional name resolution from DB server**

<img width="537" height="147" alt="image" src="https://github.com/user-attachments/assets/ca5b8b9c-f749-4c88-96a3-e43fe0fbc115" />

**Why Puppet uses FQDNs rather than short hostnames for its TLS certificates**
-
 
- The problems short names cause:


## Section3

**Task11: Installing Puppet Agent on the DB server**

Adding the Puppet 8 repository

<img width="911" height="191" alt="image" src="https://github.com/user-attachments/assets/5f90a29a-b842-4b02-862d-c05444ebc05c" />

<img width="520" height="122" alt="image" src="https://github.com/user-attachments/assets/4953f274-5aa2-46c0-b069-5d92a024f4b5" />

Updating 

<img width="714" height="343" alt="image" src="https://github.com/user-attachments/assets/861aac1f-bf90-44c8-a87d-e28848a7cfcc" />

Installing the agent package

<img width="867" height="783" alt="image" src="https://github.com/user-attachments/assets/5659dca7-f0b6-41f3-9337-46be1f71a77d" />

**Task12: Configuring the DB agent**

<img width="663" height="227" alt="image" src="https://github.com/user-attachments/assets/8f2342b3-d126-44d7-8fa7-2717df16266c" />


**Task 13: Triggering the DB agent and generating the certificate signing request**

Created symlink to be able to run puppet command instead of having to specify full binary path

<img width="535" height="18" alt="image" src="https://github.com/user-attachments/assets/0dffab6f-763f-4c92-be7e-3e14c946d325" />

 Output:

<img width="944" height="177" alt="image" src="https://github.com/user-attachments/assets/c8b01888-c172-4b2b-aa11-eb8f133ae732" />

**Task15: Verifying the Agent connects successfully**

<img width="958" height="226" alt="image" src="https://github.com/user-attachments/assets/620ef7e6-4c8a-4c2e-9a3c-baa4f3c9eeb1" />

Starting and enabling the agent daemon so it runs automatically every 30 min 

<img width="941" height="328" alt="image" src="https://github.com/user-attachments/assets/71ea7b8e-48a3-4aae-842b-0b9feb6f5fdd" />

**What happens between agent generating a private key and the first successful catalog application? what is the role of the Puppet CA?**
- TBD

**Task16: Connecting Remaining Agents**

Connected the App Agent

<img width="939" height="1027" alt="image" src="https://github.com/user-attachments/assets/a1e63959-2cad-4f5c-b7ac-30866e67f07e" />

Signing the certificate from the management agent for the App agent

<img width="520" height="40" alt="image" src="https://github.com/user-attachments/assets/f8a048e1-b5f2-489b-a923-f5f8a0560ec6" />


Re-running agent on App

<img width="941" height="229" alt="image" src="https://github.com/user-attachments/assets/d937ec3f-525c-4170-86f0-7bb0980455ee" />

**Installing Puppet Agent on the Backup**

<img width="948" height="1030" alt="image" src="https://github.com/user-attachments/assets/9bd42ec9-e50b-41e1-8297-4b22e6a07268" />

**Updating the Puppet Conf file for the Backup agent**

<img width="640" height="230" alt="image" src="https://github.com/user-attachments/assets/4e961a4b-0575-43d1-9c16-fac6deebd84b" />

**Trigger the First Agent Run and Generate the Certificate Signing Request on Backup**

<img width="943" height="114" alt="image" src="https://github.com/user-attachments/assets/1e1bb1b6-1c6f-40b8-8025-f0f2f999093b" />

**Signing the certificate request for backup on the management server**

<img width="940" height="106" alt="image" src="https://github.com/user-attachments/assets/1caae495-6f70-4002-aa2e-1be487c051a5" />

**Verifying all three agents are now signed and trusted**

<img width="941" height="157" alt="image" src="https://github.com/user-attachments/assets/b907307c-6857-458c-895d-a57eed7bf5cb" />































