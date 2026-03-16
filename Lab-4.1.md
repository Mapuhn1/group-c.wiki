## Task 1

- Verified Puppet server was still online
- Created the directory structure for the MariaDB module
- Verify the directory structure has been created

<img width="636" height="437" alt="image" src="https://github.com/user-attachments/assets/0c6e96cc-ec5e-4a5e-82b7-c6bcdb90f1a0" />

## Task 2

## Task 3

## Task 4

## Task 5

## Task 6

- Downloaded the MariaDB server configuration file

<img width="608" height="425" alt="image" src="https://github.com/user-attachments/assets/1cc767d9-83e6-430c-9525-67c8bc843568" />

- Moved the configuration file to the `mariadb.conf.d` directory

<img width="626" height="325" alt="image" src="https://github.com/user-attachments/assets/84319330-9bad-4c18-8690-128f1adbccf0" />

- Set ownership of the MariaDB files directory to be fully owned by the dedicated Puppet user
- Verified the full module tree

<img width="613" height="222" alt="image" src="https://github.com/user-attachments/assets/beb1d360-76b3-4011-9c80-3688a5d590d1" />

- Validated all four MariaDB manifests and all proved to be valid

<img width="613" height="273" alt="image" src="https://github.com/user-attachments/assets/9166a21d-8617-469b-9dd2-8472f918acbc" />

## Task 7

## Task 8

## Task 9

- Checked the service status using the `sudo systemctl status mariadb --no-pager`

<img width="941" height="475" alt="image" src="https://github.com/user-attachments/assets/508c5c2c-274f-4355-8a06-36a55778dbb1" />


- Confirmed the installed version `mariadb --version`

<img width="699" height="53" alt="image" src="https://github.com/user-attachments/assets/899283a2-16a9-4292-a9f0-67fec320abff" />


- Confirmed the socket and port are listening using `sudo ss -tlnp | grep mariadb`

<img width="670" height="44" alt="image" src="https://github.com/user-attachments/assets/e568a815-ef37-4131-bd3b-0f6edcd88c6c" />


- Checked the MariaDB startup logs using `sudo journalctl -u mariadb -n 20`

<img width="941" height="306" alt="image" src="https://github.com/user-attachments/assets/7bcaff08-b89e-413f-b307-d2805ffe19fb" />

## Task 10

## Task 11
