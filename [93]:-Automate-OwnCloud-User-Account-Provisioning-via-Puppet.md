Time Stamp: 28th May 2026 09:39AM - 1:00PM, 8:10PM - 9:08PM


State of Owncloud before creating the users:

<img width="946" height="142" alt="image" src="https://github.com/user-attachments/assets/491e5faf-f9bb-469c-9360-2993dcaaee89" />

Created the module structure for the Owncloud users and the necessary files

<img width="623" height="125" alt="image" src="https://github.com/user-attachments/assets/d8573fd6-1499-449a-a4e6-94dbd22cd146" />

Created the user credentials in the `user_list.csv.erb`

<img width="698" height="316" alt="image" src="https://github.com/user-attachments/assets/2035d755-1ca6-4c70-9c4a-2b1a49db5c18" />

Added the contents for the create users script

<img width="699" height="583" alt="image" src="https://github.com/user-attachments/assets/6dee59f2-9934-4f57-aec5-784229b62ae0" />

Setup the owncloud_users `init.pp` manifest

<img width="666" height="112" alt="image" src="https://github.com/user-attachments/assets/fb112db6-cecc-432f-9f4f-04c6643e0514" />

Created the contents for the config manifest

<img width="426" height="359" alt="image" src="https://github.com/user-attachments/assets/d0e0093f-4ef8-4c9e-bbac-1eeb16941532" />

Imported the `owncloud_users` module into the app node

<img width="737" height="595" alt="image" src="https://github.com/user-attachments/assets/f3848db7-a3d6-4c10-b811-92a695853566" />

Applied the changes by running the Puppet agent manually on the app machine

<img width="1365" height="790" alt="image" src="https://github.com/user-attachments/assets/1509f3b1-5e2e-42f2-83db-2d8e5f5e5e3d" />

Tried verifying if the `ocuser20` users exists 

<img width="636" height="120" alt="image" src="https://github.com/user-attachments/assets/1ef435eb-6c75-4c68-a01e-62430b9c37a2" />

Updated the script to use the OwnCloud CLI

<img width="615" height="644" alt="image" src="https://github.com/user-attachments/assets/d63f0199-f433-45f6-aacc-b7068290c943" />

Went to the `config.pp` manifest and removed the requirement of the 20th OwnCloud user to exist

<img width="450" height="352" alt="image" src="https://github.com/user-attachments/assets/8fe73eba-4786-4c47-807c-262feef47d7e" />

Decided to create a simple create users script on the app machine:

<img width="647" height="398" alt="image" src="https://github.com/user-attachments/assets/b18a3608-ca18-4f8c-a74f-f17f09bdc98f" />

Decided to start simple and have a csv file with one user 

<img width="471" height="56" alt="image" src="https://github.com/user-attachments/assets/0d15272f-ee38-4f45-8f55-86d80c16500f" />

Added a simple user creation script

<img width="448" height="353" alt="image" src="https://github.com/user-attachments/assets/ca86f8b3-9779-4ca9-b4bd-8079c4c475e3" />

Changed the script to be executable

<img width="375" height="82" alt="image" src="https://github.com/user-attachments/assets/25930a41-1d2b-4a70-a4df-fefda5a737d9" />

Ran the script and got a sucessfull message

<img width="280" height="82" alt="image" src="https://github.com/user-attachments/assets/f4bf1761-a697-4c6a-b07f-b964ad76ef58" />

Verified the test user was created

<img width="733" height="95" alt="image" src="https://github.com/user-attachments/assets/cdc94aa3-51d1-48f0-aa77-f943b5d3b580" />

Added option to force users to change password upon first login

<img width="323" height="41" alt="image" src="https://github.com/user-attachments/assets/6683964d-3ed6-4154-a411-38f2eb62df36" />

Tested script again to try and enforce password change but failed

<img width="439" height="389" alt="image" src="https://github.com/user-attachments/assets/cc0955f5-d41f-4f22-bfb2-7528e7ed4309" />

Updated script to be more helpful in terms of error handling

<img width="449" height="693" alt="image" src="https://github.com/user-attachments/assets/72621c47-23a3-4bb3-8076-7b2c90856be2" />

Ran the creation script and got more helpful output

<img width="397" height="238" alt="image" src="https://github.com/user-attachments/assets/be82d091-71f4-4bd2-bfa4-85cbe4d53ef7" />

Copied contents of create users script from the app to the management machine

<img width="715" height="620" alt="image" src="https://github.com/user-attachments/assets/45a555f3-a724-4953-8429-ab21181dee07" />

Updated the `config.pp` once again

<img width="367" height="336" alt="image" src="https://github.com/user-attachments/assets/6238f69f-940e-40d0-a744-bf4e1ca164a5" />

Got a syntax error when testing the Puppet agent manually

<img width="527" height="336" alt="image" src="https://github.com/user-attachments/assets/cbad4a50-211f-4cc5-98f2-02a4b9e39b5c" />

ChatGPT suggested I remove the `/files` in the path to the script in the OwnCloud `config.pp` manifest

<img width="527" height="336" alt="image" src="https://github.com/user-attachments/assets/b513b951-37ae-4674-a05b-95700f9443a6" />

Verified the script was executable: 

<img width="466" height="69" alt="image" src="https://github.com/user-attachments/assets/017425a8-cfef-439e-bae1-4c940487e366" />

Tried running the script but got a failed result because the script was empty:

<img width="546" height="74" alt="image" src="https://github.com/user-attachments/assets/2f075c1c-6516-4fe1-814e-e60fbf71bccd" />

Realized the actual script was in the wrong directory

<img width="855" height="344" alt="image" src="https://github.com/user-attachments/assets/f36fe995-fa87-4c9d-8364-8a14f455000b" />

Applied the Puppet agent on the app machine, and verified the script ran correctly

<img width="855" height="344" alt="image" src="https://github.com/user-attachments/assets/1db68305-e8a5-4922-8f4f-e1454d1176c3" />

Verified users showed on the main OwnCloud page

<img width="855" height="344" alt="image" src="https://github.com/user-attachments/assets/cef623f9-7b82-48e6-b2f4-22be3d86a167" />

## Validation

Signed in as occuser20 but didn't get prompted for a password change upon login

<img width="947" height="344" alt="image" src="https://github.com/user-attachments/assets/4b5b1095-91d3-46d5-bba2-b292df6393b7" />

Had to update the logic flow of the user getting created, and then password reset being enabled

<img width="449" height="339" alt="image" src="https://github.com/user-attachments/assets/8b114d34-79fe-405d-8d5d-30ede57b85b9" />

ChatGPT suggested I use `settings force_password_change` instead

<img width="411" height="160" alt="image" src="https://github.com/user-attachments/assets/15e0ba50-b00c-4f30-8eef-e438d949d69e" />

Still got problems with the script and still couldn't get the password reset upon first login

<img width="645" height="562" alt="image" src="https://github.com/user-attachments/assets/d1ecfc93-97bb-4003-862f-9fb6e02c9c8d" />

Used `user:expire-password` instead

<img width="491" height="166" alt="image" src="https://github.com/user-attachments/assets/2e973108-59e6-4760-b015-b39d91416a6b" />

After a bit of research, it looks like the version of OwnCloud doesn't support resetting passwords upon first user login.

<img width="512" height="455" alt="image" src="https://github.com/user-attachments/assets/a50e433b-0b54-4085-a270-183487aba941" />















































