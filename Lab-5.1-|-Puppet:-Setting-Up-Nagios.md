Timestamp: 
- 8.25 - 9.58AM, 10.45 - 11.35AM, 6:30PM - 10:30PM 24th March 2026
- 3.04 PM - 4.47 PM - 25th March 2026

## Task 1

Installed the Puppet Nagios Core module and verified the module was installed

<img width="562" height="559" alt="image" src="https://github.com/user-attachments/assets/b7c325df-b746-425f-9076-f6205589ff5e" />

## Task 2

Created the module directory structure

<img width="560" height="164" alt="image" src="https://github.com/user-attachments/assets/cf88520e-d888-48de-a945-f8cd4fc898c9" />


## Task 3

Created the `init.pp`

<img width="552" height="256" alt="image" src="https://github.com/user-attachments/assets/5139a071-fcd3-4921-8d38-bb553cb1bd87" />

## Task 4

Wrote the `install.pp` file

<img width="567" height="518" alt="image" src="https://github.com/user-attachments/assets/7325cb6a-8517-4dc9-96f0-65bca023d257" />


## Task 5

Added the `nagios` module and imported into the management node

<img width="325" height="88" alt="image" src="https://github.com/user-attachments/assets/31e72107-f1ac-44a1-9607-135ff8a17144" />
 
Ran Puppet agent on management machine, failed due to error in the `init.pp`

<img width="565" height="386" alt="image" src="https://github.com/user-attachments/assets/e1a5b3b0-4709-4151-a227-9bdb71393550" />

Used Copilot to format the `install.pp`

<img width="565" height="513" alt="image" src="https://github.com/user-attachments/assets/18163501-a149-469a-aee5-9ab67f56300e" />

- Applied the `install` class and as expected the config and service have not yet been written
- Verified the packages weren't installed
- Verified the `nagios` user wasn't created by the package
- Verified Apache and CGI aren't working
- Verified the Nagios web config wasn't installed by the package

<img width="567" height="563" alt="image" src="https://github.com/user-attachments/assets/c8f03b0b-890f-44a6-b092-12dbee881911" />

1. There was no UID assigned to the `nagios` user

2. Accessed the web URI `http://(mgmt-server-ip)/nagios4` in a browser and could not access the website as expected

<img width="430" height="490" alt="image" src="https://github.com/user-attachments/assets/c138cd64-dd5b-4bab-b22e-21ec9f674d09" />

3. Judging from the output from the Puppet agent, it didn't seem the `a2emod cgi` exec resource was applied


## Task 6

Omitted unused classes from the Nagios `init.pp`

<img width="566" height="303" alt="image" src="https://github.com/user-attachments/assets/6e38ecec-6b20-49b2-84ec-3454cf7e71d9" />

Re-ran the Puppet agent on the management machine to install Nagios

<img width="563" height="413" alt="image" src="https://github.com/user-attachments/assets/434e315b-10da-4607-a59c-e17f16ba4f97" />


Created the Nagios admin password file and verified it was created


<img width="578" height="83" alt="image" src="https://github.com/user-attachments/assets/f4d6bded-b6c9-4116-9875-0fd45960171c" />

<img width="568" height="143" alt="image" src="https://github.com/user-attachments/assets/02a8e65b-650f-47d6-954e-ece3ac842e08" />


## Task 7

Copied the default `nagios.cfg` into the module's files directory using 

<img width="963" height="68" alt="image" src="https://github.com/user-attachments/assets/f2db2d94-203d-4d67-8b93-61f6c22c1fd8" />

Set correct ownership so the Puppet file server can read it

<img width="770" height="25" alt="image" src="https://github.com/user-attachments/assets/707c29b0-b05e-4528-89d0-9188ad823d66" />

Verified the module files tree

<img width="791" height="88" alt="image" src="https://github.com/user-attachments/assets/df80aa8f-1982-4036-a7f8-c2c29016bcf4" />

## Task 8

Created the `config.pp` 

<img width="922" height="1151" alt="image" src="https://github.com/user-attachments/assets/47aa5865-265a-454d-bbb8-e92669db94d5" />

