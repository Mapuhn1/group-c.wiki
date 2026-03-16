## Tasks
**26 February 2026**

**Samuel:** 

Successfully **SSH**ed in to the **Management** and **App** VM's via Putty
<img width="1205" height="434" alt="image" src="https://github.com/user-attachments/assets/c983773d-4da3-40a3-96f6-64455a4dfb43" />

**Hazel:** 
Successfully **SSH**ed in to the **Database** and **Backup** VM's via Putty
<img width="1205" height="434" alt="image" src="https://github.com/user-attachments/assets/ed78a0e6-8cb1-4c3e-9e58-5a4d9288f020" />

**Samuel:**

Manually renamed the Management VM (VM1) to `mgmt-c` using the `hostnamectl` command

<img width="504" height="515" alt="image" src="https://github.com/user-attachments/assets/0a1f4285-1b91-44d7-a475-b8c4adbfe77c" />

**Hazel:**

Manually renamed the Backup and Database VM (VM1) to `backup-c` and `db-c` using the `hostnamectl` command

<img width="1165" height="118" alt="image" src="https://github.com/user-attachments/assets/1965cf88-076f-4a9d-94bf-b457bbe6ac66" />


Backed up the hosts file:

<img width="430" height="35" alt="image" src="https://github.com/user-attachments/assets/e800879e-d5e0-44bb-b35f-9e9f9aa85210" />

Added new hostname entry to hosts file:

<img width="481" height="180" alt="image" src="https://github.com/user-attachments/assets/75fcadae-df58-403d-8822-9c4288bf1ba7" />

**Samuel:**

Verified **self-resolution** on the Management VM

<img width="491" height="142" alt="image" src="https://github.com/user-attachments/assets/be94ac8d-2bc2-4a3f-af34-0f99ba5d6985" />

Added local DNS entry for App VM

<img width="528" height="195" alt="image" src="https://github.com/user-attachments/assets/22d0d2aa-ed5c-472e-b79b-d11d81f4b16e" />

Set hostname for the App VM to `app-c` and tested the resolution of the hostname

<img width="519" height="387" alt="image" src="https://github.com/user-attachments/assets/171ac2d0-21d3-43fe-b87b-b041a7bb6e54" />

Created VM renaming script

<img width="1191" height="396" alt="image" src="https://github.com/user-attachments/assets/1367151f-cb92-4f92-813f-7aa2978e6720" />

Transferred the script from my local machine to the 4 remote VMs via ****SCP****

<img width="643" height="565" alt="image" src="https://github.com/user-attachments/assets/d420f956-29db-4fee-b0f2-915bdd2836c6" />
<img width="537" height="66" alt="image" src="https://github.com/user-attachments/assets/105b3f3c-2f12-4984-be93-9477b03c7c9f" />

Verified the script worked on the management VM

<img width="487" height="197" alt="image" src="https://github.com/user-attachments/assets/85ed0ead-743b-481c-9a95-f25766397625" />

Verified the script worked on the app VM

<img width="512" height="255" alt="image" src="https://github.com/user-attachments/assets/13f5b871-adda-41b6-a9bb-89f59ea67828" />


Verified the script worked on the database VM

<img width="442" height="197" alt="image" src="https://github.com/user-attachments/assets/f14d6506-b9f4-4081-a010-42d814f98325" />


Verified the script worked on the backup VM

<img width="491" height="194" alt="image" src="https://github.com/user-attachments/assets/e4055d00-5a57-4587-930a-84529409da2d" />

**3 March 2026**

**Samuel:**

**Reflection Questions:**

**Q1.1:** What is a **hostname*?
A hostname is the name of a PC, and it is important to have unique hostnames on different machines to mitigate naming conflicts.

**Q1.2:** 
* A **static** hostname is the persistently stored hostname on the system of a machine
* A **transient** hostname is a dynamically stored hostname, making it suitable for services such as DHCP and DNS

**Q1.3:**
* The `hostname` file is stored in the `/etc` directory. (`/etc/hostname`)
* The `hostname` command can be used to display the hostname

**Q1.4:**
* To diagnose and resolve problems with SSH connectivity, steps can be:
  * Check if the SSH service has been stopped and start the service
  * Inspect if the default SSH port, 22 is open


**Hazel** 

**Q1.5:** Why is it necessary to also update /etc/hosts after renaming a host? What could break if you skip this step?

- Updating the /etc/hosts is necessary to reflect the new name. 


- It also ensures the system can resolve hostnames correctly and manage DNS settings properly.


**Q1.6:** Verification of VMs showing the expected hostnames

Management:

<img width="308" height="53" alt="image" src="https://github.com/user-attachments/assets/937d1297-a32b-418d-aabb-285e92f71335" />


Backup:

<img width="308" height="49" alt="image" src="https://github.com/user-attachments/assets/03dbe691-1808-4e99-bd19-2d61ffea0ece" />



App:

<img width="314" height="51" alt="image" src="https://github.com/user-attachments/assets/099a0c6c-92bf-45fa-b8fa-56daa63eece7" />

Database:
 
<img width="303" height="53" alt="image" src="https://github.com/user-attachments/assets/43de7b9e-0d06-4a4b-bcd1-b8481642ac43" />


**Q1.7:** Explaining the `set -euo pipefail` command at the top of script

* `-e` To stop the script immediately given any command fails
* `-u` Treats unset variables as errors to prevent mistakes
* `-o pipefail` makes the whole pipeline fail if any part of it fails

**Q1.8:** Storing a plaintext password in a script is insecure because anyone who reads the file can see the password.

Two safer alternatives are:
- Using SSH keys
- Storing the password in a secure password manager instead of hardcoding it. e.g.( we're using PassBolt)



