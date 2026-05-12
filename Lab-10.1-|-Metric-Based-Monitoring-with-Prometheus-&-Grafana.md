Timestamp:
- May 12th, 2026
  - 8:15AM - 10:00AM
  - 12:00PM - 12:44PM

## Task 1

Downloaded Prometheus 2.53.4

<img width="1387" height="409" alt="image" src="https://github.com/user-attachments/assets/10fde34d-7398-4d97-9447-9f76ca29aacb" />

Unpacked the Prometheus Tarball and inspected the Prometheus directory

<img width="734" height="354" alt="image" src="https://github.com/user-attachments/assets/e7050363-0808-4b84-90ac-c272a7d76acc" />

## Task 2

Viewed default `prometheus.yml`

<img width="852" height="474" alt="image" src="https://github.com/user-attachments/assets/df5fc30a-e7f0-4a67-8413-458a4aa1e9f2" />

## Task 3

Ran Prometheus in the foreground, successfully visited the Prometheus web UI

<img width="851" height="823" alt="image" src="https://github.com/user-attachments/assets/9e5271f9-695a-4ee7-b87f-2be5c20860dc" />

## Task 4

Copied the extracted directory contents in the newly created Prometheus directory

<img width="676" height="129" alt="image" src="https://github.com/user-attachments/assets/90641493-5d39-420c-9e1a-449b413c08cd" />

Created the data directory and set the correct ownership

<img width="655" height="77" alt="image" src="https://github.com/user-attachments/assets/ca6bc04c-43b2-4d33-8610-f1461a6f25e3" />

Created the Systemd unit file for Prometheus

<img width="617" height="314" alt="image" src="https://github.com/user-attachments/assets/68236be1-93e1-4248-a01d-03b14421fa12" />

Reloaded systemd, enabled and started the Prometheus service

<img width="666" height="287" alt="image" src="https://github.com/user-attachments/assets/aeca558c-319c-4076-89eb-d69797e46b35" />

Visited the targets page on the Prometheus web UI

<img width="928" height="399" alt="image" src="https://github.com/user-attachments/assets/83eaf51b-2134-49bd-8620-0c99869c05d6" />

Viewed the total number of HTTP metric handler requests

<img width="911" height="826" alt="image" src="https://github.com/user-attachments/assets/921bda15-9665-4981-ae17-d6258634a489" />

## Task 5

Downloaded and installed the Node Exporter tarball

<img width="863" height="605" alt="image" src="https://github.com/user-attachments/assets/18e2bbb1-97da-40b9-b720-c0be2f782f43" />

- Copied the binary into the /usr/local/bin folder
- Created a dedicated Node exporter user
- Added firewall ruleset for Node exporter

<img width="863" height="207" alt="image" src="https://github.com/user-attachments/assets/4edb93ee-1e21-4026-8418-109eef79dc49" />

## Task 6

Created the `systemd` unit file for the Node Exporter

<img width="657" height="281" alt="image" src="https://github.com/user-attachments/assets/a016d8f6-5d4a-4c53-b399-463848153a93" />

Enabled the Node Exporter `systemd` service

<img width="867" height="581" alt="image" src="https://github.com/user-attachments/assets/259ea6f3-ae46-4779-a9eb-d9c4fae44a0f" />

Viewed the Node Exporter web UI

<img width="745" height="502" alt="image" src="https://github.com/user-attachments/assets/f1285cf8-88b3-4d2d-b88e-f30e73f8ce14" />

Viewed the raw Metrics report

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/0fe210d0-0cb4-41b9-a46b-f30f19bdd9a1" />

## Task 7

Added a job for the Node Exporter in the main Prometheus YAML file

<img width="796" height="203" alt="image" src="https://github.com/user-attachments/assets/88039df2-14f5-4c4b-80e5-93366ac3c4a4" />

Restarted Prometheus

<img width="857" height="242" alt="image" src="https://github.com/user-attachments/assets/23d604c5-f9b7-4cd6-8e3a-4387a92ad25d" />

Node Exporter now defined as a target

<img width="915" height="542" alt="image" src="https://github.com/user-attachments/assets/07d41e69-319c-4d2a-8627-4e9b59d2c8e5" />


Viewed graph of Free disk space

<img width="888" height="682" alt="image" src="https://github.com/user-attachments/assets/2ca45068-d808-4198-91a3-80ffdc930d5f" />

Viewed graph of 1-minute load average

