Timestamp : 10:16 - 11:50

SSH'd into the app machine 

<img width="396" height="123" alt="image" src="https://github.com/user-attachments/assets/62f833f8-6960-4712-b658-43fbe11e9204" />

Before implementing SSL, OwnCloud is not secure (currently http)

<img width="654" height="62" alt="image" src="https://github.com/user-attachments/assets/ce5e7c1b-6ea0-4904-b32d-dc5a4ea66c63" />

Installed Certbot (Let's Encrypt)
- using this command `sudo apt install certbot python3-certbot-apache`

Installed system dependencies 

used the following command : `sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc`

Got an error that puppet user did not exist 

<img width="540" height="50" alt="image" src="https://github.com/user-attachments/assets/ea537101-2a70-4284-babe-79df6832a839" />

Added the missing puppet user using the following command :
`sudo useradd -r -s /usr/sbin/nologin puppet`

Had a missing directory error 

<img width="728" height="61" alt="image" src="https://github.com/user-attachments/assets/06fb3647-cd6a-4a4d-9e51-121d6632d84c" /> 

So then created that missing directory using the following command: `sudo mkdir -p /usr/share/puppet/modules`

Ran this and the alias was created 

<img width="629" height="132" alt="image" src="https://github.com/user-attachments/assets/0c477e4c-1507-45c6-9256-7557f2896d4c" />

Ran CertBot

<img width="541" height="95" alt="image" src="https://github.com/user-attachments/assets/5353766c-0d18-45a5-be79-bed974ce5058" />

Registered my email address and followed the prompts 

<img width="501" height="192" alt="image" src="https://github.com/user-attachments/assets/db62f48b-bebc-4ed9-a2fd-254d049ed495" />

Certificate was successfully deployed 

<img width="633" height="92" alt="image" src="https://github.com/user-attachments/assets/3143d6c0-f8b4-4af3-a21b-948e0c68103e" />

Checked the web server and was successfully applied

<img width="579" height="326" alt="image" src="https://github.com/user-attachments/assets/8d818e26-a2ec-4b5c-912b-61ccef92d625" />

Viewed teh certificate

<img width="484" height="408" alt="image" src="https://github.com/user-attachments/assets/05a686e8-feec-414b-b016-6f240d998c59" />

Tested browser compatablity

<img width="370" height="197" alt="image" src="https://github.com/user-attachments/assets/dfd4d97b-741d-401d-a80d-ef70e476c63b" />

On IOS

<img width="890" height="1896" alt="Image (16)" src="https://github.com/user-attachments/assets/96ec88f2-641d-436b-a854-4ef3f587f75d" />



Created files in the `letsencrypt` directory and added a script for our domain name that we want the certificate issued to 

<img width="931" height="54" alt="image" src="https://github.com/user-attachments/assets/95b61681-fefa-4ada-91c2-30afb98f6132" />

Made all files except `cli.ini` executable by running the following command: `sudo chmod +x *.sh`

Added the required code for the renewal script 

<img width="566" height="193" alt="image" src="https://github.com/user-attachments/assets/f43c7bb5-3314-4b81-926f-f36ef635764b" />

Added the required code for the renewal cron script 
<img width="694" height="210" alt="image" src="https://github.com/user-attachments/assets/6d195b8e-37a6-4896-b5fb-61492002f61f" />

Verified I'm able to renew the certificate when needed 

<img width="891" height="230" alt="image" src="https://github.com/user-attachments/assets/923a316d-6d22-46bf-9ce0-2e54b53dcb7d" />

Verified I'm able to list the certificates that we have 

<img width="905" height="302" alt="image" src="https://github.com/user-attachments/assets/fa638cd8-2250-4929-a17d-cdf6d39654ff" />






















