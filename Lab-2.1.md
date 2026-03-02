## Samuel
Start: 3rd March 2026, **8.48am**

### Task 1: 
SSHed into Backup VM and ran the command `pstree -p`

<img width="532" height="518" alt="image" src="https://github.com/user-attachments/assets/4c862775-ba22-4ec8-a4e0-89ba24d3dd70" />

What is **PID** 1?

PID 1 is the first user-mode process loaded by the Linux Kernel, known as **init**

Three children services of `systemd`:
- `systemd-journal`
- `cron`
- `sshd`

Verifying `systemd` is PID 1

<img width="463" height="63" alt="image" src="https://github.com/user-attachments/assets/ff60aa60-6c53-43a7-af14-1dc55b19b220" />

### Task 2:

(a): Listed the number of service unit files installed on the backup machine and listed some of the service unit files using the `systemctl list-unit-files` command

<img width="715" height="255" alt="image" src="https://github.com/user-attachments/assets/1740a679-5522-4819-a490-bc7c4167c585" />

(b): Inspected the service unit file of `ssh.service`

<img width="502" height="497" alt="image" src="https://github.com/user-attachments/assets/e3f4fc6f-7b2d-402d-9779-6bb0b04eb90d" />

The `After=` directive ensures the current service starts after the listed units have run successfully

(c): 
* The `enabled` status means the unit is configured to start at boot time
* The `disabled` status means the unit is not configured to start at boot time
* The `static` status means the unit does not contain an `Install` section, meaning it cannot be enabled by `systemctl enable` or `disable`. Static services are typically meant to be dependencies of other units

### Task A: 
Wrote the script for the basic 'Hello World' service and name it `hello.sh`

Ran the script then killed it

<img width="717" height="146" alt="image" src="https://github.com/user-attachments/assets/582f6c77-baed-4948-933a-0fe157e9fa64" />

<img width="765" height="110" alt="image" src="https://github.com/user-attachments/assets/60e49548-c946-4c58-9ec6-48328e9d66d5" />

Pushed [`hello.sh`](https://github.com/Mapuhn1/group-c/blob/main/Lab2.1/hello.sh) to the folder for this lab on this repo

Registering, Starting and Inspecting `hello.service`

<img width="938" height="418" alt="image" src="https://github.com/user-attachments/assets/8e91ba2f-d628-4aff-8bea-1e0cac3ccc83" />

## Hazel
