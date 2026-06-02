> [!NOTE]
> [Ticket 105](https://request.op-bit.nz/Ticket/Display.html?id=105)

## Script implementation

Got ChatGPT to generate me the plugin script

<img width="1022" height="797" alt="image" src="https://github.com/user-attachments/assets/b7dff84a-9e09-4602-9390-9b731d42967b" />

Copied the script to the Puppet Nagios module's files directory at `/etc/puppetlabs/code/modules/nagios/files`

<img width="925" height="224" alt="image" src="https://github.com/user-attachments/assets/04862948-c844-457c-ae27-6a0ed1e707f3" />

Added the file, command and service blocks to the Nagios `config.pp`

<img width="651" height="380" alt="image" src="https://github.com/user-attachments/assets/eb6cb661-6fab-4991-b5ac-29114187f591" />

Ran the Puppet agent and verified the plugin script was in the Nagios plugin's directory: `/usr/lib/nagios/plugins`

<img width="980" height="483" alt="image" src="https://github.com/user-attachments/assets/1cdabfcd-6fcb-4957-bfc5-2918a751d7ca" />

### Manual test

Manually ran the script from the plugins directory

<img width="593" height="99" alt="image" src="https://github.com/user-attachments/assets/2cffcb45-419f-46a5-9175-0ec15052d325" />

### Nagios service check

<img width="1002" height="232" alt="image" src="https://github.com/user-attachments/assets/1870f180-0fbf-4569-824b-ebc9112cf2be" />

### Simulated SSH attack

- Used a basic for loop to generate 15 log entries regarding failed SSH logins to the app machine
- Ran the custom plugin and got no indication of any errors
- I am assuming the plugin is not parsing the app machine's log file properly.

<img width="993" height="172" alt="image" src="https://github.com/user-attachments/assets/c90326b4-f7f8-4b46-b485-26b9b7d5695c" />

- Verified the app machines `sshd.log` file contained the 15 generated log entries

<img width="993" height="252" alt="image" src="https://github.com/user-attachments/assets/980fbcc0-4cf6-44fe-a903-171c645f8cae" />

- Added debug statements within the log processing block

<img width="372" height="243" alt="image" src="https://github.com/user-attachments/assets/c3f5f980-0b11-42a8-9632-ce73a2553faa" />

- Generated 15 log entries again, and ran the plugin again but still got a false positive about no brute SSH attacks.

<img width="1007" height="87" alt="image" src="https://github.com/user-attachments/assets/3fd2b0b7-b80f-4212-964e-969a64474cca" />

- Discovered the date from each log entry in the app machine's `sshd.log` file wasn't being parsed correctly

<img width="541" height="250" alt="image" src="https://github.com/user-attachments/assets/80682e15-d80b-4886-a240-d390582d8ba7" />

- Had to parse the date in a slightly different format

<img width="541" height="160" alt="image" src="https://github.com/user-attachments/assets/1a270caf-b3e0-44a7-89aa-704400a24cfd" />

- Went an added that date parsing change into the plugin script

<img width="702" height="451" alt="image" src="https://github.com/user-attachments/assets/25ea116d-f421-4682-ac57-4d31d7fb86f3" />

### Log directory searching issues

- When running the command to list all files in the `/var/log/remote` directory named `sshd.log` I get warned the directory doesn't exist.

<img width="461" height="72" alt="image" src="https://github.com/user-attachments/assets/af7c1685-f33a-4259-9efb-f9537ec6fda1" />

### First genuine plugin message

- I got a plugin message indicating that 30 login attempts had been made to 1 host, in this case the app machine.

<img width="643" height="64" alt="image" src="https://github.com/user-attachments/assets/5dbf2445-b7ed-4c2c-a622-9164d94942f6" />

## Long script execution time

- The script took roughly 30 seconds just to execute because it was scanning all of the lines of the `sshd.log` files within the host sub-directories within the `/var/log/remote` directory

<img width="566" height="47" alt="image" src="https://github.com/user-attachments/assets/53a55bc1-d452-4ba5-a137-0634e108d3a6" />

Had to get the script to read the last 1000 lines of each SSH log file

<img width="566" height="47" alt="image" src="https://github.com/user-attachments/assets/60321b66-c57d-42d4-99c3-0c0a51f9ae1d" />

- Simulated 15 brute force attacks against the app machine again
- Ran the plugin and got a `CRITICAL` message

<img width="983" height="84" alt="image" src="https://github.com/user-attachments/assets/9139349d-2224-4f36-a427-96d1d50f267d" />

## Permissions issues with remote log directory

<img width="649" height="84" alt="image" src="https://github.com/user-attachments/assets/24634ad2-a123-484f-9ecd-8a87c58586fc" />

- Check was showing, but the Nagios user had trouble reading the remote logs directory: `/var/log/remote`

<img width="853" height="84" alt="image" src="https://github.com/user-attachments/assets/a44116d2-d2e3-457d-bb72-37f34ab2305e" />

- After a few permission tweaks, I finally got the Nagios user to be able to successfully read from the `app-c` remote log directory

<img width="995" height="213" alt="image" src="https://github.com/user-attachments/assets/a8fdb489-c208-4c97-9730-b888f0bfb241" />

Critical check message finally showed on the Nagios web UI

<img width="1109" height="229" alt="image" src="https://github.com/user-attachments/assets/d0abc017-2151-4743-a320-6c4b5abc61c6" />

## Slack message

- Received the brute force SSH login message via Slack

<img width="666" height="105" alt="image" src="https://github.com/user-attachments/assets/975066ab-b6bf-4436-8b7b-3219681435ea" />


## Design decisions

### Time Window: 5 Minutes

The plugin analyses failed SSH login attempts occurring within the previous 5 minutes.

Why 5 minutes?
Short enough to detect active brute-force attacks quickly.
Long enough to capture distributed attempts against multiple hosts.
Matches common security monitoring practices where authentication anomalies are evaluated over a rolling 5-minute period.

### Warning Threshold: 8 Failed Attempts

The WARNING state is triggered when a source IP generates 8 or more failed SSH login attempts within the 5-minute window.

Normal users rarely exceed more than 8 consecutive failures.
Eight failures suggest suspicious activity but may not yet represent a full attack.
Provides an early warning before the situation becomes critical.
Gives administrators time to investigate before escalation.

### Critical Threshold: 15 Failed Attempts

I have chosen this threshold as it meets the requirements for this ticket

## Aggregation method across hosts

All SSH login failures will be aggregated via the source IP address of each host, this essentially means each failure is treated as a single incident.

## Log parsing approach and assumptions

The remote logs will be parsed from the `/var/log/remote/<hostname>/sshd.log` log file on the management server by the custom plugin.

The plugin script will scan for log entries that indicate failed password attempts from certain users.

Field | Purpose
-- | --
Timestamp | Used to determine whether the event occurred within the configured monitoring window.
Source IP Address | Used to identify the origin of the failed login attempts and aggregate activity across hosts.
Hostname | Used to determine how many unique hosts were targeted by a single source IP.

## Deliverables: `ppt_services.cfg` and `ppt_commands.cfg`

<img width="650" height="228" alt="image" src="https://github.com/user-attachments/assets/2f3f1817-abfc-40ce-be11-158d2a909fb2" />

<img width="596" height="85" alt="image" src="https://github.com/user-attachments/assets/b50d38ff-dbf7-4d7f-8923-60ec4fd6e954" />

Link to plugin script:

https://github.com/Mapuhn1/group-c/blob/main/Puppet/modules/nagios/files/check_ssh_bruteforce.sh
