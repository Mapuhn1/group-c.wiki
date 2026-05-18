Timestamp:
- May 7th, 2026
  - 10:15AM - 12:35PM
  - 5:15PM - 5:20PM
  - 5:40PM - 5:48PM
  - 6:49PM - 8:18PM

- May 8th, 2026
  - 9:18AM - 9:29AM

- May 11th, 2026
  - 8:50AM - 10:44AM
  - 6:30PM - 7:00PM
  - 7:50PM - 8:38PM
  - 9:25PM - 9:36PM

- May 12th, 2026
  - 4:30AM - 5:25AM
  - 8:30AM - 9:19AM

- May 13th, 2026
  - 4:55PM - 6:05PM
  - 7:04PM - 8:50PM

- May 14th, 2026
  - 9:20AM - 10:00AM

- May 15th, 2026
  - 2:39PM - 2:46PM
  - 4:18PM - 4:22PM

- May 18th, 2026
  - 5:55PM - 6:40PM
  - 6:58PM - 

## Configuration for running service checks

The commands defined for the service checks live in the Embedded Ruby template for the NRPE config at `nrpe/templates/nrpe.cfg.erb` 

```ruby
# Disk space check on the root filesystem
# -w 20% : warn when less than 20% free
# -c 10% : critical when less than 10% free
# -p /   : check the root filesystem (not a specific device -- works on any VM)
command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
command[check_sda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sda1

# CPU load check
# -w 5,4,3  : warn when 1-min>5, 5-min>4, 15-min>3
# -c 10,8,6 : critical at higher sustained load
command[check_load]=/usr/lib/nagios/plugins/check_load -w 5,4,3 -c 10,8,6

# Logged-in users check
# -w 5 : warn if more than 5 users logged in simultaneously
# -c 10: critical above 10
command[check_users]=/usr/lib/nagios/plugins/check_users -w 1 -c 10

# Running processes check
# -w 250 : warn above 250 processes
# -c 400 : critical above 400 processes
command[check_procs]=/usr/lib/nagios/plugins/check_procs -w 250 -c 400
command[check_zombie_procs]=/usr/lib/nagios/plugins/check_procs -w 5 -c 10 -s Z

#Others
command[check_mem]=/usr/lib/nagios/plugins/check_mem.pl -f -w 5 -c 1
command[check_filechange]=/usr/lib/nagios/plugins/check_filechange.py -p /var/log/inotify.log -f /etc/

```

Services checked on the NRPE monitored hosts as of 7/5/2026:
- CPU Load
- Disk Space
- Logged-in Users
- Process Count

11/5/2026
- File Change

## NRPE Config Template

Config file based on template in the NRPE config sub-class file: `/nrpe/manifests/config.pp`

```pp
# modules/nrpe/manifests/config.pp
# Deploys the nrpe.cfg configuration file from an ERB template.
# The template inserts the correct mgmt-x FQDN into allowed_hosts.
class nrpe::config {
# Deploy the NRPE configuration file from the ERB template.
# The template has access to all Puppet facts for this node.
file { '/etc/nagios/nrpe.cfg':
ensure => file,
owner => 'root',
group => 'nagios',
mode => '0640', # nagios group can read; others cannot
content => template('nrpe/nrpe.cfg.erb'),
require => Package['nagios-nrpe-server'],
notify => Service['nagios-nrpe-server'],
}
}
```

File for installing NRPE server on monitored machines `/nrpe/manifests/install.pp`

```pp
# modules/nrpe/manifests/install.pp
# Installs the NRPE server daemon and the Nagios monitoring plugins.
# Applied to monitored agent nodes (db-x, app-x, backup-x) only.
# Do NOT apply to mgmt-x.
class nrpe::install {
# NRPE server daemon -- listens on TCP 5666 for check requests
package { 'nagios-nrpe-server':
ensure => present,
}
# Monitoring plugins executed locally by NRPE
# These are the same plugins used by Nagios on mgmt-x
package { 'monitoring-plugins':
ensure => present,
require => Package['nagios-nrpe-server'],
}
}
```

## Nagios Plugins

The plugins directory does not include checks such as `check_mem`