<img width="896" height="649" alt="image" src="https://github.com/user-attachments/assets/8f479f78-0438-4258-b70a-1b0cdc5e33fa" />

Viewed graph of host uptime

<img width="902" height="653" alt="image" src="https://github.com/user-attachments/assets/abf6bd0d-b541-4068-913b-d6dc48f23601" />

2. Load average measures the average number of CPU processes executed over a specified amount of time

3. Prometheus is a monitoring system that collects data from various sources such as Node Exporter. Meanwhile Node Exporter collects and exposes data from a particular Linux server.


## Task 8

<img width="943" height="517" alt="image" src="https://github.com/user-attachments/assets/6f1976db-a019-4c0e-895c-ee9e9f1fb612" />

Created the first rule file 

<img width="864" height="494" alt="image" src="https://github.com/user-attachments/assets/fc16b7df-ed92-43d7-ab6f-f08b8a04b859" />

Created the second rule file

## Task 9

<img width="901" height="214" alt="image" src="https://github.com/user-attachments/assets/154a22a0-1d44-4d3c-b791-630e567fdffd" />

Validated the rule files with Prometheus 

## Task 10

<img width="324" height="121" alt="image" src="https://github.com/user-attachments/assets/578b2330-d8e7-4715-874c-ec65b9dc074f" />

Added the rule file`s to main `prometheus.yml`

<img width="876" height="268" alt="image" src="https://github.com/user-attachments/assets/656abef9-9947-4ca6-82c1-2396e535748a" />

Restarted Prometheus

Verified rules existed on the Prometheus web UI

<img width="930" height="436" alt="image" src="https://github.com/user-attachments/assets/9794b77f-fdf5-4f8e-8968-129a9ce1bba2" />

Stopped `node-exporter``
 
<img width="393" height="34" alt="image" src="https://github.com/user-attachments/assets/e8b26c6a-1a77-409a-9a21-9c0213bbb80a" />

Viewed and verified the Node Exporter showed as down

<img width="916" height="432" alt="image" src="https://github.com/user-attachments/assets/17a134c1-a310-49e3-a4d9-8c01bf609e1a" />

Started up Node exporter service

<img width="822" height="106" alt="image" src="https://github.com/user-attachments/assets/4d12d7c3-1dab-43fc-9658-a859d86a7e32" />

Verified the service showed as running on the web UI

<img width="789" height="423" alt="image" src="https://github.com/user-attachments/assets/241c02a3-4131-4f47-9f9f-2d7fe90cb28c" />

## Task 11

Installed the Grafana dependency 

<img width="925" height="134" alt="image" src="https://github.com/user-attachments/assets/c483dba3-8cea-453a-987d-0f2ad0567dcf" />

Added the Grafana repository signing key

<img width="930" height="79" alt="image" src="https://github.com/user-attachments/assets/8af949f7-af9f-4f36-b865-76c5ebdd2603" />

Added the Grafana stable repo
<img width="926" height="109" alt="image" src="https://github.com/user-attachments/assets/26d0f080-8f3b-43f5-9af6-1948ccfe7b36" />

Updated then installed Grafana using the following commands:
 
- `sudo apt-get update`
- `sudo apt-get install~-y grafana`

Started up Grafana

<img width="935" height="181" alt="image" src="https://github.com/user-attachments/assets/6eb2c0f0-bc3f-4f67-b60f-7310aad2b98f" />

Opened port 3000

<img width="533" height="91" alt="image" src="https://github.com/user-attachments/assets/78337a8c-3bab-404d-b275-f72b151abe16" />


## Task 12

Successfully logged into Grafana and changed the password 

<img width="754" height="318" alt="image" src="https://github.com/user-attachments/assets/b490f8ec-b772-4122-8cc2-90be1dca3edb" />

## Task 13

Added Prometheus as a data source
- updated the server url to `http://localhost:9090`

<img width="553" height="240" alt="image" src="https://github.com/user-attachments/assets/cd2835e2-123e-4046-a5c7-a8636b7121ea" />

After clicking `Save and Test` got the expected result

<img width="558" height="44" alt="image" src="https://github.com/user-attachments/assets/e8b4588d-2d26-4ec2-b644-9f25ad092576" />


## Task 14

Imported the Node Exporter Full Dashboard

<img width="1674" height="912" alt="image" src="https://github.com/user-attachments/assets/5e12e626-676f-4ccc-a477-c049f346e73c" />
