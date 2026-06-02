> [!NOTE]
> [Ticket 105](https://request.op-bit.nz/Ticket/Display.html?id=105)

## Design decisions

### Time Window: 5 Minutes

The plugin analyses failed SSH login attempts occurring within the previous 5 minutes.

Why 5 minutes?
Short enough to detect active brute-force attacks quickly.
Long enough to capture distributed attempts against multiple hosts.
Matches common security monitoring practices where authentication anomalies are evaluated over a rolling 5-minute period.

### Warning Threshold: 5 Failed Attempts

The WARNING state is triggered when a source IP generates 5 or more failed SSH login attempts within the 5-minute window.

Normal users rarely exceed more than 5 consecutive failures.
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
