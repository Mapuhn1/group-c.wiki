# OwnCloud SSL/TLS Implementation Report
 
## Overview
 
This document outlines the implementation of SSL/TLS encryption for the OwnCloud server using Let's Encrypt certificates and Apache. The purpose of this implementation was to secure HTTP traffic, protect user credentials and file transfers, and meet the project security requirements.
 
---
 
## Environment Information
 
| Component | Details |
| --- | --- |
| Service | OwnCloud |
| Web Server | Apache2 |
| SSL Method | Let's Encrypt |
| Domain | owncloud-c.op-bit.nz |
| Operating System | Ubuntu 22.04 |
| Implementation Time | 10:16 AM – 11:50 AM |
 
---
 
## Initial State (Before SSL)
 
Before SSL/TLS was configured, the OwnCloud instance was accessible only over HTTP. This meant all traffic, including login credentials and file transfers, was unencrypted and vulnerable to interception.
 
**HTTP Before SSL:**
 
<img width="654" height="62" alt="image" src="https://github.com/user-attachments/assets/ce5e7c1b-6ea0-4904-b32d-dc5a4ea66c63" />
 
---
 
## Step 1 – Accessing the Server
 
Connected to the application server using SSH.
 
```bash
ssh group-c@app-c
```
 
**SSH Connection:**

<img width="396" height="123" alt="image" src="https://github.com/user-attachments/assets/62f833f8-6960-4712-b658-43fbe11e9204" />

 
---
 
## Step 2 – Installing Certbot and Dependencies
 
```bash
sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc
```
 
---
 
## Step 3 – Resolving Environment Errors
 
During installation, the following error occurred:
 
```
Error: puppet user does not exist
```

<img width="540" height="50" alt="image" src="https://github.com/user-attachments/assets/ea537101-2a70-4284-babe-79df6832a839" />

To resolve this issue, a missing Puppet system user was created:
 
```bash
sudo useradd -r -s /usr/sbin/nologin puppet
```
 
## Step 4 – Requesting the SSL Certificate
 
Ran Certbot to generate and deploy the Let's Encrypt SSL certificate.
 
```bash
sudo certbot
```
 
Registered an email address and accepted the Let's Encrypt terms and conditions.

<img width="541" height="95" alt="image" src="https://github.com/user-attachments/assets/5353766c-0d18-45a5-be79-bed974ce5058" />

Certbot automatically:
 
- Generated the SSL certificate
- Updated Apache virtual host configuration
- Enabled HTTPS
- Configured automatic HTTP to HTTPS redirection

**Certbot Deployment:**

<img width="501" height="192" alt="image" src="https://github.com/user-attachments/assets/db62f48b-bebc-4ed9-a2fd-254d049ed495" />
 
**Certificate was successfully deployed**

<img width="633" height="92" alt="image" src="https://github.com/user-attachments/assets/3143d6c0-f8b4-4af3-a21b-948e0c68103e" />

---
 
## Step 5 – Verifying HTTPS
 
After deployment, the OwnCloud website was successfully accessible over HTTPS.
 
**Verification Results:**
 
- HTTPS lock icon visible in browser
- Valid certificate detected
- No browser security warnings
- Traffic redirected from HTTP to HTTPS

**HTTPS Working:**

<img width="579" height="326" alt="image" src="https://github.com/user-attachments/assets/8d818e26-a2ec-4b5c-912b-61ccef92d625" />
 
---
 
## Certificate Information
 
| Property | Value |
| --- | --- |
| Certificate Type | Let's Encrypt SSL Certificate |
| Encryption | TLS |
| Certificate Authority | Let's Encrypt |
| Expiration Date | Wednesday, August 26,2026 10:17:33 AM| 
| Auto Renewal | Enabled |
 
**Certificate Details:**
 
<img width="484" height="408" alt="image" src="https://github.com/user-attachments/assets/05a686e8-feec-414b-b016-6f240d998c59" />
 
---
 
## Apache SSL Configuration
 
The Apache SSL virtual host configuration was automatically updated by Certbot.
 
**Example SSL Configuration:**
 
