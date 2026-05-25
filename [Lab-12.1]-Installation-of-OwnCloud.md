## Task 1: Created a dedicated database and least-privilege user

Logged into MYSQL database as root

<img width="544" height="641" alt="image" src="https://github.com/user-attachments/assets/68489ccf-be75-4e0e-a534-b84eca1d4d12" />

Created the database and the dedicated database user

<img width="544" height="285" alt="image" src="https://github.com/user-attachments/assets/aba02ae0-086b-48e4-b0a9-acc1ed17f5a2" />

## Task 2: Make sure MariaDB listens for app-c, not just localhost

Updated the bind address to db-c's private address

<img width="393" height="31" alt="image" src="https://github.com/user-attachments/assets/c298fef4-ac97-4776-b4b2-fb4a021dfed6" />

Restarted MariaDB

<img width="551" height="21" alt="image" src="https://github.com/user-attachments/assets/725f1486-d5cd-4268-b73a-7033035a3da9" />


## Task 3: Prove app-c can reach the database before touching the web tier

- Installed MariaDB client on the app machine

<img width="671" height="546" alt="image" src="https://github.com/user-attachments/assets/ed39d538-2a02-4268-9f69-b28bf90f57a1" />

- Tested database connection from the app machine, connection was hanging

<img width="671" height="546" alt="image" src="https://github.com/user-attachments/assets/5a8ea2e3-c714-4994-bc7b-0b5a64595f06" />

Recreated database user and the database again

<img width="410" height="272" alt="image" src="https://github.com/user-attachments/assets/2705e020-06c1-4756-bbf4-0907e4660d7a" />

## Task 4: Install PHP 7.4 with all extensions OwnCloud requires

## Task 5: Adjust PHP memory, upload, and post limits for OwnCloud

## Task 6: Install Apache and enable require modules

## Task 7: Add the repository and its signing key

## Task 8: Create the OwnCloud virtual host configuration

## Task 9: Ensure the web server owns all OwnCloud files

## Task 10: Open OwnCloud and complete the wizard

## Task 11: Check the installation using OwnCloud's command-line tool

## Task 12: Verify the installation works end-to-end