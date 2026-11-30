## Docker Architecture

Docker follows a client-server architecture.

- **Docker Client:** The `docker` command we use in the terminal.
- **Docker Daemon (`dockerd`):** Runs in the background and manages images, containers, networks and volumes.
- **Docker Registry:** Stores Docker images, such as Docker Hub or GitHub Container Registry.
- **Docker Engine:** The overall Docker platform that includes the daemon, APIs and related components.

Example:

```bash
docker run nginx
```

The Docker client sends a request to the Docker daemon, which pulls the image if needed and creates and starts the container.

## Docker Image vs Container

- An image is read-only and contains the application and its dependencies.
- A container is created from an image.
- Each container has its own writable layer.
- Changes made inside a container are usually lost when the container is removed.
- Multiple containers can be created from the same image.

## Docker Image Layers

- Docker images are built in layers.
- Each Dockerfile instruction can create a new layer.
- Layers are cached and reused to make builds faster.
- If an instruction changes, Docker may need to rebuild that layer and the layers after it.

Example:

```dockerfile
FROM python:3.12
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

If only application code changes, Docker can reuse the dependency installation layer.

## Dockerfile Important Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files from the build context |
| `RUN` | Executes commands while building the image |
| `CMD` | Defines the default command when the container starts |
| `ENTRYPOINT` | Defines the main executable |
| `ENV` | Sets environment variables |
| `EXPOSE` | Documents the port the application uses |
| `ARG` | Defines a variable available during image build |
| `USER` | Sets the user that runs the application |
| `HEALTHCHECK` | Defines how Docker checks container health |

### CMD vs ENTRYPOINT

- `CMD` provides the default command or arguments.
- `ENTRYPOINT` defines the main executable.
- `CMD` can provide default arguments to `ENTRYPOINT`.

Example:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

The container runs:

```bash
python app.py
```

We can override the default argument:

```bash
docker run my-image another.py
```

This runs `python another.py`.

## Docker Build Context and .dockerignore

The build context is the set of files sent to Docker during an image build.

```bash
docker build -t my-app .
```

Here, `.` means the current directory is the build context.

A `.dockerignore` file excludes unnecessary files from the build context.

Example:

```text
.git
__pycache__
*.pyc
.env
venv
```

Why use `.dockerignore`?

- Reduces build context size.
- Makes builds faster.
- Prevents unnecessary files and secrets from being copied into images.

## Docker Port Mapping

A container's application port is not automatically accessible from the host.

```bash
docker run -d -p 8080:80 nginx
```

- `8080` is the host port.
- `80` is the container port.

The application inside the container listens on port 80, and we access it through host port 8080.

Important: `EXPOSE 80` in a Dockerfile does not publish the port. We need `-p` or Compose port configuration.

## Docker Environment Variables

Environment variables help configure an application without changing its image.

```bash
docker run -e APP_ENV=development my-app
```

We can also load variables from a file:

```bash
docker run --env-file .env my-app
```

Do not store passwords, API keys or other secrets directly in a Dockerfile or image.

## Docker Networking

Docker networks allow containers to communicate with each other.

Common network types:

- **Bridge:** Default network commonly used for containers on a single Docker host.
- **Host:** Container uses the host's network namespace.
- **None:** Container has no normal network connectivity.

Create a network:

```bash
docker network create my-network
```

Run containers on it:

```bash
docker run -d --name app --network my-network my-app
docker run -d --name db --network my-network postgres
```

Containers on the same user-defined bridge network can communicate using container names.

For example, the application can connect to the database using hostname `db`.

## Docker Volume vs Bind Mount

Both are used to persist or share data.

### Named Volume

Docker manages the storage location.

```bash
docker volume create app-data