<img width="920" height="191" alt="image" src="https://github.com/user-attachments/assets/a970eddd-ab87-47f1-acc9-acda3b42ddbd" />

## Installing `check_mem` plugin manually

```bash
cd /usr/lib/nagios/plugins/
sudo wget -O check_mem.pl https://raw.githubusercontent.com/justintime/nagios-plugins/master/check_mem/check_mem.pl

```

Verified the `check_mem` Perl script was downloaded

<img width="525" height="38" alt="image" src="https://github.com/user-attachments/assets/f18429b3-82c9-429b-a20d-1ad5bdc81129" />

Installed the `check_mem` Perl script to the NRPE Puppet files directory instead

```bash
cd $MODPATH/nrpe/files
sudo wget -O check_mem.pl https://raw.githubusercontent.com/justintime/nagios-plugins/master/check_mem/check_mem.pl
```

Added the file to the NRPE `install.pp`

```
# Check_mem plugin
file { '/usr/lib/nagios/plugins/check_mem.pl':
  ensure  => file,
  source  => 'puppet:///modules/nrpe/files/check_mem.pl',
  owner   => 'nagios',
  group   => 'nagios',
  mode    => '0755',
  require => Package['monitoring-plugins'],
}
```

## Adding memory check service to the Nagios `config.pp`

```
# --- NRPE service: Memory check ---
nagios_service { 'nrpe-mem':
  service_description   => 'Memory Usage',
  hostgroup_name        => 'my-nrpe-servers',
  target                => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command         => 'check_nrpe!check_mem',
  max_check_attempts    => 3,
  normal_check_interval => 10,
  retry_check_interval  => 2,
  check_period          => '24x7',
  notification_interval => 30,
  notification_period   => '24x7',
  notification_options  => 'w,u,c,r',
  contact_groups        => 'slackgroup',
}
```

## Applied and updated the Puppet config

<img width="646" height="387" alt="image" src="https://github.com/user-attachments/assets/a831389d-4cbb-46a0-ae8a-539dd9a7d6bb" />

Viewed memory usage status on Nagios web interface

<img width="1302" height="704" alt="image" src="https://github.com/user-attachments/assets/d585da44-2ce1-4a9a-94d0-6aefd66f9784" />

Manually tested agent on the app machine and got an error describing the `check_mem` file could not be located

<img width="781" height="228" alt="image" src="https://github.com/user-attachments/assets/dab0509c-7c79-4c94-910b-d122102c21ab" />

Changed `check_mem` file block path

```pp
# Check_mem plugin
file { '/usr/lib/nagios/plugins/check_mem.pl':
  ensure  => file,
  source  => 'puppet:///modules/nrpe/check_mem.pl',
  owner   => 'nagios',
  group   => 'nagios',
  mode    => '0755',
  require => Package['monitoring-plugins'],
}
```

Tested Puppet agent on the app machine, which passed

<img width="776" height="381" alt="image" src="https://github.com/user-attachments/assets/eb1dfa1b-33e8-4ade-b655-dbabf0a1c326" />

Ran the Puppet agent on the app machine

Verified memory was being checked on the app machine from the Nagios web interface

<img width="1507" height="148" alt="image" src="https://github.com/user-attachments/assets/42fd4b68-8efb-4c58-849c-c02ace4cb827" />

Tested Puppet agent on the backup machine and got a passing result:

<img width="647" height="388" alt="image" src="https://github.com/user-attachments/assets/21916516-bdcc-4a7e-8a9e-da1321ef7988" />

Applied changes to the NRPE Puppet config to the backup machine:

<img width="632" height="231" alt="image" src="https://github.com/user-attachments/assets/4bc4524c-eaf3-4a0a-8d6c-f101b28c2516" />

Verified the memory usage was now being checked successfully on the Nagios web interface

<img width="1241" height="96" alt="image" src="https://github.com/user-attachments/assets/51b140c5-308f-4185-8e66-8c2bd6dc36e8" />

## Setting up Zombie Processes check

Added the zombie processes Nagios service to the Nagios config manifest `nagios/manifests/config.pp`

<img width="589" height="237" alt="image" src="https://github.com/user-attachments/assets/27b67d73-541d-4980-b78c-953ea906e587" />