Added back the config class

<img width="694" height="386" alt="image" src="https://github.com/user-attachments/assets/c92b7d75-32c7-43a4-8950-2c6ac7a9b406" />



## Task 9

Ran the Puppet agent - got error due to uncreated service class

<img width="938" height="179" alt="image" src="https://github.com/user-attachments/assets/beedbacd-0ebf-45b2-b6b0-441f774adb26" />

Confirmed `htpasswd.users` exists with correct ownership

<img width="829" height="58" alt="image" src="https://github.com/user-attachments/assets/f229f275-6100-4e86-a911-95fbb0233dd1" />

Confirmed `conf.d` has correct group and mode

<img width="690" height="69" alt="image" src="https://github.com/user-attachments/assets/9947c1d6-b809-49e4-8457-bcb786794e04" />

Checked what Puppet wrote into `ppt_hosts.cfg`

<img width="753" height="65" alt="image" src="https://github.com/user-attachments/assets/698e3b81-4f41-49b1-84c2-550dffe5e5b6" />

Validated the Nagios configuration before starting the service

<img width="907" height="807" alt="image" src="https://github.com/user-attachments/assets/62e1ff04-8369-4668-b697-6868ba98697a" />




--- 
Reflection Questions

1. The output of `cat /etc/nagios4/conf.d/ppt_hosts.cfg`. 

<img width="712" height="252" alt="image" src="https://github.com/user-attachments/assets/12e3b66c-8bc1-4732-aedd-b4eec1a36c09" />

Puppet generated a Nagios host definition block. Yes, the syntax looks like standard Nagios host definition format

2. Ran `sudo nagios4-v /etc/nagios4/nagios.cfg`. 

- This validates the Nagios configuration without starting the daemon. 
- There were no errors 

<img width="243" height="59" alt="image" src="https://github.com/user-attachments/assets/d9329e24-3300-49f1-8c10-cb4b4b964102" />


3. The directory is group owned by puppet because Puppet is the process responsible for writing files into `/etc/nagios4/conf.d`


## Task 10

Write the `service.pp` file

<img width="818" height="267" alt="image" src="https://github.com/user-attachments/assets/f8e1a67f-3b51-4981-ac83-6c967fb8a812" />

## Task 11

Modified permissions of the Nagios config file to have `nagios` as the user owner via the `config.pp`

<img width="461" height="138" alt="image" src="https://github.com/user-attachments/assets/60b04213-d45a-473e-9007-475dab205fa6" />

- Validated the Nagios config file, still ran into permissions issues
- Manually updated config file permissions

<img width="650" height="448" alt="image" src="https://github.com/user-attachments/assets/39fab059-33a9-423a-b16a-af10a5b4e633" />

Updated permissions of correct file (Puppet hosts config)

<img width="565" height="72" alt="image" src="https://github.com/user-attachments/assets/563717f3-4aeb-4f25-810a-4f3b55da9319" />

Updated permissions of file using `chmod` to give group and others read access

<img width="580" height="46" alt="image" src="https://github.com/user-attachments/assets/532038db-3f8e-4b49-b354-43e33668c2ab" />

Re-validated the config file, Nagios still appeared to be offline, permissions issues were still a problem

<img width="766" height="658" alt="image" src="https://github.com/user-attachments/assets/f0910196-b71b-46cd-81b1-9f640b756d4a" />

Set the permissions of the Nagios config directory to have the `nagios` user as the owner

<img width="541" height="97" alt="image" src="https://github.com/user-attachments/assets/3173fd43-f7ef-4222-a069-c06ea0ae9f18" />

Pasted the last 10 lines of the Nagios log file and got indication Nagios successfully read the config file

<img width="691" height="403" alt="image" src="https://github.com/user-attachments/assets/866bdd80-a2b6-416a-84d7-b5741795c8a0" />

Verified the `nagios4` service was successfully running

<img width="765" height="465" alt="image" src="https://github.com/user-attachments/assets/a9b57034-e6fb-4209-a754-5d49411c9716" />


## Task 12

Checked Apache is enabled

