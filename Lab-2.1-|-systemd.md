## Samuel
Time Entry: 3rd March 2026, **8.48am** - **9:55am**

### Task 1: 
SSHed into Backup VM and ran the command `pstree -p`

<img width="532" height="518" alt="image" src="https://github.com/user-attachments/assets/4c862775-ba22-4ec8-a4e0-89ba24d3dd70" />

What is **PID** 1?

PID 1 is the first user-mode process loaded by the Linux Kernel, known as **init**

Three children services of `systemd`:
- `systemd-journal`
- `cron`
- `sshd`

Verifying `systemd` is PID 1

<img width="463" height="63" alt="image" src="https://github.com/user-attachments/assets/ff60aa60-6c53-43a7-af14-1dc55b19b220" />

### Task 2:

(a): Listed the number of service unit files installed on the backup machine and listed some of the service unit files using the `systemctl list-unit-files` command

<img width="715" height="255" alt="image" src="https://github.com/user-attachments/assets/1740a679-5522-4819-a490-bc7c4167c585" />

(b): Inspected the service unit file of `ssh.service`

<img width="502" height="497" alt="image" src="https://github.com/user-attachments/assets/e3f4fc6f-7b2d-402d-9779-6bb0b04eb90d" />

The `After=` directive ensures the current service starts after the listed units have run successfully

(c): 
* The `enabled` status means the unit is configured to start at boot time
* The `disabled` status means the unit is not configured to start at boot time
* The `static` status means the unit does not contain an `Install` section, meaning it cannot be enabled by `systemctl enable` or `disable`. Static services are typically meant to be dependencies of other units

### Task A: 
Wrote the script for the basic 'Hello World' service and name it `hello.sh`

Ran the script then killed it

<img width="717" height="146" alt="image" src="https://github.com/user-attachments/assets/582f6c77-baed-4948-933a-0fe157e9fa64" />

<img width="765" height="110" alt="image" src="https://github.com/user-attachments/assets/60e49548-c946-4c58-9ec6-48328e9d66d5" />

