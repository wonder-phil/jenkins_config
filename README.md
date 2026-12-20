# jenkins_config
## Start fresh 
## Ubuntu 24+

sudo apt update

sudo apt install -y docker.io git jq openssl python3

sudo groupadd docker

sudo usermod -aG docker $USER

newgrp docker


docker system prune -a --volumes

> since this repo is jenkins_config we now connect to it

cd jenkins_config


docker volume create jks

docker compose down

docker compose build --no-cache --pull jenkins

docker compose up -d --force-recreate

docker images

docker run --name jenkins -p 8089:8080 -id -v jks:/var/jenkins_home  jenkins_config-jenkins

> Point a browser to http://localhost:8089

> Get Jenkins password for .env

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

