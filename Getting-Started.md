## Docker set-up
* Install Docker and clone the repo. 
* Put the `dev_env` file (ask me for it) under `CantusDB/config/envs`. Note that this file should NOT be committed to the repo.

***

* If you're using VS Code as your editor, ask me for a `devcontainer.json` file. Put it under `CantusDB/.devcontainer`. Open the repo in VS Code and then follow VS Code's prompts to install `Remote-Containers` extension and then, as prompted, `Reopen in Container`.
* Otherwise, follow docker documentations to build containers from the `docker-compose.yml` and `Dockerfile` found in the repo. 

***

* Now you can develop inside the container as if you are developing in a local directory. 

## Loading initial data
* Download the fixtures, and put the unzipped folder under `CantusDB/django/cantusdb_project/main_app/
* Run `break_json.py`, which will break the large `chant_fixture.json` into a series of small json files. This is necessary because Django won't import a fixture file that big. 
* Run migrations to create tables in the database. `python manage.py makemigrations`, `python manage.py migrate`.  
* Run `load_fixtures.sh`, this will use `python manage.py loaddata` to import all fixtures to the database. This could run for 2 hours or more, as we have a LOT of data. 

## Start the development server
* Start the Django development server by running `python manage.py runserver <port>`. Note that port 8000 (default) is occupied by Docker, so please use another port that is available. 




