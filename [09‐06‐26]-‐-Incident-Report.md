## Event Information

| Field | Details |
|---|---|
| **Event Summary** | OwnCloud service failure on `app-c` caused by a planted `diskbomb` file filling the root filesystem to 100%, combined with sabotaged `.htaccess` and `version.php` files preventing OwnCloud from loading after storage was restored. |
| **Date Discovered** | Tue Jun  9 08:14:18 NZST 2026 |
| **Date Resolved** | Tue Jun  9 09:43:48 NZST 2026 |
| **Status** | Resolved |
| **Impact** | OwnCloud completely unavailable; Nagios reporting CRITICAL for OwnCloud and disk space checks. |
| **Detection** | Nagios web UI showed CRITICAL alerts for disk usage and OwnCloud HTTP check. |
| **Root Causes** | 1) A 23G file `/var/tmp/diskbomb` filled the root filesystem to 100%, preventing OwnCloud from writing session data.|
|| 2) `/var/www/owncloud/.htaccess` was corrupted to `Deny from all` and made immutable. |
|| 3) `/var/www/owncloud/version.php` was corrupted, causing OwnCloud to report a downgrade error on login. |
| **Trigger** | Nagios CRITICAL alerts for disk space and OwnCloud HTTP check failure on `app-c`. |

---

### Resolution Steps

**1. Observed CRITICAL alerts on the Nagios web UI for disk space and OwnCloud.**

<img width="885" height="582" alt="image" src="https://github.com/user-attachments/assets/2c1ffbcf-9b96-424a-890a-02045d07736b" />

**2. Checked disk usage on `app-c` — root filesystem was at 100% with only 2.4M free.**

```bash
df -h
```

<img width="726" height="226" alt="image" src="https://github.com/user-attachments/assets/9be50848-ff9d-4abd-be9f-2babaf6f8b4f" />

**3. Identified `/var` as the largest directory consuming 24G.**


```bash
du -sh /* 2>/dev/null | sort -rh | head -20
```

<img width="674" height="196" alt="image" src="https://github.com/user-attachments/assets/50c23962-7c4d-4f72-9696-8c21e8e09751" />

**4. Drilled into `/var` — found `/var/tmp` consuming 23G.**


```bash
du -sh /var/* 2>/dev/null | sort -rh | head -10
```

<img width="732" height="247" alt="image" src="https://github.com/user-attachments/assets/bc77b833-cc31-43ee-94ea-bde41078745c" />

**5. Drilled into `/var/tmp` — found a planted file `diskbomb` of 23G.**


```bash
du -sh /var/tmp/* 2>/dev/null | sort -rh | head -10
```

<img width="769" height="45" alt="image" src="https://github.com/user-attachments/assets/530f7ab4-0a7a-4221-8791-6c25f2ff946a" />

**6. Removed the `diskbomb` file — disk space was restored.**


```bash
sudo rm -rf /var/tmp/diskbomb
df -h /
```

<img width="724" height="270" alt="image" src="https://github.com/user-attachments/assets/7b8ac361-2df1-426d-aa85-4bb5c78e31e3" />

**7. Cleared stale PHP session files that had failed to write during the outage, then restarted Apache.**


```bash
sudo rm -rf /var/lib/php/sessions/*
sudo chown -R www-data:www-data /var/lib/php/sessions
sudo chmod -R 770 /var/lib/php/sessions
sudo systemctl restart apache2
```

<img width="996" height="447" alt="image" src="https://github.com/user-attachments/assets/1aa7c828-b54d-4f6f-ad5d-d0540dd71098" />

**8. OwnCloud was still returning a 403 Forbidden error — Nagios confirmed CRITICAL status.**


<img width="607" height="374" alt="image" src="https://github.com/user-attachments/assets/95d8b924-c623-40bb-8413-0ceae69b95b7" />

**OwnCloud web service confirmed Forbidden error**

<img width="674" height="267" alt="image" src="https://github.com/user-attachments/assets/c5ba4592-2c98-4568-8a9f-f323dd0d4f7f" />

**9. Inspected `/var/www/owncloud/.htaccess` — found it had been corrupted to `Deny from all`, blocking all access.**

```bash
sudo cat /var/www/owncloud/.htaccess
```

<img width="719" height="343" alt="image" src="https://github.com/user-attachments/assets/532e5bf7-1628-453c-9b7d-97d19e76397e" />

**10. Checked file attributes — the `.htaccess` file had the immutable flag (`i`) set, preventing modification.**

```bash
sudo lsattr /var/www/owncloud/.htaccess
```

<img width="634" height="70" alt="image" src="https://github.com/user-attachments/assets/5737ed04-11de-428e-82f9-22ebe864517e" />

**11. Removed the immutable flag to allow editing.**

```bash
sudo chattr -i /var/www/owncloud/.htaccess
```

<img width="670" height="88" alt="image" src="https://github.com/user-attachments/assets/5555c30c-786d-4f00-96ea-cbe370cfed7c" />

**12. Restored the correct OwnCloud `.htaccess` content.**

