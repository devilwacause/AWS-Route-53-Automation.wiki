If you followed the installation steps you should now have a command that can be run to simplify setting up development domains to this server.

`sudo Route53`

Returns your Hosted Zones on Route53.  

Once one is selected you have two options - view all records that currently exist....

**and create a new \*upsert\* record**.

The command will search for apache vhosts where the **ServerName** includes your selected zone AND a auto update record does not exist.

Assuming no auto update records exist - if I selected **somezonea.com**,

sitea.somezonea.com <- **Returned** 

siteb.somezoneb.com <- **ignored**

sitec.somezonea.com <- **Returned**

A record is then created and symlinked into the sites-enabled.

As the records are upsert records - if a record does not exist in Route53 - it will be created on your behalf at the next server reboot.