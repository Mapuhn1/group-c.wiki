# Security Breach / System Failure

This section documents each security incident, breach, or system failure investigated by the team. Each sub-section corresponds to one incident.

---

## Event Information

| Field | Details |
|---|---|
| ** Event Summary** | Nagios monitoring service failure due to invalid configuration and incorrect CGI file permissions, resulting in an Internal Server Error on the Nagios web interface. Apache was also found to be misconfigured. |
| **Date Discovered** | Wed Jun 3 10:38:18 NZST 2026 |
| **Date Resolved** | Wed Jun 3 12:16:34 NZST 2026 |
| **Status** | Resolved |
| **Impact** | Nagios monitoring unavailable; no host/service status visible to operators. Apache web server intermittently down. |
| **Detection** | Manual inspection of Nagios log file revealed unknown variable error. Follow-up checks identified config and permission issues. |
| **Root Causes** | 1) Invalid lines in `nagios.cfg` causing daemon failure. 2) Empty host definitions in `remote_hosts.cfg` (missing required fields). 3) Nagios CGI files lacked execute permissions, causing Internal Server Error. 4) Invalid directives in Apache config file. |
| **Trigger** | Nagios daemon and Apache services were both found to be down during routine operational check. |

---

### Resolution Steps

**1. Checked the status of `nagios` and `apache2` — both services were down.**

