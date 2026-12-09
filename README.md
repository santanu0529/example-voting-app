# Example Voting App – Docker Image Validation

## Overview

The Example Voting App is a simple distributed application that demonstrates how multiple services communicate with each other using Docker containers.

This repository was updated as part of a DevOps assessment to implement an automated Docker image validation check using GitHub Actions.

The objective is to ensure that the Vote application Docker image builds successfully, the container starts correctly, and the application responds successfully to an HTTP request.

---

## Application Architecture

The application consists of five main components:

1. **Vote:** A Python-based frontend that allows users to vote between two options.
2. **Redis:** Collects and temporarily stores incoming votes.
3. **Worker:** A .NET application that processes votes and transfers them to the database.
4. **PostgreSQL:** Stores voting data persistently using a Docker volume.
5. **Result:** A Node.js application that displays voting results in real time.

### Architecture Flow

Vote Application → Redis → Worker → PostgreSQL → Result Application

---

## Technologies Used

- Docker
- Docker Compose
- GitHub Actions
- Python
- Node.js
- .NET
- Redis
- PostgreSQL
- Kubernetes

---

## Getting Started

### Prerequisites

- Docker Desktop (Windows/Mac) or Docker Engine (Linux)
- Docker Compose
- Git

### Run the Application Using Docker Compose

Clone the repository:

```bash
git clone <repository-url>
```

Navigate into the project directory:

```bash
cd <repository-directory>
```

Build and start the application:

```bash
docker compose up
```

Once the containers are running, access the applications:

- Vote Application: http://localhost:8080
- Result Application: http://localhost:8081

To stop the application:

```bash
docker compose down
```

---

## Run Using Docker Swarm

Initialize Docker Swarm:

```bash
docker swarm init
```

Deploy the application:

```bash
docker stack deploy --compose-file docker-stack.yml vote
```

---

## Run the Application in Kubernetes

The Kubernetes configuration files are available in the `k8s-specifications` directory.

Create the deployments and services:

```bash
kubectl create -f k8s-specifications/
```

Access the applications:

- Vote Application: http://<host-ip>:31000
- Result Application: http://<host-ip>:31001

To remove the Kubernetes resources:

```bash
kubectl delete -f k8s-specifications/
```

---

# DevOps Assessment: Docker Image Validation

## Objective

Implement a GitHub Actions CI workflow that automatically validates the Docker image of the Vote application whenever a Pull Request is opened or updated.

The validation ensures that the Docker image is buildable and that the application can start and serve HTTP requests successfully.

## What the GitHub Actions Workflow Does

The workflow performs the following steps:

1. Checks out the Pull Request code.
2. Sets up the Docker environment on the GitHub Actions runner.
3. Builds the Docker image using the existing `vote/Dockerfile`.
4. Uses `./vote` as the Docker build context.
5. Starts a container using the newly built image.
6. Maps host port `8080` to container port `80`.
7. Waits for the application to become ready.
8. Sends an HTTP GET request to the root endpoint (`/`).
9. Verifies that the application returns HTTP status code `200`.
10. Captures container logs if the smoke test fails.
11. Removes the test container after execution.

## Workflow Trigger

The GitHub Actions workflow runs automatically on:

- Pull Request opened
- Pull Request synchronized (new commits pushed)
- Pull Request reopened

The workflow is designed to validate changes before they are merged into the target branch.

## Docker Image Validation

The workflow uses the existing Dockerfile:

```text
vote/Dockerfile
```

Docker build context:

```bash
./vote
```

The image is built locally on the GitHub Actions runner and used for container testing.

No external image registry is required.

## How to Run the Workflow Again

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **Vote Docker Image Validation**.
4. Open the latest workflow run.
5. Select **Re-run all jobs** if you want to execute the validation again.

---

## Verification and Test Results

The following checks were successfully completed:

| Validation | Result |
|---|---|
| Docker image build | Passed |
| Container startup | Passed |
| Application readiness | Passed |
| HTTP smoke test | Passed |
| Expected HTTP response | 200 |
| GitHub Actions workflow | Successful |

The successful HTTP 200 response confirms that the Vote application served its root page from the test container.

---

## Troubleshooting and Debugging

During Docker-based CI validation, the following checks are useful when diagnosing failures.

### 1. Docker Image Build Failure

**Possible reason:**
- Incorrect Dockerfile path.
- Incorrect build context.
- Missing application dependencies.

**Troubleshooting:**

Verify the Dockerfile path and build context:

```bash
docker build -t vote-app:test ./vote
```

### 2. Container Startup Failure

**Possible reason:**
- Application startup error.
- Incorrect container configuration.
- Missing dependencies.

**Troubleshooting:**

Check container status:

```bash
docker ps -a
```

Inspect container logs:

```bash
docker logs <container-id>
```

### 3. HTTP Smoke Test Failure

**Possible reason:**
- Application is not ready.
- Incorrect port mapping.
- Application is not responding to HTTP requests.

**Troubleshooting:**

Check the application using:

```bash
curl -i http://localhost:8080/
```

Verify that the expected HTTP response is `200`.

### 4. GitHub Actions Workflow Failure

**Troubleshooting:**

- Open the Actions tab.
- Select the failed workflow run.
- Inspect the failed job and step logs.
- Identify the error and correct the workflow or application configuration.
- Push the changes and verify the new workflow run.

---

## Assessment Limitations

This CI workflow validates only the Vote application container.

It does not validate:

- Actual voting functionality.
- Redis connectivity.
- Worker processing.
- PostgreSQL database integration.
- Result application functionality.
- The complete distributed application stack.

The purpose of this assessment is to verify Docker image buildability and basic application availability, not to perform complete end-to-end testing.

---

## Environment and Tool Versions

| Configuration | Value |
|---|---|
| CI Platform | GitHub Actions |
| Runner | ubuntu-24.04 |
| Docker Version | 28.0.4 |
| Docker Build Context | ./vote |
| Dockerfile | vote/Dockerfile |
| Container Port | 80 |
| Host Port | 8080 |
| Expected HTTP Status | 200 |
| Workflow Trigger | pull_request |

### Tested Commit

```text
ad92cc264a155f42e1cf6246344690cfaf5aa40c
```

---

## Reproducibility

The workflow uses the existing Dockerfile available in the repository.

All validation steps execute within the GitHub Actions runner.

The assessment does not require:

- External cloud infrastructure.
- Docker image publishing.
- External container registries.
- Additional application secrets.
- Manual deployment.

---

## Key DevOps Concepts Demonstrated

Through this assessment, the following DevOps concepts were implemented and explored:

- Continuous Integration (CI).
- GitHub Actions automation.
- Docker image building.
- Container lifecycle management.
- Docker port mapping.
- HTTP smoke testing.
- Pull Request validation.
- Automated failure diagnostics.
- CI pipeline verification.

---

## Conclusion

This assessment demonstrates how GitHub Actions can automate Docker image validation as part of a Continuous Integration workflow.

By building the Vote application image, running a container, and checking its HTTP response, the workflow helps identify potential application and container issues before changes are merged.

The implementation provides a basic but practical example of automated CI validation using Docker and GitHub Actions.
