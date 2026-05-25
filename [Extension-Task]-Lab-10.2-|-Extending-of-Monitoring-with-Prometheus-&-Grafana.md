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

Validated `rule1.yml`

<img width="608" height="43" alt="image" src="https://github.com/user-attachments/assets/287901f1-1eed-452b-b59a-4cf82ac64811" />

Verified the rules appeared on the Prometheus UI

<img width="640" height="381" alt="image" src="https://github.com/user-attachments/assets/91cfd1b1-789f-46b0-9c86-c574928c0eaf" />

Executed the `node_memory_used_percent` metric to obtain free memory in a percentage value

Yet again I was still getting false negatives about memory usage

<img width="640" height="381" alt="image" src="https://github.com/user-attachments/assets/c3458fbc-f84c-411e-93c8-75c44ebddab3" />

Had to update the record rule `node_memory_used_percent` to use available memory

<img width="482" height="63" alt="image" src="https://github.com/user-attachments/assets/ed4021ac-8289-4579-857b-19cfa1aec9c7" />

Received a sharp graph drop as expected

<img width="631" height="513" alt="image" src="https://github.com/user-attachments/assets/ead1e167-19b5-4011-b3f8-3a86d4fe34dc" />

Verified Grafana displayed correct exported values from Node Exporter for the following metrics:
- Total CPU Usage
- RAM Usage
- Swap Usage

<img width="582" height="494" alt="image" src="https://github.com/user-attachments/assets/772c3bcf-ad60-45ae-85f9-0d9dc4a7cc17" />


Raw values graphed on Prometheus UI:
- Total CPU Usage
<img width="633" height="478" alt="image" src="https://github.com/user-attachments/assets/af460b79-cd30-4d23-b498-968788a3d513" />

- Total Memory Usage
<img width="582" height="494" alt="image" src="https://github.com/user-attachments/assets/edcca069-f77b-4faa-a257-c5cf1514806a" />

- Total Swap Usage
<img width="582" height="494" alt="image" src="https://github.com/user-attachments/assets/3016ef82-8314-4835-b0f2-0fb982c5c1a0" />

> **Note:** Swap usage is at 0% because it is actually at 0% used.

## Deploying Prometheus and Node Exporter via Puppet

### Deploying Prometheus

Prometheus targets:
- `backup-c`

Node Exporter targets:
- `mgmt-c`
- `app-c`
- `db-c`

Created the Prometheus module directory

<img width="444" height="53" alt="image" src="https://github.com/user-attachments/assets/580b2e39-c268-4dd1-a55e-f87fceac09e4" />



Created the `prometheus.yml.erb` file in Prometheus template directory

<img width="562" height="404" alt="image" src="https://github.com/user-attachments/assets/13f2b51d-0def-49b0-8878-f7f7a35c5e27" />


Added `rule1.yml.erb` file in template directory

<img width="616" height="304" alt="image" src="https://github.com/user-attachments/assets/7950d7af-0fbd-4a12-9873-2f07b1d17827" />

Added `rule2.yml.erb` file in template directory

<img width="619" height="339" alt="image" src="https://github.com/user-attachments/assets/b5b3db45-bc37-47a7-95d2-3c13757e34cf" />

Updated `site.pp` to include Prometheus and Node Exporter deployment

<img width="471" height="673" alt="image" src="https://github.com/user-attachments/assets/557db0a6-83c6-4495-90db-5130510a95a9" />

Tried running the agent on App machine but encountered an error 

<img width="730" height="146" alt="image" src="https://github.com/user-attachments/assets/5b374162-8e52-40ec-9d38-148f4fae3a9f" />

Updated the Prometheus class in `init.pp` to take parameters

<img width="440" height="292" alt="image" src="https://github.com/user-attachments/assets/e0c97444-f105-4bc8-8ee9-e0b95dd0fd03" />

Created a `server.pp` file within the manifests folder 

<img width="666" height="316" alt="image" src="https://github.com/user-attachments/assets/be5cb494-7150-4614-a88a-ccc52b648afe" />

Replaced the `server.pp` with a `server.pp` file to configure and start the Prometheus `systemd` service 

<img width="413" height="298" alt="image" src="https://github.com/user-attachments/assets/9e82c894-9219-42b0-bd23-a7825f4ae0f0" />

Changed the rule file paths in the Prometheus `.yml` ERB template

<img width="413" height="298" alt="image" src="https://github.com/user-attachments/assets/aa6cb6e3-b922-40cc-b1cb-9ace039c549b" />

Created a template file for the Prometheus `systemd` service file

<img width="413" height="298" alt="image" src="https://github.com/user-attachments/assets/fc6efe82-edb8-4cc5-8b16-b74dffbc2ff9" />

Linked the Puppet module to the backup node in the main `site.pp`

