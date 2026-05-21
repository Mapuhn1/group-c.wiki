## Adding SSH tunnels to access Prometheus and Node Exporter UIs

Added tunnel between my local port `9090` and the backup machine's port `9090`

<img width="238" height="73" alt="image" src="https://github.com/user-attachments/assets/f9db8ea3-b3eb-43ff-bf4e-4fa0ba6b25b6" />

Verified I could access Prometheus web UI via `localhost:9090`

<img width="518" height="397" alt="image" src="https://github.com/user-attachments/assets/98eeda12-2b85-49e6-9e4f-e058b3a9542f" />

Added tunnel entry for Node Exporter UI

<img width="364" height="82" alt="image" src="https://github.com/user-attachments/assets/9e0e8c7e-67d4-4935-bbc8-851d230e1aff" />

Verified I could access Node Exporter web UI via `localhost:9100`

<img width="511" height="371" alt="image" src="https://github.com/user-attachments/assets/5cd9472e-db6a-4f1a-af65-ea0ab9b98905" />

## Adding more alert rules

Added alert rules for the following alert types:

- **HighCPULoad** — triggers when CPU usage stays above 85% for 5 minutes  
- **HighDiskUsage** — fires when a filesystem exceeds 85% usage for 10 minutes  
- **TooManyLoggedInUsers** — alerts when more than 5 user sessions are active for 5 minutes  
- **HighMemoryUsage** — warns when memory usage exceeds 85% for 5 minutes  
- **HighSwapUsage** — triggers when swap usage goes above 50% for 5 minutes  

<img width="646" height="692" alt="image" src="https://github.com/user-attachments/assets/8459da4a-7d50-4e78-9743-a5d7c32fe143" />

Validated the `rule1.yml` file

<img width="441" height="54" alt="image" src="https://github.com/user-attachments/assets/bcac6226-6ac8-44d1-a92b-88c2f8f19fc5" />

Restarted and viewed status of the Prometheus `systemd` service

<img width="628" height="248" alt="image" src="https://github.com/user-attachments/assets/c5f4d4cd-83b0-4958-9ee4-a9d8c082791c" />

Viewed the new alert rules from the Prometheus web UI

<img width="627" height="687" alt="image" src="https://github.com/user-attachments/assets/7e72563b-f787-46bc-972f-b8cc50f76268" />

Inspected the alerts, and discovered a false negative alert for the High Memory Usage

<img width="653" height="371" alt="image" src="https://github.com/user-attachments/assets/3ba4fb84-de88-46e3-bfd8-a7ba598cb03b" />

Had to update from free memory to used memory

<img width="381" height="111" alt="image" src="https://github.com/user-attachments/assets/295a289a-3114-498b-a002-5b7e66fbeb5b" />

## Adding more record rules

- `node_memory_used_percent` — calculates percentage of memory used

- `node_cpu_usage_percent` — CPU usage percentage per instance

- `node_disk_usage_percent` — disk usage percentage per filesystem

- `node_logged_in_users` — number of active user sessions

- `node_swap_usage_percent` — swap usage percentage

<img width="616" height="339" alt="image" src="https://github.com/user-attachments/assets/806d1f4e-62a3-418b-a48c-ac47ad251732" />











