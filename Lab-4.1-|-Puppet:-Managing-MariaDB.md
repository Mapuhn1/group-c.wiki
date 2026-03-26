> [!NOTE]
- [Ticket 35](https://request.op-bit.nz/Ticket/Display.html?id=35)

- Time stamps: 
  - 17 March 2026 8:17 AM - 9:55 AM
  - 17 March 2026 11:25 AM - 11:34 AM

## Task 1: Verify prerequisites and create the module structure

- Verified Puppet server was still online
- Created the directory structure for the MariaDB module
- Verify the directory structure has been created

<img width="636" height="437" alt="image" src="https://github.com/user-attachments/assets/0c6e96cc-ec5e-4a5e-82b7-c6bcdb90f1a0" />

## Task 2: Write init.pp — the module entry point

- Created the maria entry point file `init.pp`

<img width="680" height="266" alt="image" src="https://github.com/user-attachments/assets/b12c29ed-2ae7-4371-adf1-50ff01118235" />

## Task 3: Write install.pp

- Wrote the `install.pp` that installs the mariaDB server package

<img width="713" height="228" alt="image" src="https://github.com/user-attachments/assets/683ac4c0-258e-43a0-ab45-8db6595e8a47" />

## Task 4: Write config.pp

- Wrote the `config.pp` file that deploys the mariaDB server config file

<img width="713" height="228" alt="image" src="https://github.com/user-attachments/assets/8a2aaa29-70d7-4071-b206-27f93a1cb1c6" />


## Task 5: Write service.pp

- Wrote the `service.pp` that ensures mariaDB is running and enabled at boot

<img width="697" height="186" alt="image" src="https://github.com/user-attachments/assets/4c10834e-9951-46fb-a2da-774d530dd1da" />

## Task 6: Create the 50-server.cnf configuration file

- Downloaded the MariaDB server configuration file

<img width="608" height="425" alt="image" src="https://github.com/user-attachments/assets/1cc767d9-83e6-430c-9525-67c8bc843568" />

- Moved the configuration file to the `mariadb.conf.d` directory

<img width="626" height="325" alt="image" src="https://github.com/user-attachments/assets/84319330-9bad-4c18-8690-128f1adbccf0" />

- Set ownership of the MariaDB files directory to be fully owned by the dedicated Puppet user
- Verified the full module tree

<img width="613" height="222" alt="image" src="https://github.com/user-attachments/assets/beb1d360-76b3-4011-9c80-3688a5d590d1" />

- Validated all four MariaDB manifests and all proved to be valid

<img width="613" height="273" alt="image" src="https://github.com/user-attachments/assets/9166a21d-8617-469b-9dd2-8472f918acbc" />

## Task 7: Add the mariadb module to db-x in site.pp

- Added the mariaDB module to the `db-c` in `site.pp` on the management server

<img width="725" height="474" alt="image" src="https://github.com/user-attachments/assets/c562464c-d30b-4efc-94b1-37c78c3c553c" />


## Task 8: Run the Puppet agent on db-x

- Ran the puppet agent on `db-c` using `sudo puppet agent --no-daemonize --verbose --onetime`

<img width="942" height="253" alt="image" src="https://github.com/user-attachments/assets/52d5674c-88ca-4b75-af9f-e2180c13732b" />


## Task 9: Verify the MariaDB service and version

- Checked the service status using the `sudo systemctl status mariadb --no-pager`

<img width="941" height="475" alt="image" src="https://github.com/user-attachments/assets/508c5c2c-274f-4355-8a06-36a55778dbb1" />


- Confirmed the installed version `mariadb --version`

<img width="699" height="53" alt="image" src="https://github.com/user-attachments/assets/899283a2-16a9-4292-a9f0-67fec320abff" />


- Confirmed the socket and port are listening using `sudo ss -tlnp | grep mariadb`

<img width="670" height="44" alt="image" src="https://github.com/user-attachments/assets/e568a815-ef37-4131-bd3b-0f6edcd88c6c" />


- Checked the MariaDB startup logs using `sudo journalctl -u mariadb -n 20`

<img width="941" height="306" alt="image" src="https://github.com/user-attachments/assets/7bcaff08-b89e-413f-b307-d2805ffe19fb" />

## Task 10: Connect to MariaDB and run verification queries

- On the database machine I connected as the `root` user in MariaDB using `sudo`
- Displayed MariaDB version and current time

<img width="590" height="303" alt="image" src="https://github.com/user-attachments/assets/4aacef14-fc4a-45c4-9ef4-369689a95e86" />

- Listed all databases

<img width="362" height="172" alt="image" src="https://github.com/user-attachments/assets/e0288d01-739c-4bb8-9f4f-b096c7bb3b6c" />

> System databases are:
- `mysql`
- `information_schema`
- `performance_schema`

- Displayed all users, and authentication plugins

<img width="578" height="173" alt="image" src="https://github.com/user-attachments/assets/485a0299-2826-4456-8cc0-d6fd92947cf4" />

> Number of users: 3, No anonymous users

- Showed the current connect information and then exited MariaDB

<img width="680" height="413" alt="image" src="https://github.com/user-attachments/assets/bc8b3b90-95b6-4c3a-a84a-81cec1f6c776" />

> Note: `unix_socket` authentication is more secure for the `root` user because it relies on the operating system's user credentials instead of password, which can easily be forgotten or stolen. This method limits database access by mitigating unauthorized access through password attacks.

## Task 11: Simulate configuration drift and observe Puppet repair it

- Manually stopping the MariaDB service on the database machine and verified status
<img width="742" height="172" alt="image" src="https://github.com/user-attachments/assets/9fc33d00-64a8-4d78-9e96-76c18c5b1dcb" />

- Ran the Puppet agent on the database machine

<img width="931" height="320" alt="image" src="https://github.com/user-attachments/assets/849bf252-d656-4ead-9905-8659aa48f788" />

- Verified the MariaDB service was running again

<img width="952" height="402" alt="image" src="https://github.com/user-attachments/assets/ea596775-aaac-46a4-9355-5589b8b78675" />

- Modified the config file directly on the database machine and changed the max connections from 100 to 500

<img width="905" height="302" alt="image" src="https://github.com/user-attachments/assets/c17aefbc-ad0e-40cd-bac4-56d1ae34a855" />

- Ran the puppet agent and verified the config was restored and the MariaDB service was restarted

<img width="841" height="613" alt="image" src="https://github.com/user-attachments/assets/05ca3e0e-f3cf-4962-af13-3bab41379e0c" />

- Proof of idempotency by running Puppet Agent a second time after updating MariaDB config on database server

<img width="717" height="642" alt="image" src="https://github.com/user-attachments/assets/0215278e-e3d2-4d35-aeac-9d843125b079" />

<img width="506" height="227" alt="image" src="https://github.com/user-attachments/assets/a8e94dcb-5f31-4a53-8755-bfcfd4bdd353" />

### Reflection Question

> _Consider a real-world scenario: a DBA manually increases max_connections to cope_
_with a load spike at 2 AM. The next Puppet run at 3 AM reverts it. What processes or_
_Puppet features would you use to prevent this while still managing the config file with_
_Puppet?_

You could handle this by giving the DBA a simple way to pause Puppet during an emergency so their change doesn’t get overwritten right away. Teams often do this by temporarily disabling Puppet or using a small “override” setting that tells Puppet to skip that one database value until things calm down. This keeps Puppet in control overall while still letting the DBA fix urgent problems when they happen.