# Session 02 — Build and test a Docker image

Start Docker Desktop in Linux container mode. In your terminal, open the cloned `epi-devops-day-app` folder that contains `package.json` and `package-lock.json`. Run the Docker commands below from that folder.

## 1. Create the Dockerfile

Create a file named `Dockerfile` beside `package.json`. The first stage uses Node.js to build the static Astro site. The second stage copies the generated `dist/` files into Nginx, which serves the site on port 80.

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

Copy the application files before running `npm ci` because the project's `postinstall` script uses files under `src/`.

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

## 2. Build the image

```bash
docker build -t karimarous/epi-devops-day-app:v1 .
```

The final `.` uses the current directory as the build context. The build downloads npm dependencies and may also fetch fonts.

## 3. Run and test the image

```bash
docker run --rm -d --name epi-devops-day-app-local -p 127.0.0.1:8080:80 karimarous/epi-devops-day-app:v1
```

Open `http://127.0.0.1:8080/` and confirm that the Nova homepage loads with its styles and images. If the first request reports a connection error, retry after a few seconds. If it still fails, inspect the container with `docker ps -a` and `docker logs epi-devops-day-app-local` while the container exists.

Stop the container when you finish. Docker removes it automatically because it was started with `--rm`.

```bash
docker stop epi-devops-day-app-local
```