Pushed [`hello.sh`](https://github.com/Mapuhn1/group-c/blob/main/Lab2.1/hello.sh) to the folder for this lab on this repo

Registering, Starting and Inspecting `hello.service`

<img width="938" height="418" alt="image" src="https://github.com/user-attachments/assets/8e91ba2f-d628-4aff-8bea-1e0cac3ccc83" />

Time Entry: 3rd March 2026, **10:23am** - **12:17pm**
### Task B:

Created Monitoring script in the `/opt/diskmon` directory

<img width="683" height="125" alt="image" src="https://github.com/user-attachments/assets/6f9e27e1-86ff-4eea-93e5-2929a0671a10" />

Added the code to the `diskmon.sh` script:

<img width="772" height="397" alt="image" src="https://github.com/user-attachments/assets/8be913cc-77b6-42fe-837f-b2431baa1891" />

Ran the `bash -n` command to scan the script for syntax errors

<img width="657" height="147" alt="image" src="https://github.com/user-attachments/assets/c387170d-6e63-452f-a174-929dccf0dc59" />
 
Made the `diskmon` script executable and ran it

<img width="582" height="326" alt="image" src="https://github.com/user-attachments/assets/1d7857b4-29cc-4357-a113-d34f9155a0dc" />

Created dedicated system user for running the `diskmon` script

<img width="551" height="162" alt="image" src="https://github.com/user-attachments/assets/9303b4cf-6257-4f7e-b56b-8cc51043e66f" />

Added the `diskmon` env file

<img width="212" height="43" alt="image" src="https://github.com/user-attachments/assets/ec39e2b3-cc64-48af-8082-9bd55e4c43f7" />

Modified `.env` file permissions

<img width="395" height="41" alt="image" src="https://github.com/user-attachments/assets/5e7c3253-f81f-4aa4-ac42-cc65059fff32" />

Added contents to `diskmon.service` file

<img width="697" height="625" alt="image" src="https://github.com/user-attachments/assets/d55da249-b117-4290-b8dc-8d2ff4edd17d" />

Enabled, started and verified the `diskmon` service
Fixed typo of `dev/null` in the monitoring script and restarted the `diskmon` service

<img width="1091" height="743" alt="image" src="https://github.com/user-attachments/assets/2ee9a31a-b3cc-46be-8db4-e34157cc5022" />

Viewing logs of the `diskmon` service via `journalctl`

<img width="1108" height="253" alt="image" src="https://github.com/user-attachments/assets/5fdd62f2-747c-40f0-b1a2-3f3e8ed8851e" />

Output of `systemctl status diskmon.service`:

<img width="826" height="213" alt="image" src="https://github.com/user-attachments/assets/e2c6a721-e658-4dc4-a6ae-a6920627b291" />

Tested the restart policy

<img width="1087" height="516" alt="image" src="https://github.com/user-attachments/assets/214e7af3-7683-45a0-b363-b3a1ff0751e2" />

It took 10 seconds for the `diskmon` service to start

Having `Restart` set to `on-faliure` is ideal for occasional, non-fatal errors

While having `Restart` set to `always` is recommended more for critical services that run indefinitely, such as web servers, databases etc.

The purpose of `RestartSec` being set to 10 seconds, is to setup a 10-second delay between the time a service fails and the time a restart is attempted

--- 


## Hazel


## Task 1
listing processes on backup 

<img width="511" height="507" alt="image" src="https://github.com/user-attachments/assets/7fafb971-d702-4671-a6c4-d236281691a3" />
<img width="511" height="507" alt="image" src="https://github.com/user-attachments/assets/7fafb971-d702-4671-a6c4-d236281691a3" />

Three services direct to systemd:
- systemd-journal
- systemd-login
- systemd-network

Confirming systemd is PID1

<img width="330" height="62" alt="image" src="https://github.com/user-attachments/assets/17164d95-3f47-4c29-94ee-c6c3c2317ba2" />
<img width="330" height="62" alt="image" src="https://github.com/user-attachments/assets/17164d95-3f47-4c29-94ee-c6c3c2317ba2" />


##Task 2

Filtering unit files by service 

<img width="580" height="265" alt="image" src="https://github.com/user-attachments/assets/e42f5f5a-1909-486f-a628-72cf45e350c2" />
<img width="580" height="265" alt="image" src="https://github.com/user-attachments/assets/e42f5f5a-1909-486f-a628-72cf45e350c2" />

Listing type service units that are active 

<img width="773" height="240" alt="image" src="https://github.com/user-attachments/assets/7282b3ec-f525-4a18-92a6-1e36def8627d" />
<img width="773" height="240" alt="image" src="https://github.com/user-attachments/assets/7282b3ec-f525-4a18-92a6-1e36def8627d" />

Looking at the ssh.service file using `systemctl cat ssh.service`

<img width="348" height="352" alt="image" src="https://github.com/user-attachments/assets/8f53299d-f50e-4b00-a770-e96e0a074f07" />
<img width="348" height="352" alt="image" src="https://github.com/user-attachments/assets/8f53299d-f50e-4b00-a770-e96e0a074f07" />


(a). There are 73 service unit files installed on my server
(b). the *After=* directive starts after the listed units are active 

<img width="252" height="19" alt="image" src="https://github.com/user-attachments/assets/d6a498c6-8626-49a3-a721-3eaac1dab8e3" />
<img width="252" height="19" alt="image" src="https://github.com/user-attachments/assets/d6a498c6-8626-49a3-a721-3eaac1dab8e3" />

 SSH depends on the target and service units

(c). The difference between enables, disables and static in the unit file is that :


## Task 4
Wrote up unit file `hello.service` 

<img width="498" height="245" alt="image" src="https://github.com/user-attachments/assets/3ba846e4-39a5-40e5-9ed4-8715af9e9080" />
 
And SCP'd it 


<img width="560" height="75" alt="image" src="https://github.com/user-attachments/assets/50944f8f-726d-4bfa-a2c7-ecf57b496a34" />

## Task D: Mastering journalctl

1. Showing all logs from diskmon since it started using the `sudo journalctl--since "1 hour ago"-p err--no-pager | wc-l` command : 

<img width="1440" height="883" alt="image" src="https://github.com/user-attachments/assets/41e22905-7ce7-4c78-a2c4-d6aebf3382c2" />


2. Warning entries from any service in the last boot using the  `sudo journalctl -b -p warning -e` 
 
<img width="958" height="543" alt="image" src="https://github.com/user-attachments/assets/9faaccd9-cd89-4634-8945-37f3780ade98" />


3.Counting how many error-level entries occurred in the last hour

<img width="1016" height="68" alt="image" src="https://github.com/user-attachments/assets/8536607b-cd76-464c-8038-23d2aa0abec4" />


4. Showing kernel messages from the current boot using `sudo journalctl -b -k -e`

<img width="1896" height="1091" alt="image" src="https://github.com/user-attachments/assets/9d0a75ca-b78b-4db8-b075-b5ab2c166fa2" />


5. Viewing journal entries in JSON format for a single diskmon entry using `sudo journalctl -u diskmon.service -n 1 -o json-pretty`

<img width="1632" height="644" alt="image" src="https://github.com/user-attachments/assets/bb02b7df-1a3a-432e-bd0e-5b90847cccc1" />


6. Showing all boots recorded in the journal

<img width="1026" height="90" alt="image" src="https://github.com/user-attachments/assets/e26fde1f-91ff-437b-8d44-2bd47a0c7ca7" />


7. Checking how much disk space the journal is using `sudo journalctl --disk-usage`

<img width="692" height="46" alt="image" src="https://github.com/user-attachments/assets/c8a116f4-bfb8-499e-950c-25c899c2a6cf" />

## Task D Questions

(a) How many error-level entries occurred in the last hour on your server? What services generated them?
- There were no error level entries in the last hour, so no services generated errors

(b) Examine the JSON output for one diskmon entry. List five metadata fields besides the message text that the journal captures automatically.
- _GID
- _SYSTEMD_CGROUP
- _HOSTNAME
- _SYSTEMD_UNIT
- _MACHINE_ID
- __MONOTONIC_TIMESTAMP

(c) How many boots does your server’s journal have recorded? How much disk space is the journal using?
- The server journal has 2 boots recorded `sudo journalctl --list-boots | wc -l`

## Lab Teardown

**Step 1:** Stopping the running service first, then disabling it so it cannot restart at the next boot using `sudo systemctl disable --now diskmon.service`

<img width="789" height="39" alt="image" src="https://github.com/user-attachments/assets/037530d2-ae3f-430f-9cf0-70e672d7c114" />

Verifying its dead `sudo systemctl status diskmon.service``

<img width="1457" height="326" alt="image" src="https://github.com/user-attachments/assets/5edff8ac-3a44-4848-b90b-e3a038e2f9df" />

**Step2: Removed the unit files and reloaded systemd** 

`sudo rm -f /etc/systemd/system/diskmon.service`
`sudo rm -f /etc/systemd/system/hello.service`
 
then 

`sudo systemctl daemon-reload`
`sudo systemctl reset-failed`

<img width="821" height="128" alt="image" src="https://github.com/user-attachments/assets/12ba8602-5d6f-446c-9b8f-5b47e0a1c022" />

**Step 3 — Removing the boot symlinks**
`ls /etc/systemd/system/multi-user.target.wants/ | grep -E "diskmon|hello"` -  no output as expcted

**Step 4 — Removing scripts, directories, and config files**

<img width="498" height="76" alt="image" src="https://github.com/user-attachments/assets/af87cd47-4b67-4505-b2aa-8c2c65f2571f" />

<img width="518" height="67" alt="image" src="https://github.com/user-attachments/assets/98b93227-c175-42e8-bc70-1e95e9da7463" />


**Step 5 - Removing the service user**

<img width="695" height="139" alt="image" src="https://github.com/user-attachments/assets/95353951-b0e5-4ac0-9748-ed9ac5cc97d6" />

**Step 6 - Final verification**

<img width="1035" height="109" alt="image" src="https://github.com/user-attachments/assets/6f874ad6-0d63-44ca-8d21-1485f777ee1e" />



 












