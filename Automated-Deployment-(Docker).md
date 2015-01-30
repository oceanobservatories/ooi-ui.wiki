# OOI UI Docker Images and Containers
The following describes the process by which the OOI UI and associated OOI UI Services and database server are built and launched in order to obtain a complete distribution of the OOI UI.

### TODO:
* Add PostgreSQL username and password to Docker launch parameters for first time configuration of the database
* Create database and enable PostGIS in Docker file
* Add ooi-ui-services /db SQL script installations to ooiuidb container in the startup script
* Add support for building containers against specific branch or tag

## Step 1: Launch PostgreSQL Service
### Build Image
`git clone https://github.com/oceanzus/docker-postgis.git`

`sudo docker build --no-cache=true -t="oceanzus/docker_postgis:v1" .`
### Launch Container
`mkdir $HOME/postgres_data`

`sudo docker run -d --name ooiuidb -v $HOME/postgres_data:/var/lib/postgresql oceanzus/docker_postgis:v1 -c export declare -x USERNAME="ooiui" declare -x PASS="ooiui"`

### Optional - Connect to Container (psql)
`sudo docker ps`

`sudo docker inspect <container id>`

`psql -h <ip from inspect> -U ooiui -W postgres`

## Step 2: Run OOI UI Services
### Build Image
`git clone https://github.com/oceanzus/ooi-ui-services-deploy.git`

`sudo docker build --no-cache=true -t="oceanzus/ooi_ui_services_deploy:v1" .`

### Launch Container
`sudo docker run -e HOST_IP=0.0.0.0 -e DB_PORT=<port> -e DB_USER=<user> -e DB_PASS=<password> -e DB_HOST=<url> -e DB_NAME=<database name> -d --name ooiuiservices --link ooiuidb:ooiuidb oceanzus/ooi_ui_services_deploy:v1`

### Optional - Manual Container Startup
`sudo docker run -e HOST_IP=0.0.0.0 -e DB_PORT=<port> -e DB_USER=<user> -e DB_PASS=<password> -e DB_HOST=<url> -e DB_NAME=<database name> -t -i --name ooiuiservices --link ooiuidb:ooiuidb oceanzus/ooi_ui_services_deploy:v1 /bin/bash`

`./start_ooi-ui-services.sh`

## Step 3: Run OOI UI
### Build Image
`git clone https://github.com/oceanzus/ooi-ui-deploy.git`

`sudo docker build --no-cache=true -t="oceanzus/ooi_ui_deploy:v1" .`
### Launch Container
`sudo docker run -d -p <host external ip>:5000:5000 --name ooiui --link ooiuiservices:ooiuiservices oceanzus/ooi_ui_deploy:v1`

### Optional - Manual Container Startup
`sudo docker run -t -i -p <host external ip>:5000:5000 --name ooiui --link ooiuiservices:ooiuiservices oceanzus/ooi_ui_deploy:v1 /bin/bash`

`./start_ooi-ui.sh`


### Remove ALL Docker containers
`sudo docker rm $(docker ps -a -q)`

### Remove ALL Docker images
`sudo docker rmi $(docker images -q)`