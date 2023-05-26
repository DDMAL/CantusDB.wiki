In order to update NewCantus's [staging](http://206.12.88.113) or [production](http://206.12.93.196) servers, you must do the following:

(These instructions assume that you are trying to update the staging server. If you are trying to update the production server, replace `staging` with `production`)

(These instructions further assume that the `staging` branch in the CantusDB's git repository is up-to-date with the code you want to run on the staging server)

- In your terminal, `ssh` into the staging server.
- Navigate to the `CantusDB/` directory. If you `ls`, you should see `docker-compose.yml` among the files in the directory.
- Ensure you are on the `staging` branch (`sudo git status` to confirm this) and pull the latest changes from the staging branch (`sudo git pull`).
- Rebuild the docker image: `sudo docker-compose build`
  - the main purpose of this command is to copy the new code from the `CantusDB` directory into the container. In addition, if any changes have been made to the `docker-compose.yml` file or any of the `Dockerfile`s, this ensures that our container will build from the correct image
- Restart the docker container: `sudo docker-compose down; sudo docker-compose up -d`
  - the `-d` flag specifies that the container should run as a daemonized, background process, so when you close your terminal window, the container will still continue running

At this point, the app is running, and you should be able to visit it in the browser. Do so, and visit a few different pages to ensure everything is running correctly.