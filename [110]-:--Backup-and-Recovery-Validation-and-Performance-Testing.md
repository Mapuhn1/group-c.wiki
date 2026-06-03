## Backup and Recovery Summary

**Host configuration (mgmt-c)**
Host configuration is backed up via a daily rsync snapshot of `/etc` on `mgmt-c`. The rsync wrapper script runs as the `backup` user over SSH (key-authenticated), writing to `backup-c:/home/backup/mgmt-c/hosts/current/`. Hard-link snapshots preserve point-in-time copies without duplicating unchanged files. To restore, an operator rsyncs the desired snapshot back to a staging directory on `mgmt-c` (e.g. `/var/tmp/restore-test/`), inspects the file, then copies it into place with `sudo cp`.

**MariaDB (db-c)**
MariaDB is backed up via a nightly `mysqldump --all-databases` logical dump running at 06:00 on `db-c`. The resulting `.sql` file is transferred to `backup-c:/home/backup/db-c/mariadb-data/current/` and retained with a datestamped filename. To restore, the dump is copied locally to `/tmp/` on the recovery host and replayed with `mysql < dump.sql` against a clean MariaDB instance. The dump includes the OwnCloud database — OwnCloud data recovery is covered by these drills.

---

## Test Methodology

- **Services:** Host config (mgmt-c), MariaDB (db-c) including OwnCloud DB
- **Drills:** Minimum 3 per service, spaced across at least 24 hours
- **Recovery target:** Host config staged to `/var/tmp/restore-test/` on mgmt-c; MariaDB restored on `backup-c` against a clean instance — never over live data
- **Success criteria:** Post-flight check passes and restored data matches backup timestamp
- **Operators:** Both team members must operate at least one drill each

---

## Host Config Drills

Service: rsync snapshot of `/etc` on mgmt-c  
Backup source: `backup-c:/home/backup/mgmt-c/hosts/current/hosts`  
Restore target: `/var/tmp/restore-test/` on mgmt-c

### Drill 1

**Pre-conditions**

T0: Tue Jun 2 11:02:27 UTC 2026

Checked latest backup timestamp:

<img width="612" height="71" alt="image" src="https://github.com/user-attachments/assets/03665931-a5e9-4381-9d86-db74a04fe911" />

RPO = Jun 2 11:02 − May 26 18:37 = ~6 d 16 h 25 min

Verified the service state and everything was normal:

<img width="727" height="362" alt="image" src="https://github.com/user-attachments/assets/3007b7be-0879-40d1-a8d3-873d8dce2b60" />

**Injecting failure**

T_break: Tue Jun 2 11:18:44 UTC 2026 — injected a failure in a reversible way:

<img width="594" height="116" alt="image" src="https://github.com/user-attachments/assets/861e63eb-8e6e-44f0-b853-929f193d3943" />

T_detect: Tue Jun 2 11:21:56 UTC 2026 — ran the agent and confirmed it was broken:

<img width="926" height="223" alt="image" src="https://github.com/user-attachments/assets/b7d16de6-b8ee-42ff-bc4f-b0b886ca774b" />

**Recovery**

T_start: Tue Jun 2 11:24:39 UTC 2026

Created restore-test directory, then ran:

<img width="535" height="95" alt="image" src="https://github.com/user-attachments/assets/f53cae1a-a5b0-4da1-875c-49c3c27631a6" />

```bash
sudo rsync -avz --numeric-ids \
  -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backup@backup-c:/home/backup/mgmt-c/hosts/current/hosts \
  /var/tmp/restore-test/

sudo cp /var/tmp/restore-test/hosts /etc/hosts
```

<img width="775" height="204" alt="image" src="https://github.com/user-attachments/assets/c0145b69-6647-4cb3-8aaf-adde802f1475" />

Verified it had been restored:

<img width="800" height="40" alt="image" src="https://github.com/user-attachments/assets/72fbccce-cf5a-4253-9924-a60c2e340eeb" />

Verified the agent was healthy:

<img width="927" height="434" alt="image" src="https://github.com/user-attachments/assets/16ae5d63-5ce6-453a-aa1c-dd35a6e6dbd9" />

T_done: Tue Jun 2 11:29:40 UTC 2026 — cleanup:

<img width="792" height="62" alt="image" src="https://github.com/user-attachments/assets/db5a4cb4-57fc-441f-97d8-cce8f828ecdf" />

