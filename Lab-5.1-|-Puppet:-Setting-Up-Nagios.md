Timestamp: 
- 8.25 - 9.58AM, 10.45 - 11.35AM 24th March 2026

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

## Task 8

## Task 9

## Task 10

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

## Task 13