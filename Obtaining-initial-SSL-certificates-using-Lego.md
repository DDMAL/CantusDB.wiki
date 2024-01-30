Renewal of SSL certificates is handled by a cron job. This periodic renewal will, for the most part, be sufficient for maintaining SSL encryption on running Cantus Database servers. It may sometimes be the case (for example, if servers are rebuilt) that initial certificates will need to be requested. 

To request certificates:

* Modify the `cantusdb.conf` file. These modifications will prevent nginx from looking for certificates that do not exist when the `nginx` container starts; without these modifications, nginx would shut down before we had a chance to request the certificates. 
    * Remove `ssl` from lines beginning `listen 443` at the beginning of the second and third `server` blocks.
    * Comment out lines beginning with `ssl_certificate` and `ssl_certificate_key`. 
* Build and start the docker containers. 
* Outside of the docker container, from the repository's root directory, run: `docker-compose exec nginx lego --path /etc/nginx/ssl/live -d cantusdatabase.org -d www.cantusdatabase.org -d mass.cantusdatabase.org -m updateme@example.com --http --http.webroot /var/www/lego/ run`.
    * Replace `updateme@example.com` with a real email address (this is the address that will be notified when the certificate is nearing expiration.
    * On Staging, replace `-d cantusdatabase.org -d www.cantusdatabase.org -d mass.cantusdatabase.org` with `-d staging.cantusdatabase.org -d staging-alias.cantusdatabase.org`. 
* Stop the containers.
* Undo changes introduced above in `cantusdb.conf`.
* Rebuild and restart containers.