| Field | Value |
|---|---|
| T0 | Tue Jun 2 11:02:27 UTC 2026 |
| T_break | Tue Jun 2 11:18:44 UTC 2026 |
| T_detect | Tue Jun 2 11:21:56 UTC 2026 |
| Detect lag | 3 min 12 sec |
| T_start | Tue Jun 2 11:24:39 UTC 2026 |
| T_done | Tue Jun 2 11:29:40 UTC 2026 |
| RTO | 5 min 1 sec |
| RPO | ~6 d 16 h 25 min |
| Post-flight | Nagios agent healthy ✅ |

---

### Drills 2 & 3

Drills 2 and 3 follow the same procedure as Drill 1 — check backup age, inject failure, restore via rsync, copy into place, verify Nagios is healthy, cleanup.

**Drill 2**

T0: Wed Jun 3 01:33:41 UTC 2026 — latest backup: 2026-06-03 00:01:28

<img width="923" height="58" alt="image" src="https://github.com/user-attachments/assets/4bcba605-d491-408e-9b3e-df6cec5832e1" />

T_detect evidence:

<img width="597" height="158" alt="image" src="https://github.com/user-attachments/assets/b35af2d6-daa8-4623-809a-4bbf3d1dc475" />

Rsync restore:

<img width="457" height="166" alt="image" src="https://github.com/user-attachments/assets/f731b30f-8b4f-4d45-841f-e07b3ce82a1b" />

Verified restored:

<img width="576" height="290" alt="image" src="https://github.com/user-attachments/assets/da5a5250-90cb-4551-b744-6748aa303d3a" />

Agent healthy:

<img width="660" height="112" alt="image" src="https://github.com/user-attachments/assets/b1108d1b-c7e9-4958-b5b0-f08214579761" />

| Field | Value |
|---|---|
| Operator | |
| T0 | Wed Jun 3 01:33:41 UTC 2026 |
| T_break | Wed Jun 3 01:37:05 UTC 2026 |
| T_detect | Wed Jun 3 01:38:29 UTC 2026 |
| Detect lag | 1 min 24 sec |
| T_start | Wed Jun 3 01:40:36 UTC 2026 |
| T_done | Wed Jun 3 01:43:31 UTC 2026 |
| RTO | 2 min 55 sec |
| RPO | 1 hr 32 min 13 sec |
| Post-flight | Nagios agent healthy ✅ |

**Drill 3**

| Field | Value |
|---|---|
| Operator | |
| T0 | |
| T_break | |
| T_detect | |
| Detect lag | |
| T_start | |
| T_done | |
| RTO | |
| RPO | |
| Post-flight | |

---

## MariaDB Drills

Service: `mysqldump --all-databases` from db-c  
Backup source: `backup-c:/home/backup/db-c/mariadb-data/current/`  
Restore target: clean MariaDB instance on backup-c

### Drill 1

**Pre-conditions**

T0: Tue Jun 2 11:39:26 UTC 2026 — latest dump: `all-databases_2026-06-02_06-00-12.sql` (2.5M)

Checked the latest backup timetsamp

<img width="844" height="285" alt="image" src="https://github.com/user-attachments/assets/f1584b78-af80-4d70-b117-ac27d232fbbd" />

Installed MariaDB client and verified it was running:

<img width="528" height="202" alt="image" src="https://github.com/user-attachments/assets/8bf6f699-b01a-4300-8210-67817854b2c6" />

