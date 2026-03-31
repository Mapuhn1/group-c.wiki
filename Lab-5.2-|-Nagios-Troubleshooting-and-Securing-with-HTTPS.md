## Timestamp: 
- 26th March 2026
  - 8:25AM - 9:55AM
  - 10:00AM - 11.09AM
  - 6.16PM - 6.39PM
  - 8:15PM - 8:30PM

> [!NOTE]
[Ticket 59](https://request.op-bit.nz/Ticket/Display.html?id=59)

## Task 1

Checked the service states 

<img width="929" height="211" alt="image" src="https://github.com/user-attachments/assets/fc5d6a1c-6964-4955-ac2f-ae735cdd4c6a" />

Checked the current file permissions in `nagios4` directory

<img width="733" height="288" alt="image" src="https://github.com/user-attachments/assets/d28a288d-1775-464c-8afd-eb8ad4d6b842" />

Checked puppet module state 

<img width="936" height="312" alt="image" src="https://github.com/user-attachments/assets/c3daef01-47de-4122-ad33-3a83b6efeb4b" />


Loaded the `apache` modules

<img width="904" height="220" alt="image" src="https://github.com/user-attachments/assets/d34a426b-7ddb-4257-84f5-71f825189979" />

## Task 2

Added SSH and HTTP service checks for the database machine

<img width="501" height="533" alt="image" src="https://github.com/user-attachments/assets/41554491-8cb5-4ece-85af-473e2aa25cf1" />

Validated config before applying and ran the Puppet agent on the management machine

<img width="493" height="451" alt="image" src="https://github.com/user-attachments/assets/1938119f-3098-4824-be3e-f15c2777aaf9" />

Verified the services file was created

<img width="506" height="340" alt="image" src="https://github.com/user-attachments/assets/311d9228-3636-4ee8-a4fa-3a516c0c9dae" />

Validated the complete Nagios config

<img width="501" height="421" alt="image" src="https://github.com/user-attachments/assets/3c22f78e-a8f4-43ff-b9f7-88d6370f0feb" />

Manually tested the SSH check plugin

<img width="506" height="46" alt="image" src="https://github.com/user-attachments/assets/9502e5de-9510-45cc-92b5-db783b8d5ff9" />

Viewed `nagios` logs to find that the services config file couldn't be accessed by Nagios

<img width="650" height="369" alt="image" src="https://github.com/user-attachments/assets/58dd73da-c8ca-492e-a69f-60095d92ada8" />

Manually changed permissions of the `/etc/nagios4/conf.d/ppt_services.cfg` and viewed the Nagios once again

<img width="656" height="433" alt="image" src="https://github.com/user-attachments/assets/4e438816-48ec-4b64-bb80-c47488e813f1" />

Viewed services on the Nagios web interface

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/5478ae88-a0b2-4032-bb03-1734c6ed96e4" />

Stopped the SSH service on the database machine

<img width="568" height="351" alt="image" src="https://github.com/user-attachments/assets/870fe404-f333-46c9-bf11-372cee5c7eab" />

SSH service on the database machine still showed as up OK on the Nagios web interface

<img width="371" height="178" alt="image" src="https://github.com/user-attachments/assets/95c8d621-75c0-4681-a5db-d6a5e14b5a7b" />

Added line to Nagios Puppet config file to check for changes every 2 minutes

<img width="409" height="219" alt="image" src="https://github.com/user-attachments/assets/f91b1422-f808-4856-91f0-7d672118ec9e" />

Checked for SSH critical alert in the Nagios logs

<img width="659" height="40" alt="image" src="https://github.com/user-attachments/assets/b9564755-4cd6-4019-b1a3-43707e85781f" />



## Task 3

Confirmed the domain resolves publicly after assigning the domain name to a `GROUP_DOMAIN`

<img width="566" height="211" alt="image" src="https://github.com/user-attachments/assets/3e2d86c7-2d96-4f67-8ac7-abfc4c88cfb5" />

Confirmed the server public IP matches what DNS returns

<img width="418" height="56" alt="image" src="https://github.com/user-attachments/assets/23bdce0f-047a-4efb-8566-224c8efda7cf" />

- The `dig $GROUP_DOMAIN +short` and `curl -s ifconfig.me` commands confirmed that the IP addresses match


## Task 4

Installed the `puppetlabs-stdlib` module

<img width="658" height="108" alt="image" src="https://github.com/user-attachments/assets/26756a62-88e5-480d-a977-49dc10566567" />

Added `ServerName` to the Apache 2 config file inside the Nagios Puppet config file

<img width="467" height="142" alt="image" src="https://github.com/user-attachments/assets/9e17a47b-3758-4ca3-a541-abbe2dd3c046" />

## Task 5

Ran the Puppet agent to apply changes and installed `certbot`

<img width="648" height="459" alt="image" src="https://github.com/user-attachments/assets/a1710654-5ebd-44ec-9429-70ce27361b34" />

<img width="654" height="99" alt="image" src="https://github.com/user-attachments/assets/eacd8869-3ec5-49fb-ae68-9a9096004bb4" />

<img width="565" height="245" alt="image" src="https://github.com/user-attachments/assets/27a6d0f6-6b0a-4547-8376-974f1e03a333" />

## Task 6

Performed a dry run of obtaining the SSL certificate

<img width="597" height="198" alt="image" src="https://github.com/user-attachments/assets/2c382f9f-ff04-4393-b744-5c041cf1dd45" />

Obtained the real certificate

<img width="938" height="743" alt="image" src="https://github.com/user-attachments/assets/a4b3a2b0-135f-44a3-9d92-6f2d6f97f233" />


Verfied the certifactes were issued 

<img width="856" height="283" alt="image" src="https://github.com/user-attachments/assets/e4f3261b-b65b-4182-b10a-7074bd762e87" />

Tested HTTP redirects to HTTPS

<img width="654" height="127" alt="image" src="https://github.com/user-attachments/assets/e87d6d9e-bf8a-4abf-88a0-4688958c7c11" />

Tested HTTPS login page is enforced

<img width="867" height="132" alt="image" src="https://github.com/user-attachments/assets/13477718-3553-4c73-a2eb-ef196cc1a454" />


Opened a browser and navigated to `https://group-c.op-bit.nz/nagios4`

<img width="751" height="310" alt="image" src="https://github.com/user-attachments/assets/7e12cb16-de6e-49aa-83dd-f6ee1929c2f5" />

- The browser address bar shows a padlock icon with no warnings
- A login prompt appeared before any content
- After logging in, the Nagios home page loaded

## Task 7

Added certbot renewal timer to Nagios service config file

<img width="571" height="322" alt="image" src="https://github.com/user-attachments/assets/18a57d16-ae34-45a9-9c0f-dd224dd30ab4" />

<img width="559" height="352" alt="image" src="https://github.com/user-attachments/assets/9091c7a9-f3f1-42af-83fc-ea02b858d2e2" />

- Verified timer is active
- Checked the next scheduled certificate renewal
- Tested the renewal process by performing a dry run

<img width="649" height="464" alt="image" src="https://github.com/user-attachments/assets/221e20e4-c18c-4f3c-8889-e6866796b25e" />

## Deliverables

`curl`ed the login page, 401 Unauthorized error returned

<img width="597" height="103" alt="image" src="https://github.com/user-attachments/assets/0123a737-88b3-4695-b253-c0d37043930b" />

Verified our domain name resolved to our management machine's public IP

<img width="403" height="67" alt="image" src="https://github.com/user-attachments/assets/84705ad3-7975-49d4-a297-b24d9988c6c3" />

Certbot dry run

<img width="489" height="54" alt="image" src="https://github.com/user-attachments/assets/e9e299a2-cf2c-48ff-b61c-56e406fa2533" />

<img width="649" height="368" alt="image" src="https://github.com/user-attachments/assets/944e4538-cb86-455b-b17d-b91afb7f32fd" />

Displayed certificate details

<img width="645" height="116" alt="image" src="https://github.com/user-attachments/assets/6e96c323-827d-4cf7-8425-d0ab490cec57" />

Showed evidence of 301 redirect when trying to access the Nagios interface via HTTP

<img width="643" height="118" alt="image" src="https://github.com/user-attachments/assets/ad725a12-db96-4be4-a070-26b19d69e0e7" />



