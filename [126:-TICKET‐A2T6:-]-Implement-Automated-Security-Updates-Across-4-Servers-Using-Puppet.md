## Event Information

| Field | Details |
|---|---|
| **Event Summary** | Development and deployment of a Puppet module (`auto_updates`) to automatically run `apt-get update` every 48 hours across all four servers, with logs stored in `/var/log/system_updates/`. |
| **Date Implemented** | Tue Jun 9 2026 |
| **Status** | Completed |
| **Servers Affected** | `mgmt-c`, `app-c`, `db-c`, `backup-c` |
| **Module Path** | `/etc/puppetlabs/code/modules/auto_updates` |
| **Log Path** | `/var/log/system_updates/update.log` |

---

### Module Design

The module consists of two resources:

- A `file` resource that ensures the log directory `/var/log/system_updates/` exists with correct ownership and permissions.
- A `cron` resource that schedules `apt-get update` to run every 48 hours as root, with output redirected to the log file.

---

### Implementation Steps

**1. Created the module directory structure on `mgmt-c`.**

```bash
sudo mkdir -p /etc/puppetlabs/code/modules/auto_updates/manifests
```

**2. Created the module manifest at `/etc/puppetlabs/code/modules/auto_updates/manifests/init.pp`.**

```puppet
class auto_updates {

  file { '/var/log/system_updates':
    ensure => directory,
    owner  => 'root',
    group  => 'root',
    mode   => '0755',
  }

  cron { 'apt_auto_update':
    ensure  => present,
    command => '/usr/bin/apt-get update >> /var/log/system_updates/update.log 2>&1',
    user    => 'root',
    hour    => '*/48',
    minute  => '0',
  }

}
```

<img width="935" height="436" alt="image" src="https://github.com/user-attachments/assets/6406416f-2800-446f-9379-25b8659baf64" />

**3. Added `include auto_updates` to all four node blocks in `site.pp`.**

`site.pp` is located at `/etc/puppetlabs/code/environments/production/manifests/site.pp`. The `include auto_updates` line was added to the `mgmt-c`, `app-c`, `db-c`, and `backup-c` node blocks.

<img width="481" height="441" alt="image" src="https://github.com/user-attachments/assets/e338df6b-32ed-43df-aec7-f68542a8a0a5" />

**4. Validated the manifest syntax — no errors returned.**

```bash
puppet parser validate /etc/puppetlabs/code/environments/production/manifests/site.pp
```

**5. Ran the Puppet agent on `mgmt-c` — log directory and cron job successfully created.**

```bash
sudo puppet agent -t --server=mgmt-c.oe2.org.nz
```

<img width="999" height="145" alt="image" src="https://github.com/user-attachments/assets/a088196a-40a9-40a6-8efa-8a5ebb4bc662" />

**6. Ran the Puppet agent on `backup-c` — changes successfully applied.**

```bash
sudo puppet agent -t --server=mgmt-c.oe2.org.nz
```

<img width="1003" height="162" alt="image" src="https://github.com/user-attachments/assets/c19813c0-24d5-4a8c-b879-e420ba8b2180" />

**7. Ran the Puppet agent on `db-c` — changes successfully applied.**

```bash
sudo puppet agent -t --server=mgmt-c.oe2.org.nz
```

<img width="877" height="153" alt="image" src="https://github.com/user-attachments/assets/d437865d-3e22-4700-a578-3c10b6e3f357" />

**8. Ran the Puppet agent on `app-c` — changes successfully applied.**

```bash
sudo puppet agent -t --server=mgmt-c.oe2.org.nz
```

<img width="887" height="104" alt="image" src="https://github.com/user-attachments/assets/1b09d945-e71e-41ab-85b7-ce55bb1bc369" />

**9. Verified the log directory and cron job were present on all servers.**

```bash
sudo crontab -l -u root
ls -la /var/log/system_updates/
```

<img width="922" height="286" alt="image" src="https://github.com/user-attachments/assets/1d546f5d-1a52-4ce2-af1d-b828be3c8a9a" />

---

### Testing and Validation

**Idempotency Test**

The Puppet agent was run a second time on `mgmt-c`. No `auto_updates` notices appeared, confirming the module is idempotent — Puppet recognised the resources were already in the correct state and made no changes.

```bash
sudo puppet agent -t --server=mgmt-c.oe2.org.nz
```

<img width="1022" height="378" alt="image" src="https://github.com/user-attachments/assets/2eeb6698-6113-4db0-9603-f1b021bd87c0" />

**Manual Log Write Test**

The update command was triggered manually on each server to confirm the log file is written correctly. The `sudo bash -c` wrapper is required so the redirect runs as root, matching how the cron job executes.

```bash
sudo bash -c '/usr/bin/apt-get update >> /var/log/system_updates/update.log 2>&1'
cat /var/log/system_updates/update.log
```

Results on `db-c`:

<img width="1022" height="422" alt="image" src="https://github.com/user-attachments/assets/09297406-7f37-4168-ba3a-76078627f77a" />

Results on `mgmt-c`:

<img width="1012" height="276" alt="image" src="https://github.com/user-attachments/assets/5f0f73de-06e5-43ae-98de-c2329e8b5890" />

Results on `app-c`:

<img width="1020" height="441" alt="image" src="https://github.com/user-attachments/assets/820e6d7b-9615-4dd6-bf0e-118d1e6476ad" />

Results on `backup-c`:

<img width="1012" height="344" alt="image" src="https://github.com/user-attachments/assets/a2a0db09-6d6c-4f86-8132-82be7577fb23" />

---

## Tools and Systems Used

- **Puppet** — module authoring and agent deployment
- **apt-get** — Ubuntu package manager used for system updates
- **cron** — scheduled task execution
- **site.pp** — Puppet node classification manifest
- **systemctl / puppet agent** — service and agent management

---

## Lessons Learned

- Puppet's `cron` resource manages root crontabs cleanly and is idempotent by default — re-running the agent will never duplicate the job.
- Shell redirects in cron commands must run as root end-to-end; wrapping in `bash -c` ensures the redirect has the same privileges as the command itself.
- Adding a module to `site.pp` and running the agent on each node is all that is needed to deploy consistently across the entire infrastructure.