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
## Task 8
## Task 9