Applied and published the changes

<img width="657" height="409" alt="image" src="https://github.com/user-attachments/assets/74bf287f-272c-4f31-86bb-4df667d33893" />

Verified 'Zombie Processes' check showed as pending.

<img width="513" height="507" alt="image" src="https://github.com/user-attachments/assets/a2006305-c891-423b-8fe7-af7aa1a3f85e" />

Verified 'Zombie Processes' service check was running on the NRPE machines

<img width="654" height="616" alt="image" src="https://github.com/user-attachments/assets/777427a1-7d00-413f-b96d-17d619585d23" />

## Setting up Memory service check for management server group

Copied the `check_mem` Perl file from the NRPE module to the Nagios module

<img width="652" height="67" alt="image" src="https://github.com/user-attachments/assets/b89b3d8f-afa7-437f-9cb0-49b6de283236" />

Added the `check_mem` plugin file into the Nagios `install.pp` manifest

<img width="641" height="348" alt="image" src="https://github.com/user-attachments/assets/0def32e9-5070-4ee8-b66f-3278ead5f8c4" />

Added memory service check for the management server group

<img width="664" height="389" alt="image" src="https://github.com/user-attachments/assets/7d889363-131c-486d-b660-84d0fb28d2ba" />

Applied the new config and got a failed result

<img width="686" height="167" alt="image" src="https://github.com/user-attachments/assets/4ee5ebad-60dc-4482-aab8-be85b76bd321" />

Removed the dependency of the memory service check file on the Nagios monitoring plugins package

<img width="522" height="340" alt="image" src="https://github.com/user-attachments/assets/8d3449ac-a6e1-479d-8626-838121d367d9" />

Applied the Puppet config and got a new dependency error

<img width="835" height="292" alt="image" src="https://github.com/user-attachments/assets/33777dee-62d8-4a1b-8318-95f1fbb576f8" />

Moved the `check_mem` file block inside of the Nagios `config.pp` manifest

<img width="522" height="261" alt="image" src="https://github.com/user-attachments/assets/dd122376-2ce9-4e4e-a18d-32e73bbc3f4b" />

Error returned as the wrong directory for the `check_mem` file was specified

<img width="814" height="119" alt="image" src="https://github.com/user-attachments/assets/fb8704e3-1249-415a-a7c3-7309f542325b" />

Modified source path of the `check_mem` file to `puppet:///modules/nagios/check_mem.pl`

<img width="466" height="232" alt="image" src="https://github.com/user-attachments/assets/46042a6d-e89d-4b38-a2f0-77151a6ebb81" />

Applied the Puppet config on the management machine again.

<img width="828" height="342" alt="image" src="https://github.com/user-attachments/assets/fbbc9273-6fd2-478a-9045-df887e3a97c5" />

The Nagios monitored services could not be read:

<img width="1916" height="584" alt="image" src="https://github.com/user-attachments/assets/15e4a782-592b-4cc8-bfb9-43dd64f7c9f1" />

Found the cause of the problem was the `ppt_commands.cfg` file wasn't being opened due to permissions issues

<img width="824" height="416" alt="image" src="https://github.com/user-attachments/assets/c4bcc9cb-f24c-4dbb-ab0b-7e5dc10a7b2c" />

Set the permissions of the Nagios `conf.d` directory files to have `root` as owner and the `Nagios` group as the group owner

<img width="723" height="311" alt="image" src="https://github.com/user-attachments/assets/32d745d3-c2ad-4641-b294-941562a0da7f" />

Added file entry for `ppt_commands.cfg` in the Nagios `config.pp` manifest

<img width="647" height="220" alt="image" src="https://github.com/user-attachments/assets/69d249b1-3941-4f0f-bf58-a42c7e6212d3" />

Applied new Puppet config

<img width="806" height="163" alt="image" src="https://github.com/user-attachments/assets/f554656c-dfa1-4bbb-9cac-f23883544600" />

Viewed the final culprit of the Nagios crash, the `check_mgmt!mem` command for running the memory check containing an `!`

<img width="759" height="219" alt="image" src="https://github.com/user-attachments/assets/bffa3532-2a6f-497d-8e96-7ae7450bed2a" />

