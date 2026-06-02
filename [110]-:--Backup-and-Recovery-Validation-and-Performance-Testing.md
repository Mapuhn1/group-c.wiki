## Host Config Drill

Service: Host configuration backup of mgmt‑c  
Backup type: rsync snapshot of /etc  
Restore target: `/var/tmp/restore-test/` on mgmt‑c
Backup source: `backup-c:/home/backup/mgmt-c/hosts/current/hosts`

Pre-conditions

T0 - Tue Jun  2 11:02:27 UTC 2026

Checked latest backup timestamp

<img width="612" height="71" alt="image" src="https://github.com/user-attachments/assets/03665931-a5e9-4381-9d86-db74a04fe911" />

RPO = June 2 11:02 -  May 26 18:37

Verified the service state and everything was normal

<img width="727" height="362" alt="image" src="https://github.com/user-attachments/assets/3007b7be-0879-40d1-a8d3-873d8dce2b60" />

## Injecting failure

T_break : Timestamp - Tue Jun  2 11:18:44 UTC 2026

Injected a failure in a reversible way 

<img width="594" height="116" alt="image" src="https://github.com/user-attachments/assets/861e63eb-8e6e-44f0-b853-929f193d3943" />

Detection evidence: Ran the agent and confirmed it was broken 
T_detect : Tue Jun  2 11:21:56 UTC 2026


<img width="926" height="223" alt="image" src="https://github.com/user-attachments/assets/b7d16de6-b8ee-42ff-bc4f-b0b886ca774b" />

Detect lag = T_detect - T_break

## Restoring the hosts 

T_start : Tue Jun  2 11:24:39 UTC 2026

Made sure I had a `restore-test` directory 

<img width="535" height="95" alt="image" src="https://github.com/user-attachments/assets/f53cae1a-a5b0-4da1-875c-49c3c27631a6" />

Restoring from backup using the following command 

```bash

sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/mgmt-c/hosts/current/hosts \
  /var/tmp/restore-test/
```
Time: Tue Jun  2 11:27:06 UTC 2026

<img width="775" height="204" alt="image" src="https://github.com/user-attachments/assets/c0145b69-6647-4cb3-8aaf-adde802f1475" />

verified it had been restored 

<img width="800" height="40" alt="image" src="https://github.com/user-attachments/assets/72fbccce-cf5a-4253-9924-a60c2e340eeb" />

Copied restored file back into place using 
```bash
sudo cp /var/tmp/restore-test/hosts /etc/hosts
```

Verified the agent was healthy 

<img width="927" height="434" alt="image" src="https://github.com/user-attachments/assets/16ae5d63-5ce6-453a-aa1c-dd35a6e6dbd9" />

T_done = Tue Jun  2 11:29:40 UTC 2026

Cleanup the drill 

<img width="792" height="62" alt="image" src="https://github.com/user-attachments/assets/db5a4cb4-57fc-441f-97d8-cce8f828ecdf" />

## MariaDB drill

Service: MariaDB logical backup (all-databases SQL dump)
Source system: db-c  
Backup location:  `backup-c:/home/backup/db-c/mariadb-data/current/all-databases_<timestamp>.sql` 
Restore target:  A clean MariaDB instance on backup‑c  
Backup method: mysqldump (logical dump)

Pre-Conditions 

T0 = Tue Jun  2 11:39:26 UTC 2026

Checked the latest backup timestamp which is `-rw-r--r--  1 backup backup 2.5M Jun  2 06:00 all-databases_2026-06-02_06-00-12.sql`

<img width="844" height="285" alt="image" src="https://github.com/user-attachments/assets/f1584b78-af80-4d70-b117-ac27d232fbbd" />

Time : Tue Jun  2 11:41:35 UTC 2026

RPO => 11:39 - 06:00 = 5hrs 39 min

Verified MariaDB is running 
mysql -e "SELECT 1;"

Had to install MariaDB client 

`sudo apt install mariadb-server`

<img width="528" height="202" alt="image" src="https://github.com/user-attachments/assets/8bf6f699-b01a-4300-8210-67817854b2c6" />

Swtiched to root user and tested that MariaDb was working using `mysql -e "SELECT 1;`

<img width="380" height="150" alt="image" src="https://github.com/user-attachments/assets/6c6eec1a-f74a-498f-b6a0-85dca2cd58e8" />

