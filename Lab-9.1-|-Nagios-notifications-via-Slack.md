Timestamp:

5th May 2026
- 8.40AM - 10.00AM
- 11.00AM - 11.30AM
- 8.00PM - 9.05PM

6th May 2026
- 8:24PM - 9:12PM

## Task 1

Downloaded the Nagios Slack plugin file

<img width="682" height="525" alt="image" src="https://github.com/user-attachments/assets/ea85e580-a760-4fd0-9615-77295319cfcc" />

## Task 2

Added the values for the `opt_domain` and `opt_token` variables within the `nagios.pl` file.

## Task 3

Downloaded the lab required Perl dependencies on the management server.

<img width="674" height="517" alt="image" src="https://github.com/user-attachments/assets/11bfe4c2-18a4-4e45-ab7f-90fb9ab87947" />

Verified the packages were installed.

<img width="672" height="132" alt="image" src="https://github.com/user-attachments/assets/6ab04fb0-ad21-4a40-a4a1-1c8c34150ad8" />

Performed a manual test by generating a test alert

<img width="606" height="125" alt="image" src="https://github.com/user-attachments/assets/4cbc2ddd-1246-4790-8ee2-bd3ead59ef95" />

Verified alert showed up

<img width="452" height="110" alt="image" src="https://github.com/user-attachments/assets/3e147be7-209c-4f96-8744-e363f0c5522f" />

## Task 4

Created and verified the directory structure of the `nagios_slack` module.

<img width="665" height="97" alt="image" src="https://github.com/user-attachments/assets/52452cc0-9d5b-4c3d-b717-d36686aad076" />

## Task 5

- Copied the `~/nagios.pl` into the module files directory
- Set and verified the Puppet user and group as the owner of the files directory

<img width="686" height="120" alt="image" src="https://github.com/user-attachments/assets/74c049ed-9a86-41bd-83aa-fb6e8c33e5f3" />

## Task 6

Created the install manifest for the `nagios_slack` module

<img width="621" height="422" alt="image" src="https://github.com/user-attachments/assets/cc90698a-8c73-43db-97bb-bf03500b226d" />

## Task 7

Created the config manifest.

<img width="620" height="325" alt="image" src="https://github.com/user-attachments/assets/3578ed47-b77e-4b42-b0d4-98a99eb0c234" />

## Task 8
Created the ERB template for command definitions

<img width="942" height="698" alt="image" src="https://github.com/user-attachments/assets/c4431101-9bc5-4df6-a9d9-4b69980ba25d" />

## Task 9

Wrote the `slack init.pp` file

<img width="816" height="392" alt="image" src="https://github.com/user-attachments/assets/1b2e9236-9606-42c2-b4cd-616639fa3d7c" />

## Task 10

Applied the `nagios_slack` module to `mgmt-c`

<img width="469" height="151" alt="image" src="https://github.com/user-attachments/assets/630df454-b7bd-4fe2-b4f5-3c6bb47ef7a3" />

Ran the puppet agent

<img width="963" height="625" alt="image" src="https://github.com/user-attachments/assets/1b50c42b-38fa-447e-85aa-3448b90bca6c" />

Validated the plugin is deployed 

<img width="849" height="70" alt="image" src="https://github.com/user-attachments/assets/db9aad59-a32b-4779-9d53-f412557f7b41" />

Verified the command definitions file is in place
<img width="824" height="665" alt="image" src="https://github.com/user-attachments/assets/e0f82747-b4d6-4c78-9bd2-96d41d00d9fa" />


Validated the nagios configuration 

<img width="930" height="89" alt="image" src="https://github.com/user-attachments/assets/aafbcbec-c422-4903-9045-f4b54add1a28" />

## Task 11

Added nagios_contact and nagios_contact_group to nagios `config.pp`

<img width="897" height="593" alt="image" src="https://github.com/user-attachments/assets/819696bf-4e2f-4cad-a02e-476d1514ebea" />

## Task 12

Updated service resources to slackgroup 

<img width="757" height="306" alt="image" src="https://github.com/user-attachments/assets/b51b344a-b49d-434d-88ca-85182917dc4a" />

Updated the MariaDB service check to slackgroup 

<img width="757" height="290" alt="image" src="https://github.com/user-attachments/assets/d7c9ba95-4d3f-4577-a443-999f3f4d7f00" />

Added correct permissions since there was permissions error

<img width="486" height="550" alt="image" src="https://github.com/user-attachments/assets/611458ad-c003-4c56-b941-808deb7bfe62" />

Then validated the Nagios Configuration

<img width="897" height="624" alt="image" src="https://github.com/user-attachments/assets/ecf8420b-bfb9-46f4-97bb-2eade144c2e4" />

Checked the generated contacts file 

<img width="754" height="426" alt="image" src="https://github.com/user-attachments/assets/cf0c4e94-b429-44df-aab7-a76a267e0a9c" />

## Task 13

Verified the plugin works from the nagios user’s context

<img width="595" height="127" alt="image" src="https://github.com/user-attachments/assets/3f81cdf3-138a-4088-afb9-0d953eaf4112" />

<img width="523" height="172" alt="image" src="https://github.com/user-attachments/assets/7763f59a-f594-43d1-8a7d-b40989c5a786" />


## Task 14

Checked current disk usage on `management` server

<img width="560" height="86" alt="image" src="https://github.com/user-attachments/assets/1ac20747-d924-4dcf-aa6a-1a14d1ca9671" />

Ran `sudo grep check_disk /etc/nagios/nrpe.cfg` to show current nrpe disk check command
<img width="666" height="181" alt="image" src="https://github.com/user-attachments/assets/f6b73706-331f-4270-80f7-8c260cb2bf7a" />

Temporarily changed the NRPE disk‑check thresholds so they are much tighter than normal
<img width="666" height="241" alt="image" src="https://github.com/user-attachments/assets/db27cc64-39a9-463b-8428-25f4841dee7f" />

Method 2: Stopped SSH on `db-c`
<img width="676" height="112" alt="image" src="https://github.com/user-attachments/assets/eeeaee68-8f9c-485c-8017-33e5487d3e30" />

Changed permissions of the `nagios.pl` to have `nagios` as the owner
<img width="752" height="85" alt="image" src="https://github.com/user-attachments/assets/19fc4640-62d9-4da9-9686-5e3566c3fee6" />

Manual troubleshooting:

Turned off MariaDB manually on database machine and got Slack messages:

<img width="552" height="110" alt="image" src="https://github.com/user-attachments/assets/c9248436-7eb9-44e1-9d3d-d2baf5f74931" />

Added the `slackgroup` contact group to the `nrpe-users`, `nrpe-disk` and `nrpe-load` service checks

<img width="573" height="538" alt="image" src="https://github.com/user-attachments/assets/e5dead2d-0c0f-4bdf-a84d-6fad6fb68618" />

<img width="596" height="264" alt="image" src="https://github.com/user-attachments/assets/5dc24f33-4461-4395-9ec1-c4e0d5357b78" />

Applied configuration changes 

<img width="642" height="562" alt="image" src="https://github.com/user-attachments/assets/d8070b5f-7bc4-4b2e-a73e-8a7aa59b4b84" />

> [!IMPORTANT]  
> When running `sudo systemctl stop ssh` on the database machine the service was down but the socket was still up.
> As a result the SSH service was enabled within the 5 minute timeframe of Nagios checking for changes.

