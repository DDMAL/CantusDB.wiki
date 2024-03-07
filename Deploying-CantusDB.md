This page explains how to deploy a new instance of Cantus Database, either for local development or on a server.

## Docker set-up
* Install Docker and clone the repo. 
* Put the `dev_env` file (which can be found on the `CantusDB Resources` page on the DDMAL wiki) under `CantusDB/config/envs/`. Note that this file should NOT be committed to the repo.
* There are several configuration files that exist in several versions, one of each for deployment to the production server, the staging server, and for local development.
  * The `dev_env` file currently specifies that django's `DEBUG` mode be set to `False` and that the project is set up to run on the Production server.
    * If you are setting up CantusDB **on the Production server**, these values are correct as they are. When `PROJECT_ENVIRONMENT` is set to `PRODUCTION`, code that allows Google Analytics to track website traffic is added to all pages.
    * If you are setting up CantusDB **on the Staging server**, open `CantusDB/config/envs/dev_env`. Replace `PROJECT_ENVIRONMENT=PRODUCTION` with `PROJECT_ENVIRONMENT=STAGING`. This will prevent Google Analytics from recording traffic on the staging site, and prevent Google and other search engines from indexing pages on Staging.
    * If you are setting up CantusDB **locally**, open `CantusDB/config/envs/dev_env`. Replace `PROJECT_ENVIRONMENT=PRODUCTION` with `PROJECT_ENVIRONMENT=DEVELOPMENT`. The project is configured to turn on the Django Debug Toolbar and display tracebacks in the browser in case of errors when `PROJECT_ENVIRONMENT` is set to `DEVELOPMENT`
  * three versions of `docker-compose.yml` exist in the repository, one each for the Production server, the Staging server, and for local development. The proper file must be copied/renamed to `docker-compose.yml`:
    * If you are deploying the project to the **Production** server, run `sudo cp docker-compose.yml.production docker-compose.yml`
    * If you are deploying the project to the **Staging** server, run `sudo cp docker-compose.yml.staging docker-compose.yml`
    * If you are deploying the project **locally**, run `cp docker-compose.yml.development docker-compose.yml`
  * three versions of `cantusdb.conf` exist in the repository, one each for the Production server, the Staging server, and for local development. The proper file must be copied/renamed to `cantusdb.conf`:
    * If you are deploying the project to the **Production** server, run `sudo cp config/nginx/conf.d/cantusdb.conf.production config/nginx/conf.d/cantusdb.conf`
    * If you are deploying the project to the **Staging** server, run `sudo cp config/nginx/conf.d/cantusdb.conf.staging config/nginx/conf.d/cantusdb.conf`
    * If you are deploying the project **locally**, run `sudo cp config/nginx/conf.d/cantusdb.conf.development config/nginx/conf.d/cantusdb.conf`
  * two versions of `cron.txt` exist in the repository, one for the Production server and one for the Staging server (This step is not necessary when deploying the project locally). The proper file must be copied/renamed to `cron.txt`:
    * If you are updating the **Production** server, run `sudo cp cron/cron.txt.production cron/cron.txt`
    * If you are updating the **Staging** server, run `sudo cp cron/cron.txt.staging cron/cron.txt`
    * On both the **Production** and **Staging** servers, the certificate renewal job must be updated with a valid email address: Open `cron.txt` and replace `UPDATE.ME@example.com` with the email address of a maintainer of CantusDB.

***

* Ensure Docker is running.
* If you're using VS Code as your editor, put the `devcontainer.json` file (see the `CantusDB Resources` page on the DDMAL wiki) under `CantusDB/.devcontainer/`. Open the repo in VS Code and then follow VS Code's prompts to install `Remote-Containers` extension and then, as prompted, `Reopen in Container`.
* Otherwise, follow docker documentations to build containers from the `docker-compose.yml` and `Dockerfile` found in the repo.
* At this point, you should be able to visit the app to verify everything is working. At any point, if the Docker container is running, you should be able to navigate to `localhost` in your browser and view the CantusDB app.
* During an initial run of the Docker containers, you may find an error in the postgres container: `initdb: error: directory "/var/lib/postgresql/data" exists but is not empty`. In this case, you can remove the line beginning `COPY` in `postgres/Dockerfile`, and then re-build and re-run the containers. The database will now be initialized, and you can add the line back to `postgres/Dockerfile` and subsequent builds will work.

***

## Loading initial data

* Ask the developer/maintainer for a copy of the database dump `.sql` file.
  * this file can be created by running `docker-compose exec postgres pg_dump cantusdb -U cantusdb > ~/cantus_dump.sql` or `docker exec -i <postgres container id> pg_dump cantusdb -U cantusdb > ~/cantus_dump.sql`. 
* Enter the Postgres container: `docker-compose exec postgres bash`.
* Access psql: `psql postgres cantusdb`. The first argument is the DB name, second is the username.
* If you already have a `cantusdb` database in your Postgres, run `DROP DATABASE cantusdb;`.
* Create a database named cantusdb: `CREATE DATABASE cantusdb;`
* Quit psql, exit the Postgres container, and run `docker-compose exec -T postgres psql -U cantusdb cantusdb < /path/to/cantus_dump.sql` to load the dump into your newly created database.
* enter the Django container (`docker-compose exec django bash`), and run `python manage.py migrate`. You should see something like:
```
Operations to perform:
    Apply all migrations: admin, articles, auth, contenttypes, flatpages, main_app, sessions, sites, users
Running migrations:
    No migrations to apply.
```
* In the admin interface, go to "Sites". There should be one site listed. Ensure this site's Domain Name and Display Name are correct
  * If this is not configured correctly, the links in password reset emails (for example) will redirect users to the incorrect site
  * if the database dump came from the Production site, the Domain Name will be `cantusdatabase.org`. On Staging, the Domain Name should be changed to `staging.cantusdatabase.org` and the Display Name should be set to `Cantus Database Staging`. In local development, the Domain Name should be set to `localhost` or `127.0.0.1`.
* At this point, everything should be set up. Visit the app in a browser and try navigating to various sources, chants, etc. to ensure that everything has loaded correctly.

## Collecting Static Files

- In the situation where you visit the app in the browser and the formatting looks wrong or images aren't loading, you may need to collect static files: in the django container, run `python manage.py collectstatic`. This command prompts django to find static files like images and style sheets and copy them into the database where they will be made accessible to a browser requesting these resources. (This step may not always be necessary, but there's no harm in running it again even if the app is already set up properly)

## Setting up Git Hooks

If you are planning on contributing to CantusDB, note that we keep our codebase formatted to be compliant with [Black](https://pypi.org/project/black/). It is recommended that you set up a git hook to ensure your code is compliant. To do this, you must:

* In your local copy of the repository, navigate to `/.git/hooks/` and create a file called `pre-commit`. To this file, add the following code:

```shell
black --check .
```

With this file in place, any time you try to `git commit`, Black will run and prevent the commit from occurring if it finds a non-compliant file in the current working directory. If this occurs, you can either fix the error yourself, or run `black .` to make Black format any non-compliant files itself.

## Populating `next_chant` and `is_last_chant_in_feast` fields

Depending on whether these scripts were run before fixtures were created, the `populate_next_chant` and `populate_is_last_chant_in_feast` may need to be run. See [Data migration from the old cantus to the new cantus](https://github.com/DDMAL/CantusDB/wiki/Data-migration-from-the-old-cantus-to-the-new-cantus#overview) for further information
