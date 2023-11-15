In order to update NewCantus's [staging](http://206.12.88.113) or [production](http://206.12.93.196) servers, you must do the following:

(These instructions assume that you are trying to update the staging server. If you are trying to update the production server, replace `staging` with `production` in every instruction below, then follow the instructions at the end of the page)

(These instructions further assume that the `staging` branch in the CantusDB's git repository is up-to-date with the code you want to run on the staging server)

### Updating the code

- In your terminal, `ssh` into the staging server.
- Navigate to the `CantusDB/` directory. If you `ls`, you should see `docker-compose.yml` among the files in the directory.
- Ensure you are on the `staging` branch (`sudo git status` to confirm this, or just run `sudo git checkout staging`) and pull the latest changes from GitHub (`sudo git pull`).
- Comment out the necessary lines in the `conf.d/cantusdb_config` and `docker-compose.yml` files, as outlined in [Getting Started with Development](https://github.com/DDMAL/CantusDB/wiki/Getting-Started-with-Development#docker-set-up) (If you are updating the Production server, this step is not necessary)
- Rebuild the docker image: `sudo docker-compose build` (if the external dependencies in `requirements.txt` have been changed, this command could possibly take a long time (sometimes an hour) to run, but otherwise it should only take a minute or so)
  - the main purpose of this command is to copy the new code from the `CantusDB` directory into the container. In addition, if any changes have been made to the `docker-compose.yml` file or any of the `Dockerfile`s, this ensures that our container will build from the correct image
- Restart the docker container: `sudo docker-compose restart` (or `sudo docker-compose down; sudo docker-compose up -d`)
- Ensure database configuration is up-to-date (in case the application's models have changed) and collect static files (in case any scripts, images, etc. have been added/updated, this command ensures that django will serve the latest versions):
  - enter the django container: `docker-compose exec django bash`
  - run `python manage.py migrate`
  - run `python manage.py collectstatic`

At this point, the app is running, and you should be able to visit it in the browser. Do so, and visit a few different pages to ensure everything is running properly.

### Testing the changes

It's also a good idea to run the tests just to ensure that nothing subtle has broken:
- enter the django container: `docker-compose exec django bash`
- run test_models.py: `python manage.py test main_app.tests.test_models`. If something has broken with the database configuration, this test should catch it.
- run `python manage.py test main_app.tests.test_views`
- run `python manage.py test main_app.tests.test_functions`
- run `python manage.py test articles.tests.test_articles`
- run `python manage.py test users.tests`

In addition, we've had problems in the past with site configuration and emails. To test these are working properly, request a password reset and ensure the link in the email brings you back to the correct site.

If all tests are passing, you should be good to `ctrl-D` out of the django container and disconnect from the staging server. Reload a page in your browser to ensure things are still running. Congratulations - you've just updated the staging server!

### Updating the crontab (production only)

Cron jobs are set up on production to run backup and various management scripts on a set schedule. It is a good idea to update and check that these jobs are properly set up:

- if `cron/cron.txt` has been updated, you'll need to update the crontab:
  - the cron jobs must be run by user `ubuntu`, so log in as user `ubuntu`: `sudo su - ubuntu`
  - Use `cat CantusDB/cron/cron.txt | crontab -` to update the crontab
  - Run `crontab -l` to list current cron jobs
  - Make sure each of the cron jobs listed in `CantusDB/cron/cron.txt` are present
- if significant changes have been made to `cron.txt`, or if you're setting things up fresh, you will need to ensure the directory structure for organizing saved backups is up-to-date. The following are instructions for setting them up fresh.
  - The `ubuntu` user needs to have read/write access to these directories, so best to log in before creating them: `sudo su - ubuntu`
  - within `/home/ubuntu/`, create the following nested directories: `backups/postgres/`.
  - within `/home/ubuntu/backups/postgres`, make four new directories: `daily/`, `weekly/`, `monthly/` and `yearly/`