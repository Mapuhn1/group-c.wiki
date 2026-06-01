> [!NOTE]
> [Ticket 105](https://request.op-bit.nz/Ticket/Display.html?id=105)

## Design decisions

### Time Window: 5 Minutes

The plugin analyses failed SSH login attempts occurring within the previous 5 minutes.

Why 5 minutes?
Short enough to detect active brute-force attacks quickly.
Long enough to capture distributed attempts against multiple hosts.
Matches common security monitoring practices where authentication anomalies are evaluated over a rolling 5-minute period.

### Warning Threshold: 8 Failed Attempts

The WARNING state is triggered when a source IP generates 8 or more failed SSH login attempts within the 5-minute window.

Why 8?
Normal users rarely exceed 3–5 consecutive failures.
Eight failures suggest suspicious activity but may not yet represent a full attack.
Provides an early warning before the situation becomes critical.
Gives administrators time to investigate before escalation.