```bash
sudo tee /var/www/owncloud/.htaccess << 'EOF'
Options -Indexes
<IfModule mod_rewrite.c>
  RewriteEngine on
  RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
  RewriteRule ^\.well-known/carddav /remote.php/dav/ [R=301,L]
  RewriteRule ^\.well-known/caldav /remote.php/dav/ [R=301,L]
  RewriteRule ^remote/(.*) remote.php [QSA,L]
  RewriteRule ^(build|tests|config|lib|3rdparty|templates|data)/ - [R=404,L]
  RewriteRule ^(\.|autotest|occ|issue|indie|db_|console) - [R=404,L]
</IfModule>
EOF
```

**13. Restored ownership of `.htaccess` to the web server user.**

```bash
sudo chown www-data:www-data /var/www/owncloud/.htaccess
sudo systemctl restart apache2
```

**14. OwnCloud loaded but displayed a downgrade error — inspected `version.php` and found it had been corrupted.**

```bash
sudo cat /var/www/owncloud/version.php
```

<img width="652" height="103" alt="image" src="https://github.com/user-attachments/assets/de70cc84-042e-4c4d-a941-6af42a917d11" />

**15. Restored `version.php` with the correct version matching the installed OwnCloud instance (10.15.2.0). This file tells OwnCloud what version it is — without it, OwnCloud cannot start as it believes it is being downgraded.**

```bash
sudo tee /var/www/owncloud/version.php << 'EOF'
<?php
$OC_Version = array(10,15,2,0);
$OC_VersionString = '10.15.2';
$OC_Edition = '';
$OC_Channel = 'stable';
$OC_VersionCanBeUpgraded = '10.15';
$OC_Build = '';
EOF
```

**16. Restored ownership of `version.php` and restarted Apache.**

```bash
sudo chown www-data:www-data /var/www/owncloud/version.php
sudo systemctl restart apache2
```

**17. OwnCloud was fully restored and accessible — Nagios checks returned to OK.**

<img width="403" height="592" alt="image" src="https://github.com/user-attachments/assets/813406c5-fa26-4258-8ea6-b8f657bca506" />

---

## Before and After Evidence

### Evidence 1 — Disk usage before and after diskbomb removal

| Before | After |
|---|---|
| <img width="380" src="https://github.com/user-attachments/assets/9be50848-ff9d-4abd-be9f-2babaf6f8b4f" alt="Root filesystem at 100%"/> | <img width="380" src="https://github.com/user-attachments/assets/7b8ac361-2df1-426d-aa85-4bb5c78e31e3" alt="Disk space restored"/> |
| *Root filesystem at 100% capacity* | *Disk space restored after diskbomb removed* |

### Evidence 2 — OwnCloud 403 before and after .htaccess fix

| Before | After |
|---|---|
| <img width="380" src="https://github.com/user-attachments/assets/c5ba4592-2c98-4568-8a9f-f323dd0d4f7f" alt="OwnCloud 403 Forbidden"/> | <img width="380" src="https://github.com/user-attachments/assets/813406c5-fa26-4258-8ea6-b8f657bca506" alt="OwnCloud restored"/> |
| *OwnCloud returning 403 Forbidden* | *OwnCloud fully restored and accessible* |

---

## Tools and Systems Used

- **df / du** — disk usage analysis
- **rm** — removal of planted diskbomb file
- **lsattr / chattr** — inspecting and removing immutable file flag
- **tee** — restoring corrupted `.htaccess` and `version.php`
- **chown / chmod** — restoring correct file ownership and permissions
- **Apache2** — web server hosting OwnCloud
- **systemctl** — service management

---

## Lessons Learned

- Disk exhaustion can cause cascading failures in dependent services — monitoring thresholds should alert well before 100% capacity is reached.
- Planted or sabotaged files may include immutable flags (`chattr +i`) to resist removal — always check with `lsattr` when `Operation not permitted` errors occur despite having root access.
- Core application files such as `.htaccess` and `version.php` should be included in integrity checks or backups so corruption can be quickly detected and reversed.

---

## Database Incident Report

**Checked disk usage on `db-c` — root filesystem was at 100% **

```bash
df -h
```
<img width="709" height="264" alt="image" src="https://github.com/user-attachments/assets/4f08052d-58c9-4b64-ad19-7da555de719f" />

**Identified `/var` as the largest directory consuming 24G.**


```bash
du -sh /* 2>/dev/null | sort -rh | head -20
```

<img width="651" height="284" alt="image" src="https://github.com/user-attachments/assets/0c1f1f23-5772-489d-b66b-929ca2daff0c" />

**Drilled into `/var` — found `/var/tmp` consuming 23G.**


```bash
du -sh /var/* 2>/dev/null | sort -rh | head -10
```

<img width="703" height="240" alt="image" src="https://github.com/user-attachments/assets/d02056f2-f2c0-4907-b376-09a134582e68" />

**Drilled into `/var/tmp` — found a planted file `diskbomb` of 23G.**


```bash
du -sh /var/tmp/* 2>/dev/null | sort -rh | head -10
```

<img width="750" height="55" alt="image" src="https://github.com/user-attachments/assets/96044f2a-fd97-4b19-baa2-3472f377ccb4" />

**Removed the `diskbomb` file — disk space was restored.**


```bash
sudo rm -rf /var/tmp/diskbomb
df -h /
```

<img width="530" height="130" alt="image" src="https://github.com/user-attachments/assets/7070b065-ab4a-4f22-ade3-c07cad2c6aff" />

**Verified disk space was OK on nagios**