Switched to root user and tested that MariaDB was working using `mysql -r "SELECT 1;"

<img width="380" height="150" alt="image" src="https://github.com/user-attachments/assets/6c6eec1a-f74a-498f-b6a0-85dca2cd58e8" />

Ensured MariDB was active and running 

<img width="550" height="105" alt="image" src="https://github.com/user-attachments/assets/b0cfe2da-84de-4b6f-8dcf-656e6c0a3f78" />

**Injecting failure**

T_break: Tue Jun 2 12:03:15 UTC 2026 — dropped all user databases, only system DBs remain:

<img width="448" height="219" alt="image" src="https://github.com/user-attachments/assets/6c6b4bd4-9a8a-470a-9e1d-33ddd5ad75b6" />

T_detect: Tue Jun 2 12:05:32 UTC 2026

**Recovery**

T_start: Tue Jun 2 12:06:55 UTC 2026 — locally copied the dump:

<img width="924" height="97" alt="image" src="https://github.com/user-attachments/assets/f9c2a120-299a-466b-8926-b0938800a07f" />

```bash
mysql < /tmp/all-databases_2026-06-02_06-00-12.sql
```

Verified restore — SHOW DATABASES:

<img width="451" height="202" alt="image" src="https://github.com/user-attachments/assets/97ee29cc-b401-4922-8a81-d547945b1e3a" />

Database responds normally:

<img width="370" height="115" alt="image" src="https://github.com/user-attachments/assets/46d5e1b6-37f3-400b-ac85-6cf33cbdec0b" />

OwnCloud data correctly restored:

<img width="613" height="509" alt="image" src="https://github.com/user-attachments/assets/1b0a1f2b-1f59-4a87-bde1-7a040da16f7a" />

T_done: Tue Jun 2 12:10:26 UTC 2026

| Field | Value |
|---|---|
| T0 | Tue Jun 2 11:39:26 UTC 2026 |
| T_break | Tue Jun 2 12:03:15 UTC 2026 |
| T_detect | Tue Jun 2 12:05:32 UTC 2026 |
| Detect lag | 2 min 17 sec |
| T_start | Tue Jun 2 12:06:55 UTC 2026 |
| T_done | Tue Jun 2 12:10:26 UTC 2026 |
| RTO | 3 min 31 sec |
| RPO | 5 hrs 39 min |
| Post-flight | SHOW DATABASES confirmed, OwnCloud data verified ✅ |

---

### Drills 2 & 3

Drills 2 and 3 follow the same procedure as Drill 1 — confirm clean instance, copy dump to `/tmp/`, replay with `mysql <`, verify with `SHOW DATABASES` and `SELECT 1`.

**Drill 2**

| Field | Value |
|---|---|
| Operator | |
| T0 | |
| T_break | |
| T_detect | |
| Detect lag | |
| T_start | |
| T_done | |
| RTO | |
| RPO | |
| Post-flight | |

**Drill 3**

| Field | Value |
|---|---|
| Operator | |
| T0 | |
| T_break | |
| T_detect | |
| Detect lag | |
| T_start | |
| T_done | |
| RTO | |
| RPO | |
| Post-flight | |

---

## Metrics Table

| Service | Target RPO | Worst Measured RPO | RPO Pass/Fail | Target RTO | D1 RTO | D2 RTO | D3 RTO | MTTR | RTO Pass/Fail |
|---|---|---|---|---|---|---|---|---|---|
| Host config (mgmt-c) | 7 days | ~6 d 16 h 25 min | ✅ PASS | 15 min | 5 min 1 sec | 2 min 55 sec | | | |
| MariaDB (db-c) | 24 hrs | 5 hrs 39 min | ✅ PASS | 15 min | 3 min 31 sec | | | | |

*MTTR = (D1 RTO + D2 RTO + D3 RTO) / 3*

---

## Expected vs Actual

**Host config:** RPO target was met — the ~6 d 16 h snapshot age fell within the 7-day window, though only just. Recovery was straightforward: rsync over SSH, stage to `/var/tmp/restore-test/`, copy into place, Nagios green in under 6 minutes. By Drill 2 the daily cron had run and RPO dropped to 1 h 32 min, confirming the schedule is working.

**MariaDB:** The 06:00 daily dump gave a measured RPO of 5 h 39 min — well within 24 hours. The 2.5 MB dump imported cleanly, all user databases and OwnCloud data confirmed restored. RTO of 3 min 31 sec was faster than expected. The only unplanned step was installing `mariadb-server` on `backup-c` mid-drill — the runbook should include a pre-flight dependency check.

---

## Risks and Weaknesses

**1. Host config cadence was close to the RPO limit at Drill 1**
The snapshot was ~6 d 16 h old — only ~7.5 hours inside the 7-day target. A failure shortly before the next scheduled run would have breached RPO. Mitigation: confirm daily rsync is running via Puppet cron and add a Nagios staleness alert if `current/` is older than 25 hours.

**2. Recovery host had missing dependencies**
`mariadb-server` was not pre-installed on `backup-c`, requiring an unplanned `apt install` during the drill. In a real outage this adds time and requires internet access. Mitigation: provision via Puppet and add a pre-flight dependency check to the restore runbook.

---

## Recommendations

| # | Recommendation | Effort |
|---|---|---|
| 1 | Confirm host config rsync is running daily via Puppet cron | Low |
| 2 | Add Nagios staleness alert for backup `current/` symlink age (threshold: 25 h) | Medium |
| 3 | Pre-install `mariadb-client` on `backup-c` via Puppet | Low |
| 4 | Add pre-flight dependency check to MariaDB restore runbook | Low |
| 5 | Complete Drills 2 & 3, calculate MTTR, update metrics table | Low |