<img width="224" height="116" alt="image" src="https://github.com/user-attachments/assets/6ca344fa-365b-480d-9b9e-8eb47ced49f9" />

Manually tested agent on the management machine

<img width="610" height="299" alt="image" src="https://github.com/user-attachments/assets/0facecdb-2774-45dc-84e7-20fd16118571" />

### Deploying Node Exporter

Created the `init.pp`

<img width="436" height="132" alt="image" src="https://github.com/user-attachments/assets/5f8ccb41-9340-45b4-b075-0e357c11d570" />

Created the `install.pp`

<img width="597" height="426" alt="image" src="https://github.com/user-attachments/assets/50a7f42e-78fe-46fd-9d9f-e2069e6a4458" />

Created the `service.pp`

<img width="597" height="426" alt="image" src="https://github.com/user-attachments/assets/2898709c-b732-4261-83fe-c2f8dcdc9d0a" />

Created the ERB template for the Node Exporter `systemd` file

<img width="498" height="210" alt="image" src="https://github.com/user-attachments/assets/87ccf582-8c2a-4ad0-9839-8f59ebf43852" />

Imported the Node Exporter module into the main `site.pp` to the backup node

<img width="205" height="129" alt="image" src="https://github.com/user-attachments/assets/dd5b542f-fe47-404f-b85f-edeb7710ee35" />

Deploying Node Exporter to the management machine

Added the management node in the `prometheus.yml.erb` file

<img width="460" height="304" alt="image" src="https://github.com/user-attachments/assets/41f75ec1-33f8-4fa1-9708-0dbf268ebba8" />

Imported the Node Exporter module into the management node

<img width="245" height="180" alt="image" src="https://github.com/user-attachments/assets/4e034e95-2b7c-4c88-8ae1-8e7639af1c69" />

Manually tested the Puppet agent and verified the Node Exporter service was active on the management machine:

<img width="469" height="501" alt="image" src="https://github.com/user-attachments/assets/df1ddfa9-8586-4df0-b09f-567df4d6fe4f" />

The Node Exporter instance wasn't showing up for the management machine on the Prometheus web UI

<img width="954" height="415" alt="image" src="https://github.com/user-attachments/assets/5b5e8930-4a32-438d-b7bc-4443130b2d83" />

Changed hostname to IP address for the management machine scrape target

<img width="409" height="299" alt="image" src="https://github.com/user-attachments/assets/35bec914-3357-45ee-a2cc-97ef40514edc" />

Had to change node exporter targets to an array

<img width="445" height="267" alt="image" src="https://github.com/user-attachments/assets/a8526014-c813-492c-a034-c8cf96dcc880" />

Verified the management machine appeared as a scrape config target

<img width="757" height="323" alt="image" src="https://github.com/user-attachments/assets/244d426e-5a2a-4a2a-9e31-5902ab1a1db2" />

<img width="916" height="421" alt="image" src="https://github.com/user-attachments/assets/e572ebaa-4efa-4b43-9013-5d40a0e5340a" />

#### How to add a new node to Node Exporter

- Login to the management machine
- Go the main `site.pp` Puppet manifest and import the Node Exporter class into the node

File location: `/etc/puppetlabs/code/environments/production/manifests/site.pp`

<img width="268" height="178" alt="image" src="https://github.com/user-attachments/assets/a6743652-2ca9-449b-80ec-c2ec112a4311" />

> **Note:** Add the `include node_exporter` directive within the node block to import the Node Exporter module

<img width="268" height="178" alt="image" src="https://github.com/user-attachments/assets/ad01d4bb-5cab-4b1b-a6e8-6cbb9aa17409" />

<img width="405" height="269" alt="image" src="https://github.com/user-attachments/assets/fe5d33fc-7c9d-4486-b502-7a580720e54e" />

- Add the node as a scrape target within the main Prometheus `.yml` file
File location: `/etc/puppetlabs/code/modules/prometheus/templates/prometheus.yml.erb`

<img width="405" height="269" alt="image" src="https://github.com/user-attachments/assets/ee1d7cd6-0e01-4a27-bb4c-c3e9fc8e0853" />

> **Note:** To add the host, specify the IP address and Node Exporter port: `9100`

- Push the changes you have made to the Prometheus module by running the Puppet agent manually on the management machine by running: 

```bash
sudo puppet agent --no-daemonize --verbose --onetime
```

- Pull the changes on the new node you are setting up using the command:

```bash
sudo puppet agent -t
```

- Visit the Prometheus web UI on the backup machine to test if the new node has been added

<img width="731" height="310" alt="image" src="https://github.com/user-attachments/assets/adaed8bd-c361-44e7-b439-1875c9211008" />

- Check on Grafana as an extra check to see if the new node has appeared

<img width="891" height="728" alt="image" src="https://github.com/user-attachments/assets/a564f998-9e92-432b-b839-2ddeacb6bae2" />
























