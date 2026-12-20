# jenkins_config
## Start fresh
docker system prune -a --volumes

docker compose down

docker compose build --no-cache --pull jenkins

docker compose up -d
