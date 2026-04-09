Timestamp:

April 9th 2026:
- 10.26AM - 11.51AM
- 12:00PM - 12.25PM
- 4.36PM - 4.48PM 
- 6:00PM - 6:40PM

> [!NOTE]
[Ticket 65](https://request.op-bit.nz/Ticket/Display.html?id=65)

## Task 1

Ran the `df -h` command on the database to find where the root directory is mounted

<img width="475" height="57" alt="image" src="https://github.com/user-attachments/assets/e0f7c370-dafa-4d72-9795-651927890803" />

Ran the `df -h` command on the backup and app machines to confirm the root directory is mounted at `/dev/root`

<img width="922" height="70" alt="image" src="https://github.com/user-attachments/assets/514b402d-e59c-4747-8179-94df0b4b0c84" />


## Task 2

Created the `nrpe` module structure 

<img width="812" height="148" alt="image" src="https://github.com/user-attachments/assets/1f5f4856-f928-4394-8893-c44c84255992" />


## Task 3

Created the `install.pp` manifest for the install sub-class of the NRPE class

<img width="621" height="285" alt="image" src="https://github.com/user-attachments/assets/93fbd191-abe8-45c5-92ce-2d43ba3b5feb" />

## Task 4

Step1: Downloaded the original NRPE configuration file from the osc server

<img width="852" height="224" alt="image" src="https://github.com/user-attachments/assets/7e4abfb0-85f9-47c0-a543-6b0f3460ca81" />


Verified the file downloaded correctly

<img width="776" height="43" alt="image" src="https://github.com/user-attachments/assets/412248ef-c5e5-44eb-99ec-d31bca087123" />

Checked the first 20 lines in the file 

<img width="857" height="363" alt="image" src="https://github.com/user-attachments/assets/12a32a99-93f8-4394-8c95-52bce440fbd4" />

Step2: Inspected the base file before modifying it 

- Counted the total lines 
<img width="376" height="44" alt="image" src="https://github.com/user-attachments/assets/d92d3b21-76a8-4523-b963-c34070176fa4" />

- Viewed the key sections that will need to change 
<img width="933" height="502" alt="image" src="https://github.com/user-attachments/assets/e03a6b25-ba52-4c7b-a025-8619f3bad36c" />

Step3: Copying the file into the module and convert it to a template

- created a copy of the file 
<img width="812" height="40" alt="image" src="https://github.com/user-attachments/assets/b48534c6-eb65-48ee-90f2-927088196e31" />

- Added a Puppet-managed header at the very top of the file
<img width="845" height="116" alt="image" src="https://github.com/user-attachments/assets/8eb21187-a20f-41c8-a6a6-d4cc5a15f0a4" />

- Updated `allowed_hosts` to accept requests from mgmt-c only:
<img width="469" height="27" alt="image" src="https://github.com/user-attachments/assets/880abd22-9e7a-452d-92fe-8bb77c82379c" />

- Confirmed SSL is enabled 
<img width="224" height="48" alt="image" src="https://github.com/user-attachments/assets/5a860e1c-0e3b-413e-8035-a48fe618d040" />

Step4: Validated our template 
- Confirmed the Puppet header is present

<img width="883" height="120" alt="image" src="https://github.com/user-attachments/assets/209baa43-4d42-4188-b5b3-ad991a915250" />

- Confirmed all four required sections are present

<img width="927" height="268" alt="image" src="https://github.com/user-attachments/assets/9423037d-3384-4f36-bfa0-0541afc49324" />

- Counted total command[] entries 

<img width="829" height="37" alt="image" src="https://github.com/user-attachments/assets/ba520cca-7aaa-407f-b3e0-52ec984c49bf" />

## Task 5

Created the manifest for the config sub-class

<img width="615" height="280" alt="image" src="https://github.com/user-attachments/assets/6e50185f-9d64-4c8f-b93f-191b8fbae540" />


## Task 6

Created the manifest for the service sub-class

<img width="622" height="201" alt="image" src="https://github.com/user-attachments/assets/21178151-3d9e-4cad-ae5f-4139e017388b" />

## Task 7

Created the main manifest for the NRPE class

<img width="591" height="236" alt="image" src="https://github.com/user-attachments/assets/3c305504-f0c3-41ef-8660-ff8110a725ba" />

Verified all NRPE manifests exist

<img width="430" height="107" alt="image" src="https://github.com/user-attachments/assets/1d08bdf5-c804-4808-a2ee-d8fe9f812eee" />

## Task 8

Imported NRPE module into main `site.pp`

<img width="470" height="448" alt="image" src="https://github.com/user-attachments/assets/d687e6f0-4d8b-4c43-a58d-1cf06996d170" />

Tested if NRPE was listening on the database machine

<img width="374" height="24" alt="image" src="https://github.com/user-attachments/assets/2a14afb9-e3f2-4d93-9b6a-8b682cfce952" />

Tested the Puppet agent on the database machine

<img width="682" height="516" alt="image" src="https://github.com/user-attachments/assets/92be0c5e-b5fe-4e1e-86af-172c08e84cbf" />



## Task 9

Installed the check_nrpe plugin on the management server

<img width="862" height="146" alt="image" src="https://github.com/user-attachments/assets/414a4696-1209-45cc-b84a-d4f85342c843" />

Verified the plugin is available

<img width="865" height="49" alt="image" src="https://github.com/user-attachments/assets/655edf2e-e0ab-402d-833d-aaa98e67b71b" />


## Task 10

Manually tested each NRPE command from the management machine and got failed results

<img width="740" height="325" alt="image" src="https://github.com/user-attachments/assets/04eca08f-f4bd-4193-98b7-d5472631742d" />

Added firewall rule to allow NRPE connections to the database

<img width="609" height="204" alt="image" src="https://github.com/user-attachments/assets/24678e86-94d1-4736-a6b1-1f75dca83861" />

Tested NRPE commands again and got successful results 

<img width="646" height="225" alt="image" src="https://github.com/user-attachments/assets/935aec47-86c9-4bbf-8270-81c7ca8c8b73" />

Reflection Questions:

_1. Document the output of all four check_nrpe commands against db-x. Which checks_
_returned OK? Did any fail?_

Initially all 4 checks failed as NRFE wasn't allowed through the database's firewall.

_2. If a check fails with “Connection refused” or times out, what are the two most likely_
_causes? How would you diagnose each?_

The two primary causes would be: 
The database machine isn't reachable from its hostname.
NRPE isn't allowed through the database's firewall

I would ping the hostname and check/verify if the firewall allows NRFE

_3. If a check fails with “NRPE: Command ’check_disk’ not defined”, what does this_
_mean and how do you fix it?_

It means the `check_disk` utility is not defined in the `NRPE` config.
To fix it, the command must be added the `NRPE` config.
NRPE should also be restarted.

_4. The check returns values specific to the current state of db-x (e.g. 80% disk used)._
_What would you need to change about the warning/critical thresholds if db-c’s disk were_
_much larger or smaller than app-c’s?_

The thresholds would need to be changed to match the actual disk sizes. This is because percentage-based
thresholds vary slightly on different disks.

## Task 11

Added the NRPE host group and service checks to `config.pp` inside the nagios::config class after the existing host group definitions

<img width="926" height="347" alt="image" src="https://github.com/user-attachments/assets/ba51027d-cbe6-4527-8228-dd37e49a910e" />


## Task 12

Validated the manifests

<img width="945" height="75" alt="image" src="https://github.com/user-attachments/assets/0ef3f42f-7950-47dc-a0b0-99e2b72efbd7" />

Successfully applied the nagios module on management server 

<img width="946" height="198" alt="image" src="https://github.com/user-attachments/assets/291e529a-b321-4f61-b04c-40efecfb2b83" />

Validated the generated Nagios configuration

<img width="217" height="109" alt="image" src="https://github.com/user-attachments/assets/b0d03504-a57f-4e04-9fde-8a298e973a63" />

Reloaded Nagios to pick up new service definitions

<img width="819" height="46" alt="image" src="https://github.com/user-attachments/assets/d2d14fb9-c523-40be-94ac-2588f6dfc927" />

Reflection Questions

1. There were 26 services 
<img width="352" height="57" alt="image" src="https://github.com/user-attachments/assets/fcb21751-1e43-41d4-a297-5fbd1a27b296" />

2. A total of 12 service instances are created by NRPE check

<img width="1482" height="607" alt="image" src="https://github.com/user-attachments/assets/1c61a951-3574-4cac-a6e1-0028ec9665a7" />

3. There seemed to be no service transitions as neither of the statuses were pending or unknown

<img width="1053" height="159" alt="image" src="https://github.com/user-attachments/assets/83cb3f31-784e-45fd-bbb2-e832332b9088" />