![Nagios and Apache services down](https://github.com/user-attachments/assets/c4304b98-539b-4664-a86a-3356babb7722)

**2. Looked at Apache logs — confirmed Apache was intentionally stopped.**

![Apache logs showing intentional stop](https://github.com/user-attachments/assets/093d398f-5387-44b2-8181-285d2f258b10)

**3. Checked the Nagios log file — found an unknown variable error.**

![Nagios log unknown variable error](https://github.com/user-attachments/assets/f811d6d1-8a1b-48cb-b669-155c0f81ad70)

**4. Checked the Nagios config file — identified invalid lines.**

![Invalid lines in Nagios config](https://github.com/user-attachments/assets/d2fec081-2559-4a3c-a648-d06654171c43)

**5. Removed the invalid lines.**

![Invalid lines removed](https://github.com/user-attachments/assets/fae65764-6588-49af-859e-1e9feaee3c1d)

**6. Restored the hosts configuration.**

![Hosts configuration restored](https://github.com/user-attachments/assets/d81aac53-4786-4f43-ab73-fcfdb9ad6fc3)

**7. Checked `remote_hosts.cfg` — all three host definitions were empty shells using `use linux-server` but missing required fields.**

![Empty host definitions in remote_hosts.cfg](https://github.com/user-attachments/assets/9dbf85cd-20b2-4d87-b928-9a1b93bb2105)

**8. Updated `remote_hosts.cfg` with the required host definitions.**

![Updated host definitions](https://github.com/user-attachments/assets/2e6efc26-4696-41bf-9ab4-bd80ab04d8f8)

**9. Restarted the Nagios web service — confirmed it was up and running.**

![Nagios service restarted successfully](https://github.com/user-attachments/assets/c734d622-b11f-4a0a-940d-03c3fa4b050a)

**10. Checked the status of the Apache service.**

![Apache service status](https://github.com/user-attachments/assets/a8c20528-ed9a-4c16-a43e-4e32c95b933d)

**11. Ran `apache2ctl configtest`.**

![apache2ctl configtest output](https://github.com/user-attachments/assets/5167dec8-49b1-4a39-b18e-900baea111d2)

**12. Found invalid code in the Apache config file — deleted the offending configuration.**

![Invalid Apache config removed](https://github.com/user-attachments/assets/479e2015-2ac3-41f8-8300-96388bd13962)

**13. Restarted Apache — confirmed it was running.**

![Apache restarted successfully](https://github.com/user-attachments/assets/ef3fcd00-46bf-481b-8039-851695f4915c)

**14. Checked the Nagios web interface — services page was showing an Internal Server Error.**

![Nagios web interface Internal Server Error](https://github.com/user-attachments/assets/1139060c-2269-4cfb-8fb0-3aba01203ff5)

**15. Checked the Nagios error log to investigate the cause.**

![Nagios error log](https://github.com/user-attachments/assets/2fabd0a5-815f-4809-bc43-d673f2ff91fb)

**16. Checked all Nagios CGI files — none of them were executable.**

![CGI files not executable](https://github.com/user-attachments/assets/49ba690b-715b-4fcf-abbe-1eede178d9b7)

**17. Updated execute permissions on all Nagios CGI files — this was the root cause of the Internal Server Error.**

![CGI permissions updated](https://github.com/user-attachments/assets/53bdecc5-58cf-496e-a8fe-8a22b351c58b)

**18. Restarted the Nagios web service — confirmed it was fully operational.**

![Nagios fully operational](https://github.com/user-attachments/assets/ae4f145a-adff-4f08-b4a6-7c5f0833cfa5)

---

## Before and After Evidence

### Evidence 1 — Nagios & Apache services down / restored

| Before | After |
|---|---|
| ![Nagios daemon and apache2 service down](https://github.com/user-attachments/assets/c4304b98-539b-4664-a86a-3356babb7722) | ![Nagios daemon and apache2 service active](https://github.com/user-attachments/assets/36983e3b-928e-4173-9d06-9024df16e86a) |
| *Nagios daemon and apache2 service down* | *Nagios daemon and apache2 service active* |

### Evidence 2 — Nagios web interface error / resolved

| Before | After |
|---|---|
| *[Screenshot not available]* | ![Nagios web service up and running](https://github.com/user-attachments/assets/ce980c2e-cd44-4024-a0e6-9adaf7ad0062) |
| | *After fixing the issue, Nagios web service was up and running* |

### Evidence 3 — CGI file permissions before and after

| Before | After |
|---|---|
| ![All CGI files not executable](https://github.com/user-attachments/assets/43e82162-3ba8-4c78-b004-2392a8343128) | ![All CGI files now executable](https://github.com/user-attachments/assets/d9827c19-e84b-4509-9edb-1250bdff1101) |
| *All files were not executable* | *All files now executable* |

---

## Tools and Systems Used

- **Nagios Core** – monitoring daemon and web interface
- **Apache2** – web server hosting the Nagios CGI interface
- **nagios.cfg** – main Nagios configuration file
- **remote_hosts.cfg** – host definitions config file
- **Nagios error/access logs** (`/var/log/nagios/`)
- **apache2ctl configtest** – Apache configuration validation tool
- **Linux file permissions (`chmod`)** – used to restore CGI executability

---

## Timeline

| Time | Action / Observation | Outcome |
|---|---|---|
| 10:38 NZST, 3 Jun 2026 | Checked `nagios` and `apache2` service status — both down | Services confirmed down |
| | Checked Apache logs — Apache intentionally stopped | Root cause of Apache outage noted |
| | Checked Nagios log file — unknown variable error found | Error identified in `nagios.cfg` |
| | Identified and removed invalid lines from `nagios.cfg` | Config file cleaned |
| | Restored hosts configuration | Hosts restored |
| | Checked `remote_hosts.cfg` — all three host definitions were empty shells | Missing required host fields identified |
| | Updated `remote_hosts.cfg` with required host definitions | Host definitions completed |
| | Restarted Nagios web service | Nagios service up and running |
| | Checked Apache service status | Status reviewed |
| | Ran `apache2ctl configtest` | Config test executed |
| | Found and removed invalid code from Apache config file | Invalid config removed |
| | Restarted Apache service | Apache running |
| | Checked Nagios web interface — Internal Server Error on services page | Error observed |
| | Checked Nagios error log | Root cause investigated |
| | Checked all Nagios CGI files — none were executable | Root cause identified: missing execute permissions |
| | Updated execute permissions on all Nagios CGI files | Permissions corrected |
| 12:16 NZST, 3 Jun 2026 | Verified Nagios web service | Service fully operational |

---

## Lessons Learned

- Configuration validation should be performed after any change to Nagios or Apache config files to catch errors before restarting services.
- Host definition templates must be fully populated — empty shells using `use linux-server` without required fields cause silent failures.
- CGI file execute permissions should be verified as part of any Nagios installation or restore procedure.

|