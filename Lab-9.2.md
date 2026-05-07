Timestamp:
- May 7th, 2026
  - 10:15 AM - 12:35 PM
  - 5:15 PM - 5:20PM
  - 5:40 PM - 5:48PM
  - 6:49 PM - 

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

