We hope to have this certificate set up to automatically renew eventually, but for the time being, it needs to be done manually. In order to update the Certbot/LetsEncript certificate for `cantusdatabase.org` and `www.cantusdatabase.org`, you must:

- `ssh` into the Production VM
- navigate to the `CantusDB` directory (you should be able to do this by running `cd /home/ubuntu/code/CantusDB`)
- run `docker-compose run --rm certbot certonly --webroot --webroot-path /var/www/certbot/ -d cantusdatabase.org -d www.cantusdatabase.org`
  - this command updates the certificates for both `cantusdatabase.org` and `www.cantusdatabase.org`
- restart the containers: `docker-compose down; docker-compose up -d`
  - possible optimizations to this step (to explore in the future):
    - it may be possible to simply reload Nginx by running a command similar to `nginx -s reload` - I believe this would allow Nginx to finish processing any requests it's already received, and then update its configuration to display the new certificates without any downtime.
    - it may be possible to restart only, say, the `certbot` and the `nginx` containers without restarting `django`/`postgres`, which would lead to less downtime.
- navigate to [https://cantusdatabase.org](https://cantusdatabase.org) and [https://www.cantusdatabase.org](https://www.cantusdatabase.org) to ensure that the site is running as it should be. Check the certificates to ensure they have actually been updated.