1. Extract the zip and cd into the folder.

1. Extract the SubdomainAutomation.tar.gz with the following command

     `tar -xzvf SubdomainAutomation.tar.gz -C /`



1. Copy the test.json file into /etc/SubdomainAutomation/sites-available

     `cp ./test.json /etc/SubdomainAutomation/sites-available/`

1. Copy Route53 to /usr/local/bin

     `cp ./Route54 /usr/local/bin/`

Systemd managed
1. Create the log files

   `sudo mkdir -p /var/log/custom_script_logs && sudo touch /var/log/custom_script_logs/Route53Update.log && sudo touch /var/log/custom_script_logs/Route53Update_error.log`

1. Copy updateRoute53.service to /etc/system.d/system/

     `cp ./Route54 /etc/system.d/system/`

1. Enable the service 

   `sudo systemctl enable updateRoute53.service`