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


## Deliverables

- check_ssh_bruteforce.sh
- Nagios config snippets (commands.cfg, services.cfg)
- 1-page design note (logic + thresholds + assumptions)

Evidence:
CLI execution output
Nagios WARNING/CRITICAL screenshots

Slack alert (triggered via Nagios)

Proof of cooldown / no false positive
