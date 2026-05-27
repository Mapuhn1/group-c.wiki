Added an additional Nagios check to monitor the status of the OwnCloud server:

Added the service block in the Nagios `config.pp`

<img width="528" height="99" alt="image" src="https://github.com/user-attachments/assets/3d593209-53da-49a3-9a7e-084d3ed5f025" />

Using the `my-web-servers` Nagios group

<img width="528" height="99" alt="image" src="https://github.com/user-attachments/assets/29f13056-5e0d-4e4d-b773-02b5aa8d40e1" />

Verified the OwnCloud check appeared on the Nagios Web UI 

<img width="1306" height="214" alt="image" src="https://github.com/user-attachments/assets/66725afa-7f69-484a-8c85-141ba518a4c5" />

Had to change check to use different login url and actual domain name

<img width="667" height="108" alt="image" src="https://github.com/user-attachments/assets/63400ae5-3976-4048-b5ec-0e48b978fede" />

Added the FQDN of the app machine as one of the domains trusted by OwnCloud

<img width="224" height="61" alt="image" src="https://github.com/user-attachments/assets/9b16eecd-75e7-424e-a4be-32174d5bed40" />

