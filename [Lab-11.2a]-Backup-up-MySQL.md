## Using MySQL dump

Commented out a the flush logs and master flags in `backup-db-c.sh`

<img width="240" height="81" alt="image" src="https://github.com/user-attachments/assets/7d4e5fdd-f5f9-4037-a61c-980c212bc551" />

Ran the agent manually and got some results but an error that `routines` command was not found 

<img width="934" height="359" alt="image" src="https://github.com/user-attachments/assets/fecef363-eb1e-494a-a942-fcb263d1120a" />

Commented out the SQL things and put them in one line 

<img width="931" height="288" alt="image" src="https://github.com/user-attachments/assets/71237b85-45ae-477b-92ea-baff2156d385" />

Tested it manually again and got some results and a wee error that --link-dest arg does not exist as expected on first run

<img width="801" height="510" alt="image" src="https://github.com/user-attachments/assets/676c36d3-01d4-478c-b10b-76a29c416914" />

Checked the database directory on the backup machine

<img width="844" height="288" alt="image" src="https://github.com/user-attachments/assets/d08baa8c-1cba-472e-90bd-c9ec35005a9e" />

Applied the changes to the management machine and ran the puppet agent

<img width="795" height="203" alt="image" src="https://github.com/user-attachments/assets/c98ae8c6-2853-4d6a-92b3-3957737690a9" />


Ran the agent on the database machine and it received the changes 

<img width="450" height="154" alt="image" src="https://github.com/user-attachments/assets/58961c2d-66d4-448c-8b34-2b69c51af1f3" />




