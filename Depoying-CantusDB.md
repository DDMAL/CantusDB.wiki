This page explains how to deploy a new instance of Cantus Database, either for local development or on a server.

## Docker set-up
* Install Docker and clone the repo. 
* Put the `dev_env` file (which can be found on the `CantusDB Resources` page on the DDMAL wiki) under `CantusDB/config/envs/`. Note that this file should NOT be committed to the repo.
* There are several configuration files that exist in several versions, one of each for deployment to the production server, the staging server, and for local development.
  * The `dev_env` file currently specifies that django's `DEBUG` mode be set to `False` and that the project is set up to run on the Production server.
    * If you are setting up CantusDB **on the Production server**, these values are correct as they are.
    * If you are setting up CantusDB **on the Staging server**, open `CantusDB/config/envs/dev_env`. Replace `PROJECT_ENVIRONMENT=PRODUCTION` with `PROJECT_ENVIRONMENT=STAGING`. This will prevent Google Analytics from recording traffic on the staging site, and prevent Google and other search engines from indexing pages on Staging.
    * If you are setting up CantusDB **locally**, open `CantusDB/config/envs/dev_env`. Replace `PROJECT_ENVIRONMENT=PRODUCTION` with `PROJECT_ENVIRONMENT=DEVELOPMENT`, and replace `CANTUSDB_DEBUG=False` with `CANTUSDB_DEBUG=True`. The first of these prevents Google Analytics from recording traffic during local development, and the latter enables the debug toolbar and enables traceback when Django hits an error
  * `config/nginx/conf.d/cantusdb.conf` contains settings which allow the Production and Staging servers to use https, which must be turned off **for local development**:
    * delete the first two `server` blocks (which begin `listen 80;` and `listen 443 ssl;`)
    * in the remaining server block, delete the line beginning `listen 443` and replace it with a line reading `listen 80;`. Delete the lines beginning `ssl_certificate`, and `ssl_certificate_key`.
  * on Staging, `config/nginx/conf.d/cantusdb.conf` must be configured to look for `staging.cantusdatabase.org` certificates:
    * in the second server block (which begins `listen 443 ssl;`),
      * in the `server_name` directive, change `mass.cantusdatabase.org` to `staging-alias.cantusdatabase.org`
      * in the line beginning `ssl_certificate`, after the final slash, change `cantusdatabase.org.crt` to `staging.cantusdatabase.org.crt`
      * in the line beginning `ssl_certificate_key`, after the final slash, change `cantusdatabase.org.key` to `staging.cantusdatabase.org.key`
      * within the `location /` block, following `return 301`, replace `https://cantusdatabase.org` with `https://staging.cantusdatabase.org`
    * in the third server block (which begins `listen 443 default_server http2 ssl`),
      * in the line beginning `ssl_certificate`, after the final slash, change `cantusdatabase.org.crt` to `staging.cantusdatabase.org.crt`
      * in the line beginning `ssl_certificate_key`, after the final slash, change `cantusdatabase.org.key` to `staging.cantusdatabase.org.key`
  * `docker-compose.yml` contains settings which allow the Production and Staging servers to use https, which must be turned off **for local development**:
    * `services:nginx:ports:`: delete the line with `443:443`
    * `services:nginx:volumes:`: delete `./certificates:/etc/nginx/ssl/live`

***

* Ensure Docker is running.
* If you're using VS Code as your editor, put the `devcontainer.json` file (see the `CantusDB Resources` page on the DDMAL wiki) under `CantusDB/.devcontainer/`. Open the repo in VS Code and then follow VS Code's prompts to install `Remote-Containers` extension and then, as prompted, `Reopen in Container`.
* Otherwise, follow docker documentations to build containers from the `docker-compose.yml` and `Dockerfile` found in the repo.
* At this point, you should be able to visit the app to verify everything is working. At any point, if the Docker container is running, you should be able to navigate to `localhost` in your browser and view the CantusDB app.
* During an initial run of the Docker containers, you may find an error in the postgres container: `initdb: error: directory "/var/lib/postgresql/data" exists but is not empty`. In this case, you can remove the line beginning `COPY` in `postgres/Dockerfile`, and then re-build and re-run the containers. The database will now be initialized, and you can add the line back to `postgres/Dockerfile` and subsequent builds will work.

***

## Loading initial data (two methods)

_The faster path_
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
* At this point, everything should be set up. Visit the app in a browser and try navigating to various sources, chants, etc. to ensure that everything has loaded correctly.

_The beaten path (done many times, surely works); This method is currently not working - for more details, refer to [PR #593](https://github.com/DDMAL/CantusDB/pull/593)_
* Download the fixtures, and put the unzipped folder under `CantusDB/django/cantusdb_project/main_app/
* Run `break_json.py`, which will break the large `chant_fixture.json` into a series of small json files. This is necessary because Django won't import a fixture file that big. 
* Run migrations to create tables in the database. `python manage.py makemigrations`, `python manage.py migrate`.
* Run `load_fixtures.sh`, this will use `python manage.py loaddata` to import all fixtures to the database. This could run for 2 hours or more, as we have a LOT of data.
  * if you run into a `django.db.utils.ProgrammingError: Problem installing fixture` error, one thing that has worked is to make migrations for each app individually before running `migrate`: i.e. `python manage.py makemigrations main_app`, `... makemigrations articles`, `... users`, instead of just `python manage.py makemigrations`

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
