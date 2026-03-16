> ****[!TICKET]****
> [Ticket 30](https://request.op-bit.nz/Ticket/Display.html?id=30)

## Samuel

**Timestamp**: 
- 10 March 2026 8.22AM - 9.46AM, 10.22AM - 11.57 AM
- 11 March 1.47PM - 2.04 PM
- 12 March 2026 10.22AM - 11.04AM

### Task 1
Confirmed the Lab 2.2 environment was left intact

<img width="927" height="348" alt="image" src="https://github.com/user-attachments/assets/c4e5d508-f57e-4a3a-9460-6d05c57652b1" />

The full path where modules should be stored is
```
/etc/puppetlabs/code/environments/production/modules:/etc/puppetlabs/code/modules:/opt/puppetlabs/puppet/modules
```

### Task 2

Created the module directory structure

<img width="807" height="163" alt="image" src="https://github.com/user-attachments/assets/7261d8ef-6d2d-4634-b40f-19fa8b7c5c68" />

### Task 3

Created and wrote the code for the initial manifest file

<img width="806" height="330" alt="image" src="https://github.com/user-attachments/assets/fc2f68e6-bd48-4328-9e76-cfee0f2c3a52" />

### Task 4

Copied the sudoers file into the module folder

<img width="918" height="958" alt="image" src="https://github.com/user-attachments/assets/f4b5433b-f334-4a0e-ab9b-e641a7075b66" />

Set ownership of module files to belong the dedicated Puppet user

<img width="656" height="183" alt="image" src="https://github.com/user-attachments/assets/fb0084c5-856d-4214-956a-db27f3f3fc39" />

Listed contents of the sudo folder inside the module path

<img width="502" height="137" alt="image" src="https://github.com/user-attachments/assets/0a4ba590-da74-409f-8267-f03c6b19d302" />

Added the `include sudo` directive to the `site.pp`

<img width="531" height="138" alt="image" src="https://github.com/user-attachments/assets/425073d1-eeb2-4c02-9e1c-273f0ed36903" />

### Task 6

Created the Embedded Puppet template

<img width="716" height="280" alt="image" src="https://github.com/user-attachments/assets/6322a732-720c-4ed6-9525-2e25d6d944e3" />

Created `init.pp` for the **motd** module

<img width="801" height="268" alt="image" src="https://github.com/user-attachments/assets/6c4c9da5-3982-4841-9a65-a44c2b9949a8" />

### Task 7

Applied and imported the **motd** module into every node definition block in `site.pp`

<img width="892" height="342" alt="image" src="https://github.com/user-attachments/assets/4767c1a6-cc40-4e1a-a37d-6a46cd3fc1d8" />

Printed the contents of the `/etc/motd` files on the `db-c` and `app-c` machines

<img width="1182" height="425" alt="image" src="https://github.com/user-attachments/assets/978b320b-3dc2-4d01-97b6-31ea8643597c" />

> Note: The database machine contains an `motd` file, whereas the app machine doesn't contain a `motd` file as it hasn't had a Puppet Agent installed on it yet.

Manually omitted the hostname line in the `motd` file on the database and manually re-ran the agent

<img width="545" height="157" alt="image" src="https://github.com/user-attachments/assets/36cd49e0-1b62-420c-882e-254931cd6ba6" />

<img width="545" height="221" alt="image" src="https://github.com/user-attachments/assets/6d64a6b5-caf3-4fe1-a681-7231bcc7e1a1" />

_What does this tell us about how Puppet enforces the desired state?_

It ensures the principle of idempotency, basically meaning no matter how many times the agent is run, the outcome is always the same. So if the system is in the desired state, Puppet will do nothing.

Added `$MODPTAH` as a **persistent** environment variable, by adding the variable to the `.bashrc` file

<img width="450" height="42" alt="image" src="https://github.com/user-attachments/assets/013413d0-1df4-4533-92db-66bc6da3a21e" />

Ran `source .bashrc` to set the new changes

Set the Puppet server as `mgmt-c` on the database machine

<img width="543" height="195" alt="image" src="https://github.com/user-attachments/assets/c347e2d7-3c75-487d-a85c-03210aed47e3" />

### Task 8

Registered database machine as a Puppet Agent, and generated certificate for the management machine to sign

<img width="1142" height="452" alt="image" src="https://github.com/user-attachments/assets/f499038d-f2d0-479d-8944-a5f990a40b21" />

Manually ran the agent on the database server

<img width="547" height="203" alt="image" src="https://github.com/user-attachments/assets/8a7a6ed9-2306-435d-8365-0fd1052e75eb" />

### Task 9

Imported the `sudo` module into the remaining nodes

<img width="483" height="375" alt="image" src="https://github.com/user-attachments/assets/196ecfd3-94be-4788-b2f2-3759285dab31" />

Manually ran the agent on every node that didn't have the `sudoers` file previously, (the backup and app machines)

<img width="577" height="853" alt="image" src="https://github.com/user-attachments/assets/1b9970a3-5e88-4f75-8879-1ab07e51caa4" />

Proof of idempotency on the database machine

<img width="548" height="245" alt="image" src="https://github.com/user-attachments/assets/5801fa92-e190-427a-9ad0-b5276ede62c4" />


## Hazel
Ran the sudo module within the DB server

<img width="939" height="237" alt="image" src="https://github.com/user-attachments/assets/de2719fe-e512-43f6-961d-4e6ce02d573b" />

Ran `Facter` on DB to see what information Puppet had about the machine

<img width="936" height="989" alt="image" src="https://github.com/user-attachments/assets/76befb10-cdce-412e-a8d8-4dfa07c90360" />

Value from fact list:

`facter networking.hostname`

<img width="329" height="49" alt="image" src="https://github.com/user-attachments/assets/54e09767-eff2-49c6-970e-42c67a2d6444" />

`facter networking.fqdn`

<img width="398" height="47" alt="image" src="https://github.com/user-attachments/assets/cc647712-8051-4d9f-838f-4fd7d33e146c" />

`facter networking.ip`

<img width="265" height="49" alt="image" src="https://github.com/user-attachments/assets/7bde99d0-6702-4ab7-bdc7-704ba3235866" />

`facter os.distro.description`

<img width="317" height="45" alt="image" src="https://github.com/user-attachments/assets/745e42a6-0872-43cd-84eb-64d20f866aff" />

`facter processors.count` 

<img width="284" height="46" alt="image" src="https://github.com/user-attachments/assets/15ae5cd8-ae3e-4800-8f13-ee82af05d612" />

`facter memory.system.total`

<img width="309" height="52" alt="image" src="https://github.com/user-attachments/assets/bf3b20a4-d9aa-401e-b33f-c2e3ec1e60ab" />

Ran `facter` on App server node

<img width="940" height="1028" alt="image" src="https://github.com/user-attachments/assets/b3801a23-43da-4e8e-bb9e-329017518894" />

---
**Task10**

Manually corrupted the sudoers file on `db-c`, then ran the Puppet agent

<img width="485" height="113" alt="image" src="https://github.com/user-attachments/assets/61ecffbb-04c2-4638-bc48-1810d577b741" />
 
1. What did Puppet do to the sudoers file permissions? Paste the relevant lines from
the agent run output.

- After changing the sudoers permissions, running the Puppet agent reapplies the original permissions which were `0440` instead of `0777`

<img width="505" height="428" alt="image" src="https://github.com/user-attachments/assets/b050e46d-6f2a-492f-824b-7698d38421d9" />

2. Tried a different break on **db-c** using `echo "student ALL=(ALL) NOPASSWD:ALL" | sudo tee -a /etc/sudoers`

<img width="939" height="264" alt="image" src="https://github.com/user-attachments/assets/24772df1-6118-481a-a529-4b1ab047ebce" />

- After running the agent, it corrected the changed content that was appended to the sudoers directory from running the command above.

3. In a team environment, why is this behavior useful? When might it be problematic?

- This is useful because given there are unintentional changes within a node, running the agent can ensure the node agent properties match the node catalog 

---

**Task 11**: Created a common manifest that the other nodes can use 

<img width="813" height="208" alt="image" src="https://github.com/user-attachments/assets/dde0710b-7edb-4244-a90c-b21bfda9e038" />


Simplified site.pp to use `common`

<img width="926" height="567" alt="image" src="https://github.com/user-attachments/assets/9e3821e0-4f03-494d-a823-6048cda4ffe3" />

---

Reflection questions 

1. If you needed to add a new module (e.g. include ntp) to every node, how many files do you need to edit with the refactored structure vs the original?
- With the original structure, every node file would need to be edited, whereas with the refactored structure it would just be in the `common` manifest file so that  

2. What is the purpose of node default in site.pp? Under what circumstances would a node match the default block?
- To apply the `common` module to nay node not matched by a specific node block in the `site.pp`

3. What potential risk exists in automatically applying the default node definition to every unknown node? How might you mitigate this in a production environment?

- unknown machines could receive configuration they should not have such as user accounts or sudo rules. This can be mitigated in production by implementing certificate signing so that it only signs certificates for approved nodes














