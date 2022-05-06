* Install Docker and clone the repo. 
* Download the fixtures, and put the unzipped folder under `CantusDB/django/cantusdb_project/main_app/`
* Put the `dev_env` file under `CantusDB/config/envs`. Note that this file should NOT be committed to the repo.

***

* If you're using VS Code as your editor, ask me for a `devcontainer.json` file. Put it under `CantusDB/.devcontainer`. Open the repo in VS Code and then follow VS Code's prompts to install `Remote-Containers` extension and then, as prompted, `Reopen in Container`.
* Otherwise, follow docker documentations to build containers from the `docker-compose.yml` and `Dockerfile` found in the repo. 

***

* Now you can develop inside the container as if you are developing in a local directory. 