Changed `check_mgmt!mem` command to `check_mgmt_mem`

<img width="672" height="329" alt="image" src="https://github.com/user-attachments/assets/7f9ebed0-6f1e-46ca-9463-6898c4047125" />

Manually removed old `check_mgmt!mem` entry from the `ppt_commands.cfg` file

<img width="754" height="147" alt="image" src="https://github.com/user-attachments/assets/efa27272-211e-4304-8f75-bae17d8ff1af" />

Nagios log showing the description for the memory check for the management servers contained illegal characters

<img width="828" height="202" alt="image" src="https://github.com/user-attachments/assets/c616616e-5569-4328-9b1e-efc3137ff9a6" />

Removed the `(Mgmt)` part from the description

<img width="625" height="315" alt="image" src="https://github.com/user-attachments/assets/67676d4b-92de-4211-a093-cac1c026e29a" />

Applied the updated config

<img width="649" height="390" alt="image" src="https://github.com/user-attachments/assets/8aeb80d3-3f03-4191-af71-2490c338d727" />

Nagios services monitoring interface returned

<img width="1411" height="637" alt="image" src="https://github.com/user-attachments/assets/f808c862-af02-405b-8bb3-fa3cab426cd4" />

Received multiple messages about the memory usage on the management machine being flagged as critical

<img width="490" height="167" alt="image" src="https://github.com/user-attachments/assets/2437ecb0-026f-4d47-a414-d70651d0f540" />

Updated memory service checks to send warnings at 5% free memory and send critical alerts at 1% free

<img width="618" height="106" alt="image" src="https://github.com/user-attachments/assets/b21b4a2e-875f-4268-8b6f-0a4856305c4f" />

Applied the new config

<img width="637" height="337" alt="image" src="https://github.com/user-attachments/assets/b7193b5a-b251-40a2-b344-ced80a67043b" />

Received new message on Slack confirming the memory on the management machine is `OK`

<img width="534" height="142" alt="image" src="https://github.com/user-attachments/assets/cb79c80a-7428-4c74-8030-0146088fad68" />

Verified memory usage showed as `OK` on the Nagios web interface

<img width="1259" height="66" alt="image" src="https://github.com/user-attachments/assets/6f2d79a1-ac49-4a5f-861e-445c63bf8684" />

# Setting up File Change service check

<img width="935" height="46" alt="image" src="https://github.com/user-attachments/assets/9b99c8a5-7c42-4801-80da-2a40b793c920" />

Verified file_change command exists in `nrpe.cfg` file

<img width="932" height="99" alt="image" src="https://github.com/user-attachments/assets/d7d8e7ce-4c28-40cf-bc0f-d745aa5877a8" />

Tested to see if `check_filechange` command existed but only had `check_file_age`

<img width="771" height="40" alt="image" src="https://github.com/user-attachments/assets/63155ead-2fb3-451d-af6f-2f608b9ec898" />

Checked if `check_filechange.py` file exists, as it didn't create it 

<img width="787" height="526" alt="image" src="https://github.com/user-attachments/assets/3cc7b0b1-7173-4aa9-99be-8cf28fffc58a" />

