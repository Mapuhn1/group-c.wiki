## Task 1

- Verified Puppet server is healthy and running
- Verified `rsyslog` is already installed and running
- Created the module directory tree for `rsyslog`
- Printed and verified the directory structure
- Verified `rsyslog` wasn't listening on any ports using the `ss` command

<img width="647" height="511" alt="image" src="https://github.com/user-attachments/assets/328fcbde-a492-4845-9516-ad6da5f388bd" />

## Task 2

- Created the `init.pp` for the 'logging' module with command:
`sudo nano $MODPATH/logging/manifests/init.pp`

<img width="646" height="221" alt="image" src="https://github.com/user-attachments/assets/6430a6b0-e81c-4a82-83d7-702ba1fb0311" />

## Task 3

- Created `config.pp` with:
`sudo nano $MODPATH/logging/manifests/config.pp`

<img width="642" height="472" alt="image" src="https://github.com/user-attachments/assets/62ec2441-12f7-4e08-a612-fe1585d30af7" />

> NOTE:

Changed to correct hostname: `mgmt-c`

<img width="650" height="156" alt="image" src="https://github.com/user-attachments/assets/1fa332a0-9261-4b93-afdb-99ccaf198329" />


## Task 4

- Created `service.pp` file with:
`sudo nano $MODPATH/logging/manifests/service.pp`

<img width="643" height="177" alt="image" src="https://github.com/user-attachments/assets/4a374a40-9036-4fb3-b8d6-0ac644ee7ae6" />

## Task 5

Wrote the rsyslog ERB template

<img width="958" height="556" alt="image" src="https://github.com/user-attachments/assets/fa7f803f-1121-4e69-a6b7-91433ff81378" />


## Task 6

Added the logging class to the common class

<img width="963" height="563" alt="image" src="https://github.com/user-attachments/assets/83a5cd41-e0bf-47f9-a11c-e1c438e8aa90" />


## Task 7

Applied logging module to management server

<img width="941" height="427" alt="image" src="https://github.com/user-attachments/assets/95aa0634-70e5-4f66-9a0d-ce39349d5568" />

Re-applied the module changes after changing the hostname in the `config.pp` file

<img width="648" height="357" alt="image" src="https://github.com/user-attachments/assets/e27d240f-b1d5-4f80-837c-2ec0bc740bcf" />


## Task 8

## Task 9