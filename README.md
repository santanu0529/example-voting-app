# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.

## Docker Image Validation — Vote Application

### What this check verifies

This GitHub Actions workflow validates the Docker image of the vote application.

It performs the following steps:

1. Checks out the pull request code.
2. Builds the Docker image using `vote/Dockerfile`.
3. Starts a container from the built image.
4. Maps host port 8080 to container port 80.
5. Sends an HTTP request to the application.
6. Requires an HTTP 200 response for success.
7. Removes the test container after execution.

### How to run the check

The workflow runs automatically when a pull request is opened, synchronized, or reopened.

To run it again:

1. Open the repository's Actions tab.
2. Select Vote Docker Image Validation.
3. Open the workflow run.
4. Select Re-run all jobs.

### Test result

- Docker image build: Passed
- Container startup: Passed
- HTTP smoke test: Passed
- Expected HTTP status: 200
- GitHub Actions workflow: Successful

### Limitation

This check validates only the vote application container. It does not test the complete voting application stack, including Redis, the worker, and the result application.

### Environment

- GitHub Actions runner: ubuntu-24.04
- Dockerfile: vote/Dockerfile
- Docker build context: ./vote
- Container port: 80
- Host port: 8080
- Workflow trigger: pull_request

### Reproducibility

The workflow uses the Dockerfile already present in the repository. No external infrastructure, deployment, image publishing, or secrets are required.

## Docker Image Validation – Assessment

# Vote Application Docker Image Validation

## Overview
This project adds a GitHub Actions pull-request check to validate the Docker image of the Vote application.

## What the Check Verifies
1. Builds the existing `vote/Dockerfile` using `vote` as the build context.
2. Starts a container using the newly built image.
3. Waits for the application to become ready.
4. Sends an HTTP GET request to the root endpoint (`/`).
5. Requires an HTTP 200 response.
6. Captures container logs if the smoke test fails and removes the test container.

## How to Run
Open a pull request in this repository targeting its default branch. The GitHub Actions workflow runs automatically when the pull request is opened or updated.

## Limitation
This check validates only whether the Vote application starts and serves its root page. It does not test voting functionality, Redis integration, or the complete application stack.

## Verification
- Docker image build: Successful
- Container startup: Successful
- HTTP smoke test: Passed
- HTTP response: 200
- Workflow status: Successful

## Tested Commit and Tool Versions
- Final tested commit: ad92cc264a155f42e1cf6246344690cfaf5aa40c
- GitHub Actions runner: ubuntu-24.04
- Docker version: Docker version 28.0.4, build b8034c0
