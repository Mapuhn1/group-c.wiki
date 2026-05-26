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

Recreated the database user and database once more

<img width="337" height="358" alt="image" src="https://github.com/user-attachments/assets/d28e560d-d5d6-49d4-84d2-8640f2be6209" />

Added firewall rule to allow only inbound traffic from the app machine to the database

<img width="316" height="399" alt="image" src="https://github.com/user-attachments/assets/3f84f9db-5064-4e12-8419-7a2c82757a36" />

Successfully managed to get into the database

<img width="340" height="552" alt="image" src="https://github.com/user-attachments/assets/05504fd1-9a79-40aa-a549-1eb7a5ff072f" />



## Task 3: Prove app-c can reach the database before touching the web tier

- Installed MariaDB client on the app machine

<img width="671" height="546" alt="image" src="https://github.com/user-attachments/assets/ed39d538-2a02-4268-9f69-b28bf90f57a1" />

- Tested database connection from the app machine, connection was hanging

<img width="671" height="546" alt="image" src="https://github.com/user-attachments/assets/5a8ea2e3-c714-4994-bc7b-0b5a64595f06" />

Recreated database user and the database again

<img width="410" height="272" alt="image" src="https://github.com/user-attachments/assets/2705e020-06c1-4756-bbf4-0907e4660d7a" />

## Task 4: Install PHP 7.4 with all extensions OwnCloud requires

Installed the PHP repository

<img width="477" height="584" alt="image" src="https://github.com/user-attachments/assets/6749b9cb-12ca-453b-b333-11b3019f3610" />

Installed PHP 7.4 with all OwnCloud extensions

<img width="492" height="416" alt="image" src="https://github.com/user-attachments/assets/9cec2d4f-5292-49c5-a09d-1e29ceb04b03" />

3.3 Set PHP 7.4 as the default

<img width="340" height="552" alt="image" src="https://github.com/user-attachments/assets/b14f97aa-934a-4479-be71-032c0584f392" />


## Task 5: Adjust PHP memory, upload, and post limits for OwnCloud

<img width="340" height="282" alt="image" src="https://github.com/user-attachments/assets/a8b1bf67-13bb-4d9e-8278-aebc888a2301" />

## Task 6: Install Apache and enable require modules

<img width="340" height="388" alt="image" src="https://github.com/user-attachments/assets/0a60ea02-bf30-4e17-9cb5-862cb73fe2d9" />

Part 2 verification:

<img width="340" height="388" alt="image" src="https://github.com/user-attachments/assets/7e22f225-c541-4e72-bd10-0a6e101d7087" />

<img width="815" height="878" alt="image" src="https://github.com/user-attachments/assets/00c50753-3b3d-40c3-b36a-f35dbaf8af51" />

## Task 7: Add the repository and its signing key

<img width="345" height="467" alt="image" src="https://github.com/user-attachments/assets/d907bc4d-6e6d-45c8-a533-163a613595dd" />

4.2 Install OwnCloud

<img width="345" height="614" alt="image" src="https://github.com/user-attachments/assets/880af873-6e6b-4294-9c49-277aee856ce2" />

## Task 8: Create the OwnCloud virtual host configuration

<img width="339" height="475" alt="image" src="https://github.com/user-attachments/assets/40dae722-6ec9-4f9e-80b1-eb0c44c008d1" />

4.4 Enable the virtual host

<img width="341" height="226" alt="image" src="https://github.com/user-attachments/assets/8c935265-07cf-46a0-8e6b-39216d379a41" />

## Task 9: Ensure the web server owns all OwnCloud files

<img width="345" height="195" alt="image" src="https://github.com/user-attachments/assets/42656e9f-5e1f-4155-ad37-b04b9451e1da" />

Part 3 verification:

1. 
<img width="339" height="695" alt="image" src="https://github.com/user-attachments/assets/8b51f917-9d02-42f5-8366-6f5090b742c1" />

2. Got an error with the apache2ctl config test

<img width="339" height="85" alt="image" src="https://github.com/user-attachments/assets/776e9b5f-271b-45aa-b6ca-329be2c73f7e" />

<img width="492" height="80" alt="image" src="https://github.com/user-attachments/assets/d97ab65d-dcbb-418e-91f6-b520e7723152" />

3. Visiting the OwnCloud domain to verify the OwnCloud setup page was showing

<img width="850" height="796" alt="image" src="https://github.com/user-attachments/assets/2329252d-6acd-4ec7-be53-f7b8be1b2ce5" />

## Task 10: Open OwnCloud and complete the wizard

- Created admin account and credentials
- Configured database credentials

<img width="850" height="839" alt="image" src="https://github.com/user-attachments/assets/d2e74816-8e59-4960-95f5-4bd3aa73a717" />

Verified I could access the OwnCloud dashboard

<img width="851" height="340" alt="image" src="https://github.com/user-attachments/assets/2359dd06-1325-4a50-ae76-ecdde14de8ce" />


## Task 11: Check the installation using OwnCloud's command-line tool

<img width="432" height="89" alt="image" src="https://github.com/user-attachments/assets/a23dde54-dfaa-4248-aa2f-1118e417e878" />

5.3 Set trusted domains (if needed)

<img width="479" height="42" alt="image" src="https://github.com/user-attachments/assets/ef44b21f-81c4-4ab9-b338-2c49a8f4e4c9" />

## Task 12: Verify the installation works end-to-end

Uploaded an image of an anteater to OwnCloud

<img width="853" height="885" alt="image" src="https://github.com/user-attachments/assets/6380ad16-a948-4cd6-813f-3be0ef529c06" />

Part 4 verification

<img width="496" height="337" alt="image" src="https://github.com/user-attachments/assets/e9399019-d7d7-443a-8a3c-ae650b2473f1" />

<img width="496" height="87" alt="image" src="https://github.com/user-attachments/assets/25dbf161-0203-4c67-af2a-7b0724318616" />


