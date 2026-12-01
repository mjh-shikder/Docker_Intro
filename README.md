# Docker Intro

A small Express app for learning the basics of Docker. The app listens on port
`5000` and responds with `Hello World!`.

## What is Docker?

Docker is a platform for packaging and running applications in containers. It
helps an app run consistently across a developer's computer, a test environment,
and a server by shipping the app with the dependencies and runtime it needs.

## What is an image?

A Docker image is a packaged blueprint for an application. It contains the
application files, runtime, dependencies, and configuration needed to start a
container. This project's `Dockerfile` describes how to build its image.

## What is a container?

A container is a running (or stopped) instance of an image. You can start
multiple containers from the same image, each with its own process and
configuration. Containers are isolated from one another and share the host
operating system's kernel, so they are generally lighter than virtual machines.

**In short:** the Dockerfile describes how to make an image; the image is the
package; a container is that package running.

## How does Docker work?

1. The Docker CLI sends commands to the Docker Engine.
2. `docker build` reads the `Dockerfile` and packages the app into an image.
3. `docker run` asks the engine to create and start a container from that image.
4. Ports, files, and environment variables can be connected to the container
   when it starts.

## What is Docker used for?

- Running an app consistently on different machines.
- Keeping an app and its dependencies isolated from other apps.
- Quickly starting multiple copies of a service.
- Packaging apps for development, testing, and deployment.

## Run this project with Docker

You need Docker Desktop (Windows or macOS) or Docker Engine (Linux) installed
and running.

Build an image from the project directory:

```sh
docker build -t docker-intro .
```

Start a container and publish its port:

```sh
docker run -d --name docker-intro-app -p 5000:5000 docker-intro
```

Open [http://localhost:5000](http://localhost:5000). You should see `Hello
World!`.

In `-p 5000:5000`, the first port is on your computer and the second is inside
the container. `EXPOSE 5000` in the Dockerfile documents the app's container
port; `-p` is what makes it reachable from your computer.

## Docker command shortcuts

| Command | What it does |
| --- | --- |
| `docker build -t docker-intro .` | Build an image from the current directory |
| `docker images` | List locally available images |
| `docker run -d --name docker-intro-app -p 5000:5000 docker-intro` | Start the app in the background |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers, including stopped ones |
| `docker logs docker-intro-app` | Show the app's output |
| `docker stop docker-intro-app` | Stop the container |
| `docker start docker-intro-app` | Start the stopped container again |
| `docker rm docker-intro-app` | Remove the stopped container |
| `docker rmi docker-intro` | Remove the image |

To see logs as they arrive, use `docker logs -f docker-intro-app` and press
`Ctrl+C` to stop following them. This does not stop the container.

To stop and remove the container in one step, use:

```sh
docker rm -f docker-intro-app
```

If port `5000` is already in use on your computer, publish a different host
port, for example `-p 8080:5000`, and open [http://localhost:8080](http://localhost:8080).

## What does this project's Dockerfile do?

```dockerfile
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["node", "index.js"]
```

- `FROM` chooses a small Node.js base image.
- `WORKDIR` sets the app directory inside the image.
- `COPY` and `RUN` copy the package manifests and install production
  dependencies.
- The next `COPY` adds the app files.
- `EXPOSE` documents the port used by the app.
- `CMD` starts the Express server when a container runs.

After changing the app, rebuild the image and replace the old container:

```sh
docker build -t docker-intro .
docker rm -f docker-intro-app
docker run -d --name docker-intro-app -p 5000:5000 docker-intro
```