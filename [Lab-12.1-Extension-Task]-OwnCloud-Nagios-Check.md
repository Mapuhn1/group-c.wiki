Added an additional Nagios check to monitor the status of the OwnCloud server:

Added the service block in the Nagios `config.pp`

<img width="528" height="99" alt="image" src="https://github.com/user-attachments/assets/3d593209-53da-49a3-9a7e-084d3ed5f025" />

Using the `my-web-servers` Nagios group

<img width="528" height="99" alt="image" src="https://github.com/user-attachments/assets/29f13056-5e0d-4e4d-b773-02b5aa8d40e1" />

Verified the OwnCloud check appeared on the Nagios Web UI 

<img width="1306" height="214" alt="image" src="https://github.com/user-attachments/assets/66725afa-7f69-484a-8c85-141ba518a4c5" />

Had to change check to use different login url and actual domain name

<img width="667" height="108" alt="image" src="https://github.com/user-attachments/assets/63400ae5-3976-4048-b5ec-0e48b978fede" />

Added the FQDN of the app machine as one of the domains trusted by OwnCloud in the `/var/www/owncloud/config/config.php`

<img width="224" height="61" alt="image" src="https://github.com/user-attachments/assets/9b16eecd-75e7-424e-a4be-32174d5bed40" />

Restarted Apache2 with `sudo systemctl restart apache2`

Manually tested the `check_http` Nagios plugin 

<img width="740" height="66" alt="image" src="https://github.com/user-attachments/assets/cecdd91e-8605-476f-94ec-29b2e224513e" />

Added NRPE command for checking ownCloud status in the `nrpe.cfg.erb` file

<img width="740" height="66" alt="image" src="https://github.com/user-attachments/assets/b27dbc7a-4ef1-4555-9ec4-49304470dc04" />

Used the custom NRPE ownCloud command in the Nagios module's `config.pp` 

<img width="379" height="65" alt="image" src="https://github.com/user-attachments/assets/becb7929-1351-461d-a118-0b3eb02a7752" />

Still get a 400 bad request error

<img width="1414" height="247" alt="image" src="https://github.com/user-attachments/assets/61cd5bf2-4887-4c4f-a13f-ed26fab57662" />

Restarted Nagios and got an HTTP 200 OK response.

<img width="1414" height="247" alt="image" src="https://github.com/user-attachments/assets/9513ebbd-87cb-4bbd-9936-9dac57fd01e5" />

Noticed I had an OwnCloud error on the management machine, which wasn't meant to happen. This was because I added the OwnCloud check to the `web-servers` group which consists of both `mgmt-c` and `app-c`

<img width="1414" height="233" alt="image" src="https://github.com/user-attachments/assets/922c6ff5-5802-4809-8cd1-eda3e54afe83" />

Added an app server hostgroup

<img width="327" height="84" alt="image" src="https://github.com/user-attachments/assets/f8e3a606-49bd-4b4d-b19a-37dae6fa1b9a" />

Verified OwnCloud management check disappeared

<img width="408" height="214" alt="image" src="https://github.com/user-attachments/assets/d1d66655-e1b4-4bf7-92ef-0c53dbdc0f15" />


