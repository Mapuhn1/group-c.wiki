## Task 1

Verified current Nagios hosts

<img width="629" height="442" alt="image" src="https://github.com/user-attachments/assets/2a65c6b7-f7c1-425b-8452-b514c34b3108" />

There are 2 hosts, the database and the management server

The app and the backup machines are the missing Nagios hosts

## Task 2

Added backup and app machines as Nagios host

<img width="468" height="445" alt="image" src="https://github.com/user-attachments/assets/b97d1978-f50d-41bf-bd0a-d083e4cadd7e" />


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
## Task 5
## Task 6
## Task 7
## Task 8
## Task 9