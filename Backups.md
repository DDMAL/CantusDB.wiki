The CantusDB Staging and Production servers are set up to automatically be backed up periodically.

## Location

Past backups of the database can be found in the `/home/ubuntu/backups/postgres/` directory on the relevant server.

## Scheduling

Backups are triggered by cron, and scheduling information for these backups can be found in `CantusDB/cron/cron.txt`. We have two versions of `cron.txt`, one [for Production](https://github.com/DDMAL/CantusDB/blob/develop/cron/cron.txt.production) and one [for Staging](https://github.com/DDMAL/CantusDB/blob/develop/cron/cron.txt.staging); the correct one of these files should be `cp`ed to `cron.txt` while [updating the staging or production server](https://github.com/DDMAL/CantusDB/wiki/Updating-the-Staging-and-Production-Servers).

## Retention

We retain a limited number of daily (we keep 7), weekly (we keep 8) and monthly (we keep 12) backups, and an unlimited number of annual backups. Within `/home/ubuntu/backups/postgres/`, these can be found in the `daily/`, `weekly/`, `monthly/` and `yearly/` directories respectively. Logic outlining the retention of backups can be found in [`CantusDB/cron/postgres/db_backup.sh`](https://github.com/DDMAL/CantusDB/blob/develop/cron/postgres/db_backup.sh).

## Manual backups

A manual database dump can be created by ssh-ing into the relevant server and running `docker-compose exec postgres pg_dump cantusdb -U cantusdb > ~/cantus_dump.sql`.