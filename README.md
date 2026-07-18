# Docker — First Container Build

A minimal "hello world" project used to practice the core Docker workflow: writing a Dockerfile, building an image, and running it as a container.

## What's in this repo

- `app.py` — a single-line Python script that prints `Hello World`
- `Dockerfile` — builds a container image on top of `ubuntu:latest`, installs Python 3, and runs `app.py`
- `commands.md` — reference notes on Docker CLI commands
- `networking.md` — notes on Docker networking concepts
- `volumes.md` — notes on Docker volumes and data persistence

## Dockerfile walkthrough

```dockerfile
FROM ubuntu:latest        # base image
WORKDIR /app               # working directory inside the container
COPY . /app                 # copy project files into the image
RUN apt-get update && apt-get install -y python3 python3-pip   # install Python
ENV NAME World               # example environment variable
CMD ["python3", "app.py"]     # run the script when the container starts
```

## Getting Started

```bash
git clone https://github.com/Maneeshpuli/Docker.git
cd Docker

# Build the image
docker build -t docker-hello-world .

# Run the container
docker run docker-hello-world
```

Expected output:

```
Hello World
```

## What I learned building this

- How a Dockerfile's instructions each create a layer in the final image
- The difference between a base image (`ubuntu:latest`) and installing dependencies on top of it
- How `WORKDIR`, `COPY`, `RUN`, `ENV`, and `CMD` each play a distinct role in building and running a container
- The full build → run → (push) lifecycle for a Docker image

## Acknowledgments

Built while learning Docker fundamentals through Abhishek Veeramalla's [Docker-Zero-to-Hero](https://github.com/iam-veeramalla/Docker-Zero-to-Hero) course. This repo reflects my own build and notes from working through the material.
