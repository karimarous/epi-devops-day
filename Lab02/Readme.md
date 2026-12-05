# Lab 02 — Build and test a Docker image

## 1. Start Docker Desktop
Start Docker Desktop in Linux container mode.
In VS Code `Terminal` ensure that you're in `epi-devops-day-project` folder. Run the Docker commands below from that folder.

## 2. Create the Dockerfile

Create a file named `Dockerfile` in the `root` directory. The first stage uses Node.js to build the static Astro site. The second stage copies the generated `dist/` files into Nginx, which serves the site on port 80.

```dockerfile
FROM node:24-bookworm-slim AS build
WORKDIR /app

COPY . .
RUN npm ci
RUN npm run build && test -s dist/index.html

FROM nginx:stable-alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
EXPOSE 80
```

Create a `.dockerignore` file beside the Dockerfile to exclude local dependencies, generated output, Git metadata, and environment files from the build context.

```dockerignore
node_modules
dist
.astro
.git
.env
.env.*
!.env.example
```

## 3. Build the image
1. Log into Dockerhub from CLI

```bash
docker login
```

Copy the provided code and press `Enter` 

2. Build the image

```bash
docker build -t docker-user-name/epi-devops-day-app:v1 .
```

3. Push the image to Dockerhub
```bash
docker build -t docker-user-name/epi-devops-day-app:v1 .
```

## 4. Run and test the image

```bash
docker run --rm -d --name epi-devops-day-app-local -p 8080:80 karimarous/epi-devops-day-app:v1
```

Open `http://localhost:8080/` and confirm that the Nova homepage loads with its styles and images. If the first request reports a connection error, retry after a few seconds. If it still fails, inspect the container with `docker ps -a` and `docker logs epi-devops-day-app-local` while the container exists.

## 5. Stop the container
Stop the container when you finish. Docker removes it automatically because it was started with `--rm`.

```bash
docker stop epi-devops-day-app-local
```
