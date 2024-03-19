In order to update NewCantus's [staging](https://staging.cantusdatabase.org) or [production](https://cantusdatabase.org) servers, you must do the following:

(**If something unexpected happens** while working through these instructions, it may help to **refer to the [Deploying CantusDB](https://github.com/DDMAL/CantusDB/wiki/Deploying-CantusDB) page**, which outlines how to set up an instance of CantusDB from scratch.)

(These instructions further assume that the `staging`/`production` branch in the CantusDB's git repository is up-to-date with the code you want to deploy to the server)

### Updating the code

- In your terminal, `ssh` into the staging or production server.
- Navigate to the `CantusDB/` directory: `cd /home/ubuntu/code/CantusDB/`. If you run `ls`, you should see `docker-compose.yml` among the files in the directory.
- Ensure you are on the correct Git branch (`sudo git status` to confirm this, or just run `sudo git checkout staging`/`sudo git checkout production`)
  - if you're updating the **Staging** server, you should be on the `staging` branch
  - if you're updating the **Production** server, you should be on the `production` branch
- pull the latest changes from GitHub: `sudo git pull`.
- Create `docker-compose.yml` (i.e., configure Docker):
  - three versions of `docker-compose.yml` exist in the repository, one each for the Production server, the Staging server, and for local development. The proper file must be copied/renamed to `docker-compose.yml`:
  - If you are updating the **Staging** server, run `sudo cp docker-compose.yml.staging docker-compose.yml`
  - If you are updating the **Production** server, run `sudo cp docker-compose.yml.production docker-compose.yml`
- Create `config/nginx/conf.d/cantusdb.conf` (i.e., configure Nginx):
  - three versions of `cantusdb.conf` exist in the repository, one each for the Production server, the Staging server, and for local development. The proper file must be copied/renamed to `cantusdb.conf`:
  - If you are updating the **Staging** server, run `sudo cp config/nginx/conf.d/cantusdb.conf.staging config/nginx/conf.d/cantusdb.conf`
  - If you are updating the **Production** server, run `sudo cp config/nginx/conf.d/cantusdb.conf.production config/nginx/conf.d/cantusdb.conf`
- Create and update `cron/cron.txt` (i.e., configure cron):
  - two versions of `cron.txt` exist in the repository, one for the Production server and one for the Staging server. The proper file must be copied/renamed to `cron.txt`:
  - If you are updating the **Staging** server, run `sudo cp cron/cron.txt.staging cron/cron.txt`
  - If you are updating the **Production** server, run `sudo cp cron/cron.txt.production cron/cron.txt`
  - On both the **Staging** and **Production** servers, the certificate renewal job must be updated with a valid email address: Open `cron/cron.txt` and replace `UPDATE.ME@example.com` with the email address of a maintainer of CantusDB.
- Rebuild the docker image: `sudo docker-compose build` (if the external dependencies in `requirements.txt` have been changed, this command could possibly take a long time (sometimes an hour) to run, but otherwise it should only take a minute or so)
  - the main purpose of this command is to copy the new code from the `CantusDB` directory into the container. In addition, if any changes have been made to the `docker-compose.yml` file or any of the `Dockerfile`s, this ensures that our container will build from the correct image
- Restart the docker container: `sudo docker-compose down; sudo docker-compose up -d` (the `-d` flag ensures that docker-compose runs in detached mode; i.e., it will continue to run even as you execute other commands and eventually disconnect from the server.)
- Ensure database configuration is up-to-date (in case the application's models have changed) and collect static files (in case any scripts, images, etc. have been added/updated, this command ensures that django will serve the latest versions):
  - enter the django container: `docker-compose exec django bash`
  - run `python manage.py migrate`
  - run `python manage.py collectstatic`. Django will prompt you to confirm you wish to overwrite existing files; confirm by submitting `yes`
  - `exit` to exit the container

At this point, the app is running, and you should be able to visit it in the browser. Do so, and visit a few different pages to ensure everything is running properly.

### Updating the crontab

Cron jobs are set up on **Production** and **Staging** to run backup and various management scripts on a set schedule. At this point, ensure that the crontab is up-to-date
- The cron jobs must be run by user `root`, so log in as `root`: `sudo su - root`
- Use `cat /home/ubuntu/code/CantusDB/cron/cron.txt | crontab -` to update the crontab
- `exit` to log out of root

### Testing the changes

At this point, you should do the following to ensure nothing subtle has broken to run the tests just to ensure that nothing subtle has broken:
- In a browser, visit the website, either `cantusdatabase.org` for **Production** or `staging.cantusdatabase.org` for **Staging**.
  - If you haven't already, click through a few pages and ensure everything is loading properly.
  - Try logging out and logging in again.
  - Find a test source, make a small edit to it, and save. Make sure it saves as expected.
  - visit the login page and initiate an update-password request. In the email you receive, ensure that the details of the website (its domain and its name) are correct. (If you have recently taken a database dump from Production and plugged it into Staging, for example, this might have broken)
  - Try visiting the `http://` version of the site in question. Ensure it redirects to the `https://` version of the same website.
  - If you just updated **Production**, try to visit `mass.cantusdatabase.org` and ensure it redirects to `cantusdatabase.org`. Ensure that `www.cantusdatabase.org` also redirects to `cantusdatabase.org`
  - If you just updated **Staging**, try to visit `staging-alias.cantusdatabase.org` and ensure it redirects to `staging.cantusdatabase.org`
- In the terminal, run `sudo crontab -u root -l` to list current cron jobs for user `root`, and make sure each of the cron jobs listed in `CantusDB/cron/cron.txt` are present
- Run the test suite:
  - Enter the django container: `docker-compose exec django bash`
  - Run `python manage.py test main_app.tests.test_models main_app.tests.test_views main_app.tests.test_functions articles.tests.test_articles users.tests` This will run all of CantusDB's test suites for each of its apps.

If all tests are passing, you should be good to `ctrl-D` out of the django container and disconnect from the server. Reload a page in your browser to ensure things are still running. If you just updated the Production server, make sure the (changelog)[https://github.com/DDMAL/CantusDB/wiki/Changelog] is up-to-date with the time the new code went live. Congratulations - you've just updated the staging or production server!