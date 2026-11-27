# Docker Architecture & Docker Workflow

![Docker Architecture](docker-architecture.png)

## What Happens When You Run `docker run nginx`

| Step | What Happens                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------------------ |
| 1    | **You type the command.** The Docker client (your terminal) passes the request to the Docker daemon.        |
| 2    | **The daemon checks for a local copy.** It looks on the host for an image called `nginx`.                    |
| 3    | **It downloads the image if needed.** If `nginx` isn't on the host, the daemon pulls it from Docker Hub and saves it there. |
| 4    | **It starts a container.** The daemon uses the image as a template to create a running container, and `nginx` is now live. |
| 5    | **The next run is faster.** The image is already stored locally, so there's no download.                     |

## The 7 Components (One Line Each)

| Component                 | Description                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Docker host                | The physical machine or VM where Docker is installed.                                                   |
| Dockerfile                 | A text file of instructions for building an image.                                                      |
| Docker image               | A read-only package with the OS files, source code, dependencies, tools and libraries the app needs.   |
| Docker Hub / registry      | An online store that keeps and shares images.                                                           |
| Docker client              | Where you type commands. It sends them to the daemon.                                                   |
| Docker daemon (engine)     | The software that creates and manages images, containers and volumes. Every command actually runs here. |
| Docker container           | A running copy of an image, where your app actually executes.                                           |

## The Key Relationship to Remember

```
Dockerfile → (build) → Image → (run) → Container
```

- An **image** is like a class in programming, and a **container** is like an object created from it.
- One image can start many containers. In the diagram, the Ubuntu image starts several containers.
- Images are **read-only**. Containers add a thin writable layer on top, so each one can hold its own changes while it runs.

## Quick Recap

The client asks, the daemon does the work, the registry stores images, the image is the template, and the container is the running app.
