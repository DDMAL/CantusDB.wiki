The CantusDB Staging and Production servers are set up to automatically be backed up periodically.

## Location

Past backups of the database can be found in the `/home/ubuntu/backups/postgres/` directory on the relevant server.

Backups of the production server only are also transferred to Project Storage on DRAC's Cedar cluster.

## Scheduling

Backups are triggered by cron, and scheduling information for these backups can be found in the [`cron` role of the CantusDB ansible set-up](https://github.com/dact-chant/ansible.cantus-db/tree/main/roles/cron/tasks).

## Retention

We retain a limited number of daily (we keep 7), weekly (8) and monthly (12) backups, and an unlimited number of annual backups. Within `/home/ubuntu/backups/postgres/`, these can be found in the `daily/`, `weekly/`, `monthly/` and `yearly/` directories respectively. Logic outlining the retention of backups can be found in [`CantusDB/cron/postgres/db_backup.sh`](https://github.com/DDMAL/CantusDB/blob/develop/cron/postgres/db_backup.sh).

## Manual backups

A manual database dump can be created by ssh-ing into the relevant server and running `docker-compose exec postgres pg_dump cantusdb -U cantusdb > ~/cantus_dump.sql`.

# Backups to Cedar Project Storage

A set of backups (following the policy outlined in "Retention" above) from the production server are stored in DRAC's Cedar Project Storage. Transfer of these backups to cedar storage is managed by a cron job on the server. 

### Installing a public key in your DRAC account

The transfer process makes use of key-pair authentication with a public key installed by an active DRAC user with access to Jennifer's DRAC allocation. The following outlines the process of setting up this key:

- Create a new key pair on your local machine.
- Install the public key for your DRAC user. Log-in to https://ccdb.alliancecan.ca/ and go to "My Account > Manage SSH Keys". Paste your public key in the designated field, provide an optional name, and click "Add Key". 
- Test that your key was installed by attempting to use your private key to log in to Cedar. In your terminal, try `ssh -i /path/to/private/key/created/above [your ccdb account username]@cedar.computecanada.ca`. Note that you may need to configure your CCDB account with two-factor authentication.
- Once logged in, you'll be on the command line in your user's home directory. Backups are symlinked at `./projects/def-jbain/cantusdb/`.

If this works, you'll then need to configure this key to be used for automation purposes. Details of the requirements for this are listed on the [DRAC wiki](https://docs.alliancecan.ca/wiki/Automation_in_the_context_of_multifactor_authentication).

In short, you'll need to:
- email Alliance support to have them add your CCDB account to those whitelisted for automated access.
- reinstall the ssh key you created with the automation restrictions listed in the DRAC page linked above. Delete the key you just added to your CCDB account and re-add the public key as `restricted,from="[IP of production CantusDB server",command="/cvmfs/soft.computecanada.ca/custom/bin/computecanada/allowed_commands/transfer_commands.sh" [public key]`

### Configure the production CantusDB server for transfer

Now, you'll need to give the CantusDB server access to the private key paired to the public key you just installed. 

- `scp` the private key to the CantusDB server.
- Access the command line as root with `sudo bash`.
- Change the owner and group to of the private key file to `cantusdb` using `chown cantusdb path/to/keyfile` and `chgrp cantusdb path/to/keyfile`.
- Move the private keyfile to `/home/cantusdb/.ssh` with `mv /path/to/keyfile /home/cantusdb/.ssh`. If the `.ssh` directory does not exist, create it with the `cantusdb` user so it has appropriate permissions.