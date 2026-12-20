# jenkins_config
## Start fresh
docker system prune -a --volumes

docker compose down

docker compose build --no-cache --pull jenkins

docker compose up -d

docker images

docker run --name jenkins -p 8089:8080 -id -v jks:/var/jenkins_home  jenkins_config-jenkins