Ensured MariaDB was active and running 

<img width="550" height="105" alt="image" src="https://github.com/user-attachments/assets/b0cfe2da-84de-4b6f-8dcf-656e6c0a3f78" />

Failure Injection evidence: verified the database was empty 

- All user databases are gone
- Only system databases remain
- MariaDB is running but empty

<img width="448" height="219" alt="image" src="https://github.com/user-attachments/assets/6c6b4bd4-9a8a-470a-9e1d-33ddd5ad75b6" />

T_break = Tue Jun  2 12:03:15 UTC 2026

T_detect = Tue Jun  2 12:05:32 UTC 2026

Detect lag = T_detect - T_break


## Recovery

T_start = Tue Jun  2 12:06:55 UTC 2026

Loaclly copied the sql dump 

<img width="924" height="97" alt="image" src="https://github.com/user-attachments/assets/f9c2a120-299a-466b-8926-b0938800a07f" />


Importing the dump Tue Jun  2 12:09:10 UTC 2026
using 

```bash
mysql < /tmp/all-databases_2026-06-02_06-00-12.sql
```

Verified restore 

<img width="451" height="202" alt="image" src="https://github.com/user-attachments/assets/97ee29cc-b401-4922-8a81-d547945b1e3a" />

Also verified the database responds normally 

<img width="370" height="115" alt="image" src="https://github.com/user-attachments/assets/46d5e1b6-37f3-400b-ac85-6cf33cbdec0b" />

Confirmed the owncloud data was correctly restored

<img width="613" height="509" alt="image" src="https://github.com/user-attachments/assets/1b0a1f2b-1f59-4a87-bde1-7a040da16f7a" />



T_done = Tue Jun  2 12:10:26 UTC 2026

RTO = T_done - T_start

## Metrics Table

> Update Drills 2 & 3 and MTTR once complete. Adjust target RPO/RTO to match your lab 11.1 plan if different.

| Service | Target RPO | Measured RPO | RPO Pass/Fail | Target RTO| D1 RTO | D2 RTO | D3 RTO | MTTR | RTO Pass/Fail|
|---|---|---|---|---|---|---|--- |---|---|
| Host config (mgmt-c) | 7 days | ~6 d 16 h 25 min | ✅ PASS | 15 min | 5 min 1 sec | | | pending | pending |
| MariaDB (db-c) | 24 hrs | 5 hrs 39 min | ✅ PASS | 15 min | 3 min 31 sec | | | pending | pending |

---

## Expected vs Actual

**Host config:** RPO target was met — the ~6 d 16 h snapshot age fell within the 7-day window, though only just. Recovery was straightforward: rsync over SSH, stage to `/var/tmp/restore-test/`, copy into place, Nagios green in 5 minutes. The main gap was that the backup hadn't refreshed since May 26, putting it close to the RPO ceiling. A few hours later it may have breached.

**MariaDB:** The 06:00 daily dump gave a measured RPO of 5 h 39 min — well within 24 hours. The 2.5 MB dump imported cleanly, all user databases and OwnCloud data were confirmed restored. RTO of 3 min 31 sec was faster than expected. The only unplanned step was installing `mariadb-server` on `backup-c` mid-drill — the runbook should include a pre-flight dependency check.

---

## Risks and Weaknesses

**1. Host config cadence is close to the RPO limit**
The snapshot was ~6 d 16 h old at drill time — only ~7.5 hours inside the 7-day target. A failure shortly before the next run would breach RPO. Mitigation: move to daily rsync and add a Nagios check alerting if `current/` is older than 25 hours.

**2. Recovery host had missing dependencies**
`mariadb-server` was not pre-installed on `backup-c`, requiring an `apt install` during the incident window. In a real outage this adds unplanned time and requires internet access. Mitigation: provision recovery dependencies via Puppet and add a runbook pre-flight step to verify packages before starting.

---

## Recommendations

| # | Recommendation | Effort |
|---|---|---|
| 1 | Move host config rsync to daily via Puppet cron | Low |
| 2 | Add Nagios staleness alert for backup `current/` symlink age | Medium |
| 3 | Pre-install `mariadb-client` on `backup-c` via Puppet | Low |
| 4 | Add pre-flight dependency check to MariaDB restore runbook | Low |
| 5 | Recalculate MTTR and update metrics table after Drills 2 & 3 | Low |