```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName owncloud-c.op-bit.nz
    DocumentRoot /var/www/owncloud

    <Directory /var/www/owncloud>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
        DirectoryIndex index.php
        FallbackResource /index.php
        <IfModule mod_dav.c>
            Dav off
        </IfModule>
        SetEnv HOME /var/www/owncloud
        SetEnv HTTP_HOME /var/www/owncloud
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/owncloud_error.log
    CustomLog ${APACHE_LOG_DIR}/owncloud_access.log combined

SSLCertificateFile /etc/letsencrypt/live/owncloud-c.op-bit.nz/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/owncloud-c.op-bit.nz/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>

```
 
---
 
## Security Hardening
 
### Enabling HSTS
 
HTTP Strict Transport Security (HSTS) was enabled to force browsers to only communicate over HTTPS.

<img width="689" height="69" alt="image" src="https://github.com/user-attachments/assets/3a8c599c-e1b1-4134-be7d-6aeda5514d26" />

 
```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```
 
### Disabling Older TLS Versions
 
TLS 1.0 and TLS 1.1 were disabled to improve transport security.
 
```apache
SSLProtocol             all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1

```
 
---
 
## OpenSSL Verification
 
The HTTPS connection was verified using OpenSSL.
 
```bash
openssl s_client -connect owncloud-c.op-bit.nz:443
```
 
**Verification Results:**
 
- TLS 1.2 or higher successfully negotiated
- Valid certificate chain detected
- HTTPS connection verified successfully

**OpenSSL Verification:**
 
<img width="849" height="419" alt="image" src="https://github.com/user-attachments/assets/7ab25426-8780-4d4b-ad74-d9120594e071" />

---
 
## OwnCloud Trusted Domains Configuration
 
Updated the OwnCloud trusted domains configuration to include the HTTPS domain.
 
**Example Configuration:**

Located in the `/var/www/owncloud/config/config.php`
 
```php
 'trusted_domains' =>
  array (
    0 => 'owncloud-c.op-bit.nz',
    1 => 'app-c.oe2.org.nz',
  ),
  'datadirectory' => '/var/www/owncloud/data',
  'overwrite.cli.url' => 'http://owncloud-c.op-bit.nz',
  'dbtype' => 'mysql',
  'version' => '10.15.2.0',
  'dbname' => 'owncloud',
```
 
---
 
## Certificate Renewal Configuration
 
Automatic certificate renewal was configured using Certbot renewal scripts and cron jobs.
 
**Renewal Script:**
 
<img width="566" height="193" alt="image" src="https://github.com/user-attachments/assets/f43c7bb5-3314-4b81-926f-f36ef635764b" />

 
**Cron Job Configuration:**
 
<img width="694" height="210" alt="image" src="https://github.com/user-attachments/assets/6d195b8e-37a6-4896-b5fb-61492002f61f" />
 
**Renewal Test:**
 
The renewal process was tested successfully using:
 
```bash
sudo certbot renew --dry-run
```
 
**Renewal Dry Run:**

<img width="781" height="279" alt="image" src="https://github.com/user-attachments/assets/f92008b1-86fb-45a3-b504-fbffb38790bc" />

 
## Browser Compatibility Testing
 
The HTTPS implementation was tested across multiple platforms and browsers.
 
| Platform | Result |
| --- | --- |
| Windows Desktop Browser | Successful |
| iOS Safari | Successful |
| HTTPS Redirect | Working |
| Browser Warnings | None |
 
**Windows Browser Test:**

<img width="370" height="197" alt="image" src="https://github.com/user-attachments/assets/dfd4d97b-741d-401d-a80d-ef70e476c63b" />
 
**iOS Browser Test**

<img width="490" height="496" alt="Image (16)" src="https://github.com/user-attachments/assets/96ec88f2-641d-436b-a854-4ef3f587f75d" />
 
---
 
## Acceptance Criteria Validation
 
| Requirement | Status |
| --- | --- |
| HTTP redirects to HTTPS | ✅ Complete |
| Valid SSL certificate installed | ✅ Complete |
| No browser warnings | ✅ Complete |
| Trusted domains updated | ✅ Complete |
| TLS 1.2 or higher enforced | ✅ Complete |
| HSTS enabled | ✅ Complete |
| Certificate renewal configured | ✅ Complete |
 
---