Pasted file content from[check_filechange.py](https://github.com/rc48807/check_filechange/blob/master/check_filechange.py)

<img width="224" height="57" alt="image" src="https://github.com/user-attachments/assets/c6e7ad76-2d97-48ab-b34c-f0b0bbbc3c28" />

`check_filechange.py` plugin now exists and also made it executable using:

`sudo chmod +x /usr/lib/nagios/plugins/check_filechange.py`

<img width="661" height="64" alt="image" src="https://github.com/user-attachments/assets/8a7fa0fe-ca99-4b0d-b8d1-0c08c219154b" />

Tested to see the file works, but had to shebang from `python` to `python3`

<img width="273" height="43" alt="image" src="https://github.com/user-attachments/assets/189a71bd-3d46-4b13-9f9b-987093fa0e65" />

Updated the shebang

<img width="923" height="69" alt="image" src="https://github.com/user-attachments/assets/28c46b7b-8a73-4c5a-a887-51c47652a388" />

Tested the plugin to see if it'll work and got an error for invalid log file as it hasn't been created

<img width="660" height="109" alt="image" src="https://github.com/user-attachments/assets/0745ca2c-f7df-4a2a-a0b3-1175441a6179" />

Created the `inotify.log` file

<img width="521" height="88" alt="image" src="https://github.com/user-attachments/assets/53c7ab9a-d72a-4500-8e29-ea110447c904" />

Installed inotify tools required for this plugin using `sudo apt install inotify-tools`

<img width="934" height="65" alt="image" src="https://github.com/user-attachments/assets/cfd89dad-581e-48bf-823e-50ce4f6b6678" />


Started inotify logging manually using `sudo inotifywait -mrd /etc/ -e access,modify,attrib,open,move,create,delete -o /var/log/inotify.log &`

<img width="923" height="152" alt="image" src="https://github.com/user-attachments/assets/6a0fd8c9-935e-4a5e-80e2-45cbd9c4d0b3" />

Tested the plugin again and got logs, so now working

<img width="926" height="66" alt="image" src="https://github.com/user-attachments/assets/11d01101-4941-4fc9-b255-3fa273d90aca" />

Tested it on the management server and got results

<img width="787" height="279" alt="image" src="https://github.com/user-attachments/assets/27c5ff2f-c69f-44c4-a947-236e1a8c599e" />

Added the service definition in `/etc/nagios4/conf.d/ppt_services.cfg`

<img width="1487" height="574" alt="image" src="https://github.com/user-attachments/assets/c4758184-8b23-4b2c-91c7-fad7c918f9f0" />

Viewed File Change status on Nagios web interface

## Setting up NRPE DNS Check

- Added new Monitored Service class for the Nagios Puppet module `nagios/manifests/monitored_service.pp`

<img width="665" height="522" alt="image" src="https://github.com/user-attachments/assets/6267d060-ff7a-480a-a631-b03cafa4e7c4" />

- Added NRPE command for DNS check in NRPE config template

<img width="653" height="174" alt="image" src="https://github.com/user-attachments/assets/d6a7cf92-62c6-469b-9a54-de357dee2b03" />

- Added NRPE DNS check in the Nagios config manifest using the Monitored Service Define

<img width="563" height="337" alt="image" src="https://github.com/user-attachments/assets/1121ef56-e727-4dc8-b8f1-5308b376ac16" />

- Applied new Puppet config

<img width="842" height="436" alt="image" src="https://github.com/user-attachments/assets/6b6a65d2-3670-47b5-b721-3bac2edb3d89" />

- Nagios broke

<img width="950" height="411" alt="image" src="https://github.com/user-attachments/assets/4009f2ea-8617-4091-b437-ed29df3f3086" />

- Inspected Nagios log file and found the problem was with the group defined in the DNS check block, which was set to `my-dns-servers`

<img width="849" height="85" alt="image" src="https://github.com/user-attachments/assets/7548e713-5186-4063-ba52-f2fec91106ad" />

- Updated the group to `my-nrpe-servers`

<img width="420" height="115" alt="image" src="https://github.com/user-attachments/assets/dc28d40e-e84b-414f-b34a-8e72788956f1" />

- Applied the new Puppet changes

<img width="831" height="463" alt="image" src="https://github.com/user-attachments/assets/eabf0f11-1716-4a74-9039-3ab1144b0ec0" />

- DNS Lookup set to Pending

<img width="751" height="544" alt="image" src="https://github.com/user-attachments/assets/c61debc7-c56b-436b-9e62-eccbc10c2ab8" />

- DNS Lookup on both the App and DB machines show as OK

<img width="800" height="493" alt="image" src="https://github.com/user-attachments/assets/788eee09-3241-4b1d-be3c-286d76fe74a4" />

- DNS Alerts from the backup and app machines showed on our Slack channel

<img width="508" height="175" alt="image" src="https://github.com/user-attachments/assets/bd068681-fdec-43ad-82ca-73acfd370725" />

- Verified DNS checks across the NRPE managed machine appeared operational

<img width="799" height="737" alt="image" src="https://github.com/user-attachments/assets/17dc2f8a-401e-4b08-b745-25b11870fbf3" />

## Setting up Management CPU Load Check

- Add the service check block to the Nagios config manifest
<img width="634" height="336" alt="image" src="https://github.com/user-attachments/assets/7eeee12f-b0f1-4bf6-9b26-58a3cc4af325" />

- Applied the changes
<img width="641" height="540" alt="image" src="https://github.com/user-attachments/assets/040f11d4-2a8b-4dcb-8e9f-71190de04d07" />

- Viewed the Pending service check on the Nagios web interface
<img width="799" height="37" alt="image" src="https://github.com/user-attachments/assets/af69cc62-5e03-45ab-b4fe-49c6894f4f23" />

- Verified the CPU load on the management server was OK
<img width="769" height="92" alt="image" src="https://github.com/user-attachments/assets/35f9ac25-9668-4f8a-8a86-d202823b141b" />

## Setting up File Change service on Management machine

- Downloaded the raw Nagios File Change Python Script from GitHub and saved it to the files directory in the Nagios module
- Couldn't run it as it was run without Python

<img width="635" height="244" alt="image" src="https://github.com/user-attachments/assets/54dc73f5-da38-4268-99f8-6adc78d3ccd2" />

- Updated the script to use the Python3 executable

<img width="750" height="64" alt="image" src="https://github.com/user-attachments/assets/0e5a0479-2b5a-4bcc-84b0-3074a660a9f6" />

- Ran the script and got an error saying the log file couldn't be found

<img width="738" height="98" alt="image" src="https://github.com/user-attachments/assets/df47d48c-f46a-4a07-8350-ef95e39ba340" />

## Adding Management Server Disk check

- Added service check to the Nagios config manifest

<img width="635" height="340" alt="image" src="https://github.com/user-attachments/assets/5d3ccf74-9546-43d6-9bab-706109ca3c3c" />

- Applied config

<img width="744" height="476" alt="image" src="https://github.com/user-attachments/assets/3d862839-1bc3-4c9b-ab85-dcf35af160a2" />

- Verified Disk Space showed as Pending on the Nagios web interface

<img width="729" height="49" alt="image" src="https://github.com/user-attachments/assets/0cde2a48-463f-4b7b-b692-9f765ea7de4f" />

- Verified Disk Space showed as OK

<img width="703" height="47" alt="image" src="https://github.com/user-attachments/assets/74f87179-4fcb-4a35-85ba-7856b93268e7" />

## Setting up the Logged-in users check on Management Server

- Added check for monitoring logged-in users on the management server
<img width="604" height="191" alt="image" src="https://github.com/user-attachments/assets/a1475af9-b6a1-4f79-815a-8d1665a6c0d1" />

- Applied the new Puppet config
<img width="745" height="498" alt="image" src="https://github.com/user-attachments/assets/d024b1d7-62fe-457b-959c-027286a0854b" />

- Verified the check showed as OK on the Nagios web interface
<img width="762" height="117" alt="image" src="https://github.com/user-attachments/assets/f6c00613-2d3f-4678-b342-9871ff9c31e0" />

## Added HTTP Check for Web servers

- Added web servers group to Nagios config manifest
- Added the management and the app machines to web servers group
<img width="424" height="94" alt="image" src="https://github.com/user-attachments/assets/fd2f0a0d-562c-4aff-a23c-22a4d06fa9d8" />

- Added HTTP service check for web servers group in Nagios config manifest

<img width="803" height="210" alt="image" src="https://github.com/user-attachments/assets/6983c889-ef03-4527-a730-4b8195fd8b0d" />

- Applied the config
<img width="817" height="431" alt="image" src="https://github.com/user-attachments/assets/153e0f66-d980-490e-96f5-8d26b7ec758e" />

- Verified the HTTP service checks showed as OK on the Management and App machines

<img width="767" height="134" alt="image" src="https://github.com/user-attachments/assets/5a24c20e-a75d-400e-a7b4-1f43cedef3e3" />

<img width="786" height="196" alt="image" src="https://github.com/user-attachments/assets/eb23ae39-4ac9-4989-a1e6-7a88c8d346bf" />

Manually removed NRPE file change service check from the `/etc/nagios4/conf.d/ppt_services.cfg` file

<img width="1017" height="462" alt="image" src="https://github.com/user-attachments/assets/68db9bd7-1f06-4449-94c0-9ea015623705" />

Applied change on app machine

<img width="1017" height="310" alt="image" src="https://github.com/user-attachments/assets/b36143a7-8a47-4719-a7cd-0673f9114a75" />

Manually reloaded Nagios on the management server

<img width="1017" height="310" alt="image" src="https://github.com/user-attachments/assets/b95cdbb6-46fc-447a-9d71-3e2f3c0382e3" />

Verified File Change service disappeared from Nagios UI

<img width="895" height="668" alt="image" src="https://github.com/user-attachments/assets/27cfa187-94f7-4ac8-b9b2-cfe6e7ced42f" />

## Repairing the file change checks

- Installed the Inotify service on the management server

- Created the Inotify directory
- Created the Inotify log file
- Set the Nagios user and group to own the directory and log file

<img width="728" height="281" alt="image" src="https://github.com/user-attachments/assets/721c4952-d7df-4bea-83db-13878b6e3c4b" />

- Created the `systemd` service file for Inotify

<img width="622" height="257" alt="image" src="https://github.com/user-attachments/assets/103e8359-a786-4dd8-918a-f102fe59b3c0" />

- Reload the `systemctl` daemon and attempted to start the Inotify service but got an error

<img width="622" height="136" alt="image" src="https://github.com/user-attachments/assets/d43ddb36-274b-4a60-ac96-ff91664ecba6" />

- Changed some of the Inotify `systemd` file's syntax

<img width="622" height="195" alt="image" src="https://github.com/user-attachments/assets/4f0187ca-1fd8-41a5-af83-9393567a9c32" />

- Inspected Inotify service logs to find root cause of service not starting

<img width="1280" height="234" alt="image" src="https://github.com/user-attachments/assets/8f63c495-965b-4031-b9f2-8edeeb02b7ba" />

Stopped making Inotify service

Downloaded the `checkfilechange.py` to my home directory using
```bash
wget https://raw.githubusercontent.com/rc48807/check_filechange/refs/heads/master/check_filechange.py
```
Changed the file to be executable

<img width="562" height="49" alt="image" src="https://github.com/user-attachments/assets/eb6e7eba-2db8-449f-abc7-e61483c529df" />

Tried executing the script with:
```bash
./check_filechange.py
```
Had to change the following line to use the `python3` executable instead of the old `python` executable.

<img width="562" height="49" alt="image" src="https://github.com/user-attachments/assets/27348412-83b3-4c20-8861-9fc957c11340" />

This meant I could now run the script with `./check_filechange.py`

Ran the script to monitor the `/home` directory on the management machine

<img width="703" height="51" alt="image" src="https://github.com/user-attachments/assets/2ae33bee-19e7-4bc4-ac16-bca437f955a6" />

Manually backed up the Inotify log files on the database, app and backup machines, and uninstalled Inotify

<img width="1597" height="695" alt="image" src="https://github.com/user-attachments/assets/1929839f-8d85-4a52-a448-6aede3080668" />

## Created Bash script to monitor directory changes

<img width="670" height="300" alt="image" src="https://github.com/user-attachments/assets/fb545303-8fdd-4435-9840-ea9c3534bb5d" />

Tweaked the script slightly to send the appropriate messages

<img width="749" height="439" alt="image" src="https://github.com/user-attachments/assets/a8f62e04-ebc6-436d-b710-14cd7ea4ba03" />

Added functionality to the script to have logs per directory and a file tracking the number of changes within that directory

<img width="664" height="542" alt="image" src="https://github.com/user-attachments/assets/f35743e3-c0b7-461e-a8de-d15356bba137" />

Ran the script in as `sudo` and got appropriate script feedback about file changes

<img width="1276" height="389" alt="image" src="https://github.com/user-attachments/assets/ed46017d-2e33-433c-a46c-0127ca6068ea" />

Copied the script to the Nagios plugins directory

<img width="589" height="38" alt="image" src="https://github.com/user-attachments/assets/4499b8e0-4cdd-4da7-98a4-1741437a08bf" />

Added new `systemd` service file for the File Monitor service

<img width="518" height="164" alt="image" src="https://github.com/user-attachments/assets/a5d452fb-7bb2-4cba-a7a2-0c3576c6deb8" />

Refreshed the `systemctl` daemon and sucesfully enabled the service

<img width="669" height="234" alt="image" src="https://github.com/user-attachments/assets/af066284-ee6b-4af5-a260-6d08076f3342" />

## Adding Management DNS check

Added the Management DNS check to the Nagios config manifest

<img width="698" height="178" alt="image" src="https://github.com/user-attachments/assets/e580a024-3123-45ac-989d-18a8040b6eaf" />

Applied the config

<img width="904" height="359" alt="image" src="https://github.com/user-attachments/assets/057bf6f0-0e5c-4dfd-aa5f-4f95c3da7824" />

## Adding Swap Usage to Management
 
<img width="548" height="132" alt="image" src="https://github.com/user-attachments/assets/9c1da7db-809d-4a91-95c3-8526b335765e" />

- Ran the puppet server and changes were applied to the other machines 
<img width="864" height="763" alt="image" src="https://github.com/user-attachments/assets/db607a8a-68db-4a82-812f-1eb9e95cdacc" />

## Adding APT to Management

Added the APT check command for nrpe
<img width="621" height="36" alt="image" src="https://github.com/user-attachments/assets/626c17cc-e79d-40bb-9389-2dea9cccf0ee" />

Added Packet check to `config.pp`

<img width="554" height="137" alt="image" src="https://github.com/user-attachments/assets/81b8faf3-e08e-4506-a19e-d4262146c0d5" />

Ran the puppet agent

## Creating Swap Management Service Check

<img width="790" height="239" alt="image" src="https://github.com/user-attachments/assets/f9794f39-5d6f-43ec-9c70-28f57d6f14c8" />

Viewed it on the Nagios Web Service 

<img width="598" height="360" alt="image" src="https://github.com/user-attachments/assets/86f97944-76ca-44d2-8124-3c23217281f6" />

Removed ICMP and APT checks on NRPE machines

<img width="848" height="471" alt="image" src="https://github.com/user-attachments/assets/7ef46e06-bc82-4f6b-a95c-cea8bdd24249" />

Applied new Puppet config

<img width="848" height="297" alt="image" src="https://github.com/user-attachments/assets/8ef7fb86-4095-42d1-ac77-c199e0ff0498" />

## Modifying new File Change Bash script

<img width="922" height="648" alt="image" src="https://github.com/user-attachments/assets/7631455e-9903-48b2-9192-438e2317397f" />

Added named parameters

<img width="422" height="212" alt="image" src="https://github.com/user-attachments/assets/d776bdb8-24dc-49dc-8a8d-c96a3816264e" />

Tested script with parameter values

<img width="756" height="87" alt="image" src="https://github.com/user-attachments/assets/32d9f51e-7357-4ebc-89bd-2913da208da2" />

Ran script, created file on home directory, inspected log file
Log file appeared to be empty

<img width="1284" height="157" alt="image" src="https://github.com/user-attachments/assets/4e6499c6-4124-4096-a490-abaaaac40ad8" />

Realized the issue was because of the missing variable `LOGFILE`

<img width="887" height="575" alt="image" src="https://github.com/user-attachments/assets/5938c378-3354-409c-a2f4-7db08fba420f" />

Struggled to write to log file because of permissions issues

<img width="1517" height="179" alt="image" src="https://github.com/user-attachments/assets/962731c9-d52d-4054-91b3-62b8f4348184" />

Ran the script as root by using `sudo`
Log file successfully written to

<img width="1426" height="191" alt="image" src="https://github.com/user-attachments/assets/8f564b1a-48fa-47ac-961d-1b20741070ee" />

Added multi-directory monitoring

<img width="793" height="661" alt="image" src="https://github.com/user-attachments/assets/3d29d7cf-5114-4e77-be8c-a010fd7dd334" />

Manually tested script to monitor the `/home`, `/etc` and `/opt` directories

<img width="894" height="214" alt="image" src="https://github.com/user-attachments/assets/182bdd11-486f-40ad-9b9d-d7cc2babf60b" />

























