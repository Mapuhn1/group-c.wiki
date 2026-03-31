## Timestamp: 
- 31st March 2026
  - 8:25AM - 9:55AM
  - 10:00AM - 11.09AM
  - 8:15PM - 8:30PM

> [!NOTE]
[Ticket 59](https://request.op-bit.nz/Ticket/Display.html?id=59)

## Task 1

Verified current Nagios hosts

<img width="629" height="442" alt="image" src="https://github.com/user-attachments/assets/2a65c6b7-f7c1-425b-8452-b514c34b3108" />

There are 2 hosts, the database and the management server

The app and the backup machines are the missing Nagios hosts

## Task 2

Added backup and app machines as Nagios host

<img width="468" height="445" alt="image" src="https://github.com/user-attachments/assets/b97d1978-f50d-41bf-bd0a-d083e4cadd7e" />

> _Look at the four nagios_host blocks above. Every one is identical except for the hostname_
> _and alias. In software engineering this violates the DRY (Don’t Repeat Yourself)_
> _principle. What problems could arise if you had 20 hosts and needed to change_
> _notification_interval from 30 to 15?_

If there were 20 hosts and a single variable such as `notification_interval` were changed, you would have to repeat that change for every other host.


## Task 3

Wrote a new manifest 

<img width="853" height="449" alt="image" src="https://github.com/user-attachments/assets/2df98c37-6cae-4e2e-99dc-251f31bc24a3" />

Replaced the verbpse clocks 

<img width="827" height="413" alt="image" src="https://github.com/user-attachments/assets/6ce712f9-4bda-48b3-b95f-1976df3e6778" />

Validated the `monitored_host.pp` and `config.pp` successfully with `sudo puppet parser validate $MODPATH/nagios/manifests/monitored_host.pp` and 
`sudo puppet parser validate $MODPATH/nagios/manifests/config.pp`

Confirmed all four hosts appear in the generated config

<img width="848" height="185" alt="image" src="https://github.com/user-attachments/assets/87bd0613-fcd8-4c5e-b59d-04de9592b85f" />

Validated Nagios understands the config

<img width="925" height="499" alt="image" src="https://github.com/user-attachments/assets/92d96826-34fb-4969-a62c-5de14db06b5c" />

## Task 4

Added host groups to the `config.pp`

<img width="633" height="410" alt="image" src="https://github.com/user-attachments/assets/6592b439-717f-42d1-887a-18b946c7bfbd" />

Applied and verified the new config

<img width="651" height="567" alt="image" src="https://github.com/user-attachments/assets/d029471d-90e2-4b02-a69c-7f3383dbcadd" />

Verified the host groups file was created, and viewed the host groups
Couldn't open `ppt_hostgroups.cfg` due to permissions

<img width="647" height="538" alt="image" src="https://github.com/user-attachments/assets/146addc5-8852-4417-924c-280f8c27206a" />

## Task 5

Tested SSH checks against each host

<img width="877" height="191" alt="image" src="https://github.com/user-attachments/assets/484b7d62-f32e-48fb-aa25-60d0cd583958" />

Ran TCP port check for MariaDB and HTTP service check on management machine

<img width="1022" height="127" alt="image" src="https://github.com/user-attachments/assets/b23bbc3d-25a1-4fee-b1f5-5a7a3648e94c" />

Tested the MariaDB specific plugin
<img width="953" height="370" alt="image" src="https://github.com/user-attachments/assets/32319bd3-6148-4544-bf31-d3c0162e141a" />

## Task 6

Applied SSH service check to the entire SSH servers

<img width="808" height="288" alt="image" src="https://github.com/user-attachments/assets/88ebfde4-b6e3-4f06-b0fc-4d65a79e4e1d" />

## Task 7

SSHed on the database server and created a dedicated Nagios user

<img width="710" height="285" alt="image" src="https://github.com/user-attachments/assets/4a15adcb-1fae-4da8-b622-f666482bb79e" />

Tested the `check_mysql` plugin on the management machine manual

<img width="950" height="117" alt="image" src="https://github.com/user-attachments/assets/c3e229d8-3af4-4230-9a76-8eeebb37d271" />

Added `nagios` user to `resource.cfg`

<img width="488" height="84" alt="image" src="https://github.com/user-attachments/assets/1b89775b-cff5-438c-847c-9ee44c6ef35c" />

Changed permissions of the `resource.cfg`

<img width="577" height="68" alt="image" src="https://github.com/user-attachments/assets/f180d0ba-5782-4bd1-8b99-1ce15f317855" />

Declared the MariaDB service in Puppet

<img width="645" height="279" alt="image" src="https://github.com/user-attachments/assets/46c80096-7c5a-4396-be12-e918252b4b43" />

## Task 8

Added HTTP/HTTPS service check on management server

<img width="644" height="236" alt="image" src="https://github.com/user-attachments/assets/b4f27bc2-3e0c-4fb5-a8f3-2236fa21f0ee" />

Found syntax error in `config.pp`

<img width="649" height="66" alt="image" src="https://github.com/user-attachments/assets/ed15204f-6a79-409a-a609-dee6c57bb6de" />

Added missing comma after `check_command` variable in `nagios_service`

<img width="635" height="136" alt="image" src="https://github.com/user-attachments/assets/b2746961-f284-4d9c-8223-e3313ac96ba7" />

Validated and applied the Puppet config

<img width="642" height="539" alt="image" src="https://github.com/user-attachments/assets/040d4a13-102c-4440-98e9-a77a6607948b" />

Verified all three service definitions were written

<img width="636" height="954" alt="image" src="https://github.com/user-attachments/assets/50f5f8d4-2476-4fc4-bcbd-c0572b3c10f5" />

_How does_
_Nagios represent a service applied to a host group vs one applied to a specific host?_

Nagios distributes a service applied to a group across its members. Whereas a host-specific service is just applied to that host

<img width="646" height="114" alt="image" src="https://github.com/user-attachments/assets/bf1be56f-72cd-47e0-808f-b2fa390932c6" />

## Task 9

Verified all 4 hosts were showing as `UP` and running on the Nagios web interface

<img width="695" height="514" alt="image" src="https://github.com/user-attachments/assets/6d9e6267-f76a-4e50-aed3-c3a43cc6aa55" />

Displayed details of services on each individual machine

<img width="698" height="687" alt="image" src="https://github.com/user-attachments/assets/a0136c45-4537-48e9-925f-6099e313520f" />

There are 4 SSH service instances, one per machine.

> _What status does the MariaDB check show? If it shows CRITICAL or UNKNOWN,_
> _paste the output from the “Status Information” column — this tells you exactly why it_
> _failed. How does this compare to your manual check_mysql test?_

Compared to the `check_mysql` plugin, the 'Status Information` tab on Nagios, explicitly labels status and what could be going wrong.

> _What does the HTTPS check show? Is the Nagios web interface correctly returning_
> _HTTP 401? What would a status of CRITICAL on this check tell an on-call engineer?_

A CRITICAL status for the HTTPS check would show that the Nagios web interface is not reachable over HTTPS.

Had to change bind address of database to accept any address attached to the database

<img width="658" height="396" alt="image" src="https://github.com/user-attachments/assets/1755b799-ec7d-498c-8f3b-b882f6358814" />

Installed MariaDB client on the management system

<img width="628" height="461" alt="image" src="https://github.com/user-attachments/assets/8c06f5be-c918-458d-80c2-4d353a9db0f9" />

Logged into database server via management server using dedicated `nagios` user

<img width="639" height="204" alt="image" src="https://github.com/user-attachments/assets/16fb160b-cd75-44af-846c-2e8c029cb26d" />

Tested `check_mysql` plugin again

<img width="673" height="184" alt="image" src="https://github.com/user-attachments/assets/78771235-a763-4d09-8147-425e7fff5ea3" />

Went onto management machine and edited MariaDB config file, after realizing I shouldn't have manually done it on the database machine

<img width="606" height="509" alt="image" src="https://github.com/user-attachments/assets/4b23a3f6-748e-46d7-82e5-10025de9fd22" />

Applied changes to database from the management server by running the Puppet agent

<img width="751" height="317" alt="image" src="https://github.com/user-attachments/assets/c16ba648-4338-49fc-b268-79abd73729c2" />

- Enabled `ufw` firewall
- Add inbound rule to allow MariaDB traffic from just the management server
- Enabled `ufw`

<img width="645" height="304" alt="image" src="https://github.com/user-attachments/assets/26920d87-50c3-4692-8c68-095ea87f1402" />

Remoted into the database from the management machine

<img width="773" height="191" alt="image" src="https://github.com/user-attachments/assets/0d4b01b7-daab-46cb-aa13-bf102ffe4941" />

> [!WARNING]
> - Note the missing the allow rule for allowing all inbound **SSH** connections to the database.
> - Enabling the `ufw` firewall blocks all inbound connections by default, as a result **SSH**'ing into the database was **not** possible.
> - Adding the rule and refreshing `ufw` can be accomplished with this command:
> ```bash
> sudo ufw allow 22/tcp ; sudo ufw reload
> ```
