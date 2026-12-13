# Jenkins CI/CD Pipeline with Docker

## Project Description
This project demonstrates a CI/CD pipeline using Jenkins and Docker. Jenkins automatically checks out the source code, builds a Docker image, deploys the application, and verifies that it is running.

## Tools Used
- Jenkins
- Docker
- Git and GitHub
- Nginx
- Windows

## Pipeline Stages
1. **Checkout** – Retrieves source code from GitHub.
2. **Build** – Builds the Docker image named `jenkins-cicd-app`.
3. **Deploy** – Runs the application in a Docker container.
4. **Test** – Checks the application response and welcome message.
5. **Verify** – Checks the running Docker container.

## Application URL
http://localhost:8082

## Expected Output
Welcome to Jenkins CI/CD Pipeline!

## Docker Details
- Image Name: `jenkins-cicd-app`
- Container Name: `jenkins-cicd-app`
- Port Mapping: `8082:80`

## How to Run
1. Start Docker Desktop.
2. Open Jenkins at http://localhost:8081.
3. Open the `jenkins-cicd-pipeline` job.
4. Click **Build Now**.
5. Check the pipeline console output.
6. Open http://localhost:8082 to verify the application.

## Author
Jenkins CI/CD Task 2
