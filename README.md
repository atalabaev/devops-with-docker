# DevOps with Docker — Fall 2026

Solutions for exercises 1.7 and 1.8 of the University of Helsinki's DevOps with Docker course. The repository also includes the official exercise template and tests for later exercises.

## Exercise 1.7 — Image for script

The image uses Ubuntu 24.04, installs curl, and runs the provided script. From the repository root, run:

```sh
cd 1_07
docker build -t curler .
docker run --rm -it curler
```

At the `Input website:` prompt, enter a hostname such as `helsinki.fi`. Press Ctrl+C to exit.

## Exercise 1.8 — Two line Dockerfile

The Dockerfile passes `server` to the base image's entrypoint. From the repository root, run:

```sh
cd 1_08
docker build --platform linux/amd64 -t web-server .
docker run --platform linux/amd64 --rm web-server
```

The server logs `Listening and serving HTTP on :8080`. Press Ctrl+C to stop it.

## Run the checks

From the repository root, with Docker running and Python 3 installed:

```sh
cd tests
bash ./test_1_07_curler.sh
DOCKER_DEFAULT_PLATFORM=linux/amd64 bash ./test_1_08_web_server.sh
```