docker run -v app-data:/app/data my-app
```

### Bind Mount

Uses a specific directory from the host machine.

```bash
docker run -v /home/user/data:/app/data my-app
```

Difference:

- Named volume: Managed by Docker.
- Bind mount: Uses a specific host path.

## Docker Compose Important Concepts

- **Service:** Defines how a container should run.
- **Image:** Image used by the service.
- **Ports:** Port mapping.
- **Volumes:** Persistent or shared storage.
- **Environment:** Environment variables.
- **Depends_on:** Defines service startup dependency.

Example:

```yaml
services:
  app:
    image: my-app
    ports:
      - "8000:8000"
    depends_on:
      - db

  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example
```

`depends_on` controls startup order, but it does not automatically guarantee that the database is ready to accept connections.

## Docker Registry

A Docker registry stores and distributes images.

Examples:

- Docker Hub
- GitHub Container Registry (GHCR)
- Amazon Elastic Container Registry (ECR)

Important commands:

```bash
docker login

docker tag my-app:latest username/my-app:1.0

docker push username/my-app:1.0

docker pull username/my-app:1.0
```

Typical workflow:

Build image → Tag image → Push image → Pull image → Run container

## Multi-stage Docker Build

Multi-stage builds help create smaller and cleaner images.

The build stage contains tools required to build the application.

The final stage contains only what is needed to run it.

Example:

```dockerfile
FROM golang:1.24 AS build
WORKDIR /app
COPY . .
RUN go build -o app

FROM alpine:latest
WORKDIR /app
COPY --from=build /app/app .
CMD ["./app"]
```

Benefits:

- Smaller final image.
- Build tools are not included in the final image.
- Reduced attack surface.

## Container Lifecycle

```text
Created → Running → Stopped → Removed
```

Useful commands:

```bash
docker create nginx
docker start <container_id>
docker stop <container_id>
docker restart <container_id>
docker rm <container_id>
```

A stopped container still exists. Removing a container deletes the container, but its named volumes are not automatically deleted.

## Important Troubleshooting Commands

```bash
docker inspect <container>
docker exec -it <container> sh
docker logs -f <container>
docker stats
docker top <container>
docker system df
```

- `inspect`: Shows detailed container or image information.
- `exec`: Runs a command inside a running container.
- `logs`: Displays container logs.
- `stats`: Shows CPU and memory usage.
- `top`: Shows processes inside a container.
- `system df`: Shows Docker disk usage.

## Docker Security Basics

- Run containers as a non-root user whenever possible.
- Use trusted and minimal base images.
- Do not store secrets inside images.
- Keep images updated.
- Use resource limits when required.
- Avoid running privileged containers unless necessary.

## Docker Resource Limits

Containers can be restricted to prevent one application from consuming all host resources.

```bash
docker run -d --memory=512m --cpus=1 my-app
```

This limits the container to 512 MB memory and approximately one CPU.

## Quick Interview Questions

**1. Can we create multiple containers from one image?**  
Yes. Each container has its own writable layer.

**2. What happens when a container is deleted?**  
Its writable layer is deleted. Data stored in volumes can remain.

**3. Does Docker require a complete OS for every container?**  
No. Containers share the host OS kernel.

**4. Is a container a lightweight VM?**  
Not exactly. Containers use OS-level isolation, while VMs virtualize hardware and run their own guest OS.

**5. Does `docker stop` delete a container?**  
No. It stops the container but keeps it available to start again.

**6. What is the difference between `docker run` and `docker start`?**  
`docker run` creates and starts a new container. `docker start` starts an existing stopped container.

**7. What is the difference between `RUN` and `CMD`?**  
`RUN` executes during image build. `CMD` executes when the container starts.

**8. What is the difference between `COPY` and `ADD`?**  
`COPY` copies files and directories. `ADD` has additional features, such as extracting local tar archives. Prefer `COPY` when those extra features are not needed.

**9. Why do we use Docker Compose?**  
To define and manage multiple related containers using one configuration file.

**10. Does Docker guarantee identical behavior everywhere?**  
It provides a consistent application environment, but host OS, CPU architecture, kernel and external dependencies can still cause differences.