<img width="519" height="99" alt="image" src="https://github.com/user-attachments/assets/3f0c589d-6ad6-40bd-ad06-1d1aead4c0b1" />



Checked Nagios Apache configuration is enabled

<img width="708" height="102" alt="image" src="https://github.com/user-attachments/assets/01eaea36-bcde-4fd8-8bd6-7a366d744049" />

Checked Apache error logs 

<img width="967" height="347" alt="image" src="https://github.com/user-attachments/assets/e3bc4f56-d169-405c-ba2e-4113808db419" />

**Changed the owner of `/etc/nagios4/htpasswd.users` to root and updated permission

<img width="757" height="226" alt="image" src="https://github.com/user-attachments/assets/24153feb-c83a-4c51-9af1-e917f45fb4f4" />



## Task 13

Showed current host status via the Nagios command-line status tool

<img width="894" height="164" alt="image" src="https://github.com/user-attachments/assets/a6bc7999-ab12-4d2d-9d88-0be19cac51a4" />

Watched the Nagios log in real time to see checks happening

<img width="930" height="786" alt="image" src="https://github.com/user-attachments/assets/5eebe5ca-d2a0-42c2-9573-dcf5035145d5" />

### Troubleshooting on the web interface

403 Forbidden Error when accessing pages such as the 'Hosts' page

<img width="816" height="674" alt="image" src="https://github.com/user-attachments/assets/84ada571-8740-41ca-9873-35ee66289840" />

Viewed in the Apache error log that my client IP was being blocked by the Nagios server
`sudo tail -20 /var/log/apache2/error.log`

<img width="572" height="369" alt="image" src="https://github.com/user-attachments/assets/49af8281-a7dd-4d69-a767-f7ac3d1d395f" />

The `Require ip` block in the Nagios CGI file (`/etc/apache2/conf-available/nagios4-cgi.conf`) was changed to `Require all granted` to allow all IPs

The web UI of Nagios improved after that fix

<img width="472" height="581" alt="image" src="https://github.com/user-attachments/assets/ea4f0261-4df2-45e1-8413-fc1708986bd1" />

Database appeared to be offline

<img width="1289" height="319" alt="image" src="https://github.com/user-attachments/assets/0eae6c68-5483-44f7-be93-7a2841987560" />

Verified local DNS entries on both the management and database machines

<img width="941" height="644" alt="image" src="https://github.com/user-attachments/assets/4636d99e-4e5a-4c37-9f93-f5ef58054916" />

Verified both machines could ping each other via their local DNS names

<img width="944" height="653" alt="image" src="https://github.com/user-attachments/assets/4a160255-6cc9-4153-8eda-a7845b2009a5" />

Explored the CGI Nagios Apache config file `/etc/apache2/conf-available/nagios4-cgi.conf`
Found that the address of the database was set to the public IP, which the management server couldn't ping

<img width="464" height="232" alt="image" src="https://github.com/user-attachments/assets/4af3524e-72f8-43cb-89c0-72440a980004" />

The 'address' line was totally omitted from the 'host' block

Database appeared to be **up** and **running**

<img width="2089" height="843" alt="image" src="https://github.com/user-attachments/assets/061b167d-a38f-467b-a014-1c767796810a" />


---

Reflection Questions 

1. The database server appears on the Nagios web interface and its status is **up**

2. After clicking on the `db-c` in the host list, Nagios displayed its state information. The last result for the check was	**03-25-2026 04:12:13**

<img width="962" height="566" alt="image" src="https://github.com/user-attachments/assets/196424e9-a93a-43f0-a3a5-57d2d6eb58bf" />


3.Running this command `/var/log/nagios4/nagios.log` didn't show an active host but this was the output:


<img width="929" height="226" alt="image" src="https://github.com/user-attachments/assets/794d7f80-3847-492a-aa6b-0f66eed1ee51" />

**Status codes and their meanings** 

- Up: the host is reachable and responded

- Down: the host is unreachable and didn’t respond

- Soft: there is a temporary failure

- Hard: there's a confirmed failure

4. Stopping `MariaDB` on the database server would not change the host status in Nagios, it would still show as **up** because host checks only test ping reachability
