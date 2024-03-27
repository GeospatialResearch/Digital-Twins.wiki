# Developing, building, and running locally

To develop the code, and make use of IDE tools such as debuggers, its recommended to first follow the instructions in the README for setting up your `.env` files and for learning how to run the application using Docker.

We recommend PyCharm as an IDE, although others can be used we will not be able to give as much support.

## Requirements:
* Docker
* Anaconda or Miniconda
* Node.js/NPM
* PyCharm IDE


## Visualisation web server:
Instructions to build and run the visualisation locally can be found at [visualisation/README.md](https://github.com/GeospatialResearch/Digital-Twins/blob/master/visualisation/README.md). 
You must have the other services other than `www` running to have full functionality. These can be running on docker or the host machine.
The easiest way to run these is by using the command `docker compose up -d celery_worker backend`

Currently, the visualisation is tightly coupled with specific versions of visualisation library [geo-visualisation-components](https://github.com/GeospatialResearch/geo-visualisation-components) and this problem is being worked on.


## Backend and Celery Workers:
WORK IN PROGRESS

Start by installing the conda environment for python dependencies:
```bash
#!/usr/bin/env bash
# Mamba is much faster than conda for solving complex dependency requirements
conda install mamba
mamba env create -f environment.yml
mamba activate digitaltwin
```
Add this conda environment as your Python environment in your IDE for better documentation and code completion.

SET ENV VARIABLES todo
DOCKER COMPOSE BUILD
DOCKER COMPOSE DEV
RUN BACKEND FLASK
RUN CELERY
RUN RUN_ALL

`docker compose -f docker-compose.yml -f docker-compose-dev.yml`
If you are using Linux you can set this as an alias to reduce typing by adding a line such as the following to your `~/.bashrc` and restarting your terminal.
`alias dcdev="docker compose -f docker-compose.yml -f docker-compose-dev.yml"`

`celery -A src.tasks worker -P threads --loglevel=INFO`

### Running processing as a script:
`python -m src.run_all`
Digital-Twins\src\run_all.py and working directory Digital-Twins\

- WSL DOCKER VOLUME BIND