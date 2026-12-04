# Session 03 — Deploy with Docker Compose

Open the cloned `epi-devops-day-app` folder that contains the Dockerfile from [Session 02](../session02/Readme.md). Use the `karimarous/epi-devops-day-app:v1` image built in that session. If the Session 02 container is still running, stop it with `docker stop epi-devops-day-app-local` to free port 8080.

## 1. Create the Compose file

Create `docker-compose.yaml` beside the Dockerfile.

```yaml
services:
  web:
    image: karimarous/epi-devops-day-app:v1
    pull_policy: always
    ports:
      - "127.0.0.1:8080:80"
```

Compose uses the local Session 02 image. If the image is missing on this machine, build it from the app folder with `docker build -t karimarous/epi-devops-day-app:v1 .`.

## 2. Start and test the deployment

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

The `web` service should be `Up`.
Open `http://127.0.0.1:8080/` to verify that the Nova homepage renders. If the request fails, check the service logs with `docker compose logs web`. 

## 3. Stop the deployment

```bash
docker compose down
```

## 4. Push the code Github repo

```bash
git commit -m "add Dockerfile and docker-compose.yaml"
```
