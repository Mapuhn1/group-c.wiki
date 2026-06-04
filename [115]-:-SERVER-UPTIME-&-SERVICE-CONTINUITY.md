# System Failure

This document logs all investigated security incidents, breaches and system failures as of 04/06/2026

---

## Event Information

| Field | Details |
|---|---|
| **Event Summary** | Nagios monitoring service failure due to invalid configuration and incorrect CGI file permissions, resulting in an Internal Server Error on the Nagios web interface. Apache was also found to be misconfigured. |
| **Date Discovered** | Thu Jun 4  10:38:18 NZST 2026 |
| **Date Resolved** | Thu Jun 4 12:16:34 NZST 2026 |
| **Status** | Resolved |
| **Impact** | Nagios monitoring unavailable; no host/service status visible to operators. Apache web server intermittently down. |
| **Detection** | Manual inspection of Nagios log file revealed unknown variable error. Follow-up checks identified config and permission issues. |
| **Root Causes** | 1) Invalid lines in `nagios.cfg` causing daemon failure. 
||2) Empty host definitions in `remote_hosts.cfg` (missing required fields). 
||3) Nagios CGI files lacked execute permissions, causing Internal Server Error. 
||4) Invalid directives in Apache config file. |
| **Trigger** | Nagios daemon and Apache services were both found to be down during routine operational check. |

---

### Resolution Steps

**1. Checked the status of `nagios` and `apache2` — both services were down.**

<img width="600" src="https://github.com/user-attachments/assets/c4304b98-539b-4664-a86a-3356babb7722" alt="Nagios and Apache services down"/>

**2. Looked at Apache logs — confirmed Apache was intentionally stopped.**

<img width="600" src="https://github.com/user-attachments/assets/093d398f-5387-44b2-8181-285d2f258b10" alt="Apache logs showing intentional stop"/>

**3. Checked the Nagios log file — found an unknown variable error.**

<img width="600" src="https://github.com/user-attachments/assets/f811d6d1-8a1b-48cb-b669-155c0f81ad70" alt="Nagios log unknown variable error"/>

**4. Checked the Nagios config file — identified invalid lines.**

<img width="400" src="https://github.com/user-attachments/assets/d2fec081-2559-4a3c-a648-d06654171c43" alt="Invalid lines in Nagios config"/>

**5. Removed the invalid lines.**

<img width="450" src="https://github.com/user-attachments/assets/fae65764-6588-49af-859e-1e9feaee3c1d" alt="Invalid lines removed"/>

**6. Restored the hosts configuration.**

<img width="450" src="https://github.com/user-attachments/assets/d81aac53-4786-4f43-ab73-fcfdb9ad6fc3" alt="Hosts configuration restored"/>

**7. Checked `remote_hosts.cfg` — all three host definitions were empty shells using `use linux-server` but missing required fields.**

<img width="500" src="https://github.com/user-attachments/assets/9dbf85cd-20b2-4d87-b928-9a1b93bb2105" alt="Empty host definitions in remote_hosts.cfg"/>

**8. Updated `remote_hosts.cfg` with the required host definitions.**

<img width="450" src="https://github.com/user-attachments/assets/2e6efc26-4696-41bf-9ab4-bd80ab04d8f8" alt="Updated host definitions"/>

**9. Restarted the Nagios web service — confirmed it was up and running.**

<img width="450" src="https://github.com/user-attachments/assets/c734d622-b11f-4a0a-940d-03c3fa4b050a" alt="Nagios service restarted successfully"/>

**10. Checked the status of the Apache service.**

<img width="450" src="https://github.com/user-attachments/assets/a8c20528-ed9a-4c16-a43e-4e32c95b933d" alt="Apache service status"/>

**11. Ran `apache2ctl configtest`.**

<img width="600" src="https://github.com/user-attachments/assets/5167dec8-49b1-4a39-b18e-900baea111d2" alt="apache2ctl configtest output"/>

**12. Found invalid code in the Apache config file — deleted the offending configuration.**

<img width="500" src="https://github.com/user-attachments/assets/479e2015-2ac3-41f8-8300-96388bd13962" alt="Invalid Apache config removed"/>

**13. Restarted Apache — confirmed it was running.**

<img width="550" src="https://github.com/user-attachments/assets/ef3fcd00-46bf-481b-8039-851695f4915c" alt="Apache restarted successfully"/>

**14. Checked the Nagios web interface — services page was showing an Internal Server Error.**

<img width="600" src="https://github.com/user-attachments/assets/1139060c-2269-4cfb-8fb0-3aba01203ff5" alt="Nagios web interface Internal Server Error"/>

**15. Checked the Nagios error log to investigate the cause.**

<img width="600" src="https://github.com/user-attachments/assets/2fabd0a5-815f-4809-bc43-d673f2ff91fb" alt="Nagios error log"/>

**16. Checked all Nagios CGI files — none of them were executable.**

<img width="450" src="https://github.com/user-attachments/assets/49ba690b-715b-4fcf-abbe-1eede178d9b7" alt="CGI files not executable"/>

**17. Updated execute permissions on all Nagios CGI files — this was the root cause of the Internal Server Error.**

<img width="450" src="https://github.com/user-attachments/assets/53bdecc5-58cf-496e-a8fe-8a22b351c58b" alt="CGI permissions updated"/>

**18. Restarted the Nagios web service — confirmed it was fully operational.**

<img width="500" src="https://github.com/user-attachments/assets/ae4f145a-adff-4f08-b4a6-7c5f0833cfa5" alt="Nagios fully operational"/>

---

## Before and After Evidence

### Evidence 1 — Nagios & Apache services down / restored

| Before | After |
|---|---|
| <img width="380" src="https://github.com/user-attachments/assets/c4304b98-539b-4664-a86a-3356babb7722" alt="Nagios daemon and apache2 service down"/> | <img width="380" src="https://github.com/user-attachments/assets/36983e3b-928e-4173-9d06-9024df16e86a" alt="Nagios daemon and apache2 service active"/> |
| *Nagios daemon and apache2 service down* | *Nagios daemon and apache2 service active* |

### Evidence 2 — Nagios web interface error / resolved

| Before | After |
|---|---|
| <img width="380" src="https://github.com/user-attachments/assets/82315030-895d-4857-a123-2b924ff9703f" alt="Nagios web service down and not running"/> | <img width="380" src="https://github.com/user-attachments/assets/ce980c2e-cd44-4024-a0e6-9adaf7ad0062" alt="Nagios web service up and running"/> |
| *Nagios web service down and not running* | *After fixing the issue, Nagios web service was up and running* |

### Evidence 3 — CGI file permissions before and after

| Before | After |
|---|---|
| <img width="380" src="https://github.com/user-attachments/assets/43e82162-3ba8-4c78-b004-2392a8343128" alt="All CGI files not executable"/> | <img width="380" src="https://github.com/user-attachments/assets/d9827c19-e84b-4509-9edb-1250bdff1101" alt="All CGI files now executable"/> |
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

## Lessons Learned

- Configuration validation should be performed after any change to Nagios or Apache config files to catch errors before restarting services.
- Host definition templates must be fully populated — empty shells using `use linux-server` without required fields cause silent failures.
- CGI file execute permissions should be verified as part of any Nagios installation or restore procedure.