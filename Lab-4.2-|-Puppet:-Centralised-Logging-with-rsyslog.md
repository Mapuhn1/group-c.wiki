> [!NOTE]
[Ticket 40](https://request.op-bit.nz/Ticket/Display.html?id=40)

## Task 1

- Verified Puppet server is healthy and running
- Verified `rsyslog` is already installed and running
- Created the module directory tree for `rsyslog`
- Printed and verified the directory structure
- Verified `rsyslog` wasn't listening on any ports using the `ss` command

<img width="647" height="511" alt="image" src="https://github.com/user-attachments/assets/328fcbde-a492-4845-9516-ad6da5f388bd" />

## Task 2

- Created the `init.pp` for the 'logging' module with command:
`sudo nano $MODPATH/logging/manifests/init.pp`

<img width="646" height="221" alt="image" src="https://github.com/user-attachments/assets/6430a6b0-e81c-4a82-83d7-702ba1fb0311" />

## Task 3

- Created `config.pp` with:
`sudo nano $MODPATH/logging/manifests/config.pp`

<img width="642" height="472" alt="image" src="https://github.com/user-attachments/assets/62ec2441-12f7-4e08-a612-fe1585d30af7" />

> NOTE:

Changed to correct hostname: `mgmt-c`

<img width="650" height="156" alt="image" src="https://github.com/user-attachments/assets/1fa332a0-9261-4b93-afdb-99ccaf198329" />


## Task 4

- Created `service.pp` file with:
`sudo nano $MODPATH/logging/manifests/service.pp`

<img width="643" height="177" alt="image" src="https://github.com/user-attachments/assets/4a374a40-9036-4fb3-b8d6-0ac644ee7ae6" />

## Task 5

Wrote the rsyslog ERB template

<img width="958" height="556" alt="image" src="https://github.com/user-attachments/assets/fa7f803f-1121-4e69-a6b7-91433ff81378" />

--- 

Reflection Questions 

1. The lines that I think will appear in the `90-puppet-managed-conf` on management machine but not database machine are : 

- The incoming logs from the database client whereas the database machine would only be sending the logs so it wouldn't see any reflection of the logs being forwarded

2. The `target` line in the client block resolves to the hostname of the management server: `mgmt-c`. The hostname is resolvable without using DNS as `/etc/hosts` contains the IP address mapped to the hostname.

3. TCP is preferred over UDP for log forwarding in a monitoring context as it ensures every log message arrives correctly, while UDP drops all messages when the server is unavailable.


## Task 6

Added the logging class to the common class

<img width="963" height="563" alt="image" src="https://github.com/user-attachments/assets/83a5cd41-e0bf-47f9-a11c-e1c438e8aa90" />


## Task 7

Applied logging module to management server

<img width="941" height="427" alt="image" src="https://github.com/user-attachments/assets/95aa0634-70e5-4f66-9a0d-ce39349d5568" />

Verifying that the `syslog` is listening on management

<img width="926" height="127" alt="image" src="https://github.com/user-attachments/assets/b71b4330-c706-44d1-a291-5cb553b96122" />
 
Verified the log directory was created

<img width="547" height="101" alt="image" src="https://github.com/user-attachments/assets/00b7b751-5882-4579-9d4f-15099e3de3bf" />


Ran the agent on the database machine

<img width="927" height="547" alt="image" src="https://github.com/user-attachments/assets/5789e3f9-cf6e-4895-9f6e-75e70ac3a983" />

Ran the agent on the app machine

<img width="931" height="423" alt="image" src="https://github.com/user-attachments/assets/912ff784-ebbf-47fa-bc23-55246fb072fe" />


Ran the agent on the backup machine

<img width="928" height="539" alt="image" src="https://github.com/user-attachments/assets/2c22a493-ae31-4940-a799-6efca14aa9da" />



## Task 8

Generated test log message on backup client

<img width="905" height="39" alt="image" src="https://github.com/user-attachments/assets/2be646d6-c233-4599-a9c8-9b9d3571e7ea" />

Checking arrival of log messages on management server

<img width="929" height="79" alt="image" src="https://github.com/user-attachments/assets/3415b6ab-f496-4398-aae3-b3c114a9bd54" />

Witched the remote log directory for new files

<img width="924" height="517" alt="image" src="https://github.com/user-attachments/assets/79d282d6-ce95-464c-9cca-71e6f1b28fc9" />

Watching logs from the database on management machine 

<img width="1879" height="539" alt="image" src="https://github.com/user-attachments/assets/8fbab10f-125f-4455-9f29-935314756d45" />

Filtered for logs from database machine

<img width="663" height="308" alt="image" src="https://github.com/user-attachments/assets/fe53b89c-911c-41b8-9c5d-93468bcbe7c1" />

Checking program logs folders from each host

<img width="483" height="68" alt="image" src="https://github.com/user-attachments/assets/1854a76e-0a6d-426a-9675-72ec51e0a438" />

Viewed database log files 

<img width="836" height="126" alt="image" src="https://github.com/user-attachments/assets/b53bb19b-f072-434a-adae-3598f901fbac" />

Reflection Questions:

1. The timestamp produced from the Puppet lab log file on the database machine matched the time the log was generated

2. There are 18 separate log files that exist on the remote database machine

<img width="727" height="440" alt="image" src="https://github.com/user-attachments/assets/47f2e1b7-79f5-4c14-ac37-579440e71a78" />

What this tells me about how `rsyslog` organizes incoming messages, is that they are organized based on what source they come from, as well as the type of log message too.

3. Ran a test log on the app machine
<img width="705" height="61" alt="image" src="https://github.com/user-attachments/assets/9bfb395d-bc22-4554-ae70-2d7dc2251eea" />

Verified the log showed up on the remote `app-c` folder on the management machine
<img width="734" height="69" alt="image" src="https://github.com/user-attachments/assets/56e2594e-4343-48b4-b8f4-5d52059e0c71" />

Verified test log message from the app machine was present in the `/var/log/syslog` file on the management machine

<img width="390" height="38" alt="image" src="https://github.com/user-attachments/assets/033b49df-47ac-45da-8c8e-1ac565cd1f1f" />

<img width="743" height="70" alt="image" src="https://github.com/user-attachments/assets/b11e72f1-052a-48c0-b91f-55b100bb94b2" />

The messages from the app machine also appear in the `/var/log/syslog` file because it is the central location for logging events on the management machine.


## Task 9

Viewed the full directory tree of remote logs

<img width="522" height="537" alt="image" src="https://github.com/user-attachments/assets/0bd1a0cf-3efc-4390-9294-ebd997ca2d6c" />


Viewed logs of database machine 

<img width="930" height="539" alt="image" src="https://github.com/user-attachments/assets/5d1cdbe6-7c5c-4508-ada7-f81803f174fc" />

Checking for logged errors but none found 

<img width="874" height="51" alt="image" src="https://github.com/user-attachments/assets/92424ed1-2f50-49a4-88fe-eedb0ef4a065" />

Showing log entries from all hosts

<img width="921" height="534" alt="image" src="https://github.com/user-attachments/assets/66a6c207-b443-4916-bbf6-f4ab4e45aa0d" />

---

Reflection Questions:

1. 
<img width="729" height="220" alt="image" src="https://github.com/user-attachments/assets/d1b6827a-ba25-4837-86cc-97a92129db83" />
The `rsyslog` program generates these log messages, which represent different user sessions taking place on remote machines such as the database and the app VMs

2. 
Generated a manual Puppet agent run on the database machine, and viewed the contents of the Puppet agent log file on the remote database machine folder on the management machine

<img width="749" height="976" alt="image" src="https://github.com/user-attachments/assets/c686bd43-571f-4edf-a59f-59764b1f6f33" />

3. Generated test SSH log messages on the database machine, and verified they appear on the management machine

<img width="754" height="578" alt="image" src="https://github.com/user-attachments/assets/8c16cdf6-e1d3-48b0-99ef-a4537663c3f6" />

---

Verifying forwarding from the database to the management machine is broken 

<img width="1901" height="556" alt="image" src="https://github.com/user-attachments/assets/cf74f364-6ccf-452d-8f4a-f42de8e2ae59" />

Ran the agent on database machine/client

<img width="929" height="550" alt="image" src="https://github.com/user-attachments/assets/e5ecd746-caef-46fb-972e-bd78ebb29731" />


Verified forwarding was restored 

<img width="922" height="114" alt="image" src="https://github.com/user-attachments/assets/37b9a779-832f-493a-b4f5-7337ca2f4e35" />

---

Reflection Questions:

1. Puppet detected that the `/etc/rsyslog.d/90-puppet-managed.conf` was deleted. After running the agent, the file was recreated and restarted rsyslog

2. Without Puppet, you would only discover it if you manually checked it or noticed that there weren't any logs. With Puppet after detecting that the forwarding config was deleted, it would recreate it and restart rsyslog.

3. With centralised logging, you can **grep** across all hosts `/var/log/remote/` on the management server

---


