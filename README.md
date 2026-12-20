# Jenkins CI/CD for Spring Boot

This project explores how to deliver a Spring Boot application to Kubernetes using Jenkins and Argo CD. The goal is to trace each deployment back to the build that produced its Docker image.

This first commit documents the design. The application and pipeline files are still to come.

## Planned workflow

1. Jenkins checks out the application and runs `mvn clean package` to compile it, run tests, and package the JAR.
2. SonarQube analyzes the Java source for code quality issues.
3. Jenkins builds a Docker image, tags it with the build number, and pushes it to Docker Hub.
4. Jenkins updates the image tag in the Kubernetes Deployment manifest and commits the change to Git.
5. Argo CD detects the change and syncs the cluster with the manifest.

## Prerequisites

| Task | What you need |
| --- | --- |
| Build locally | Git, JDK 11, and Maven |
| Run continuous integration | Jenkins with a Docker-capable agent and access to SonarQube |
| Publish images | A Docker Hub repository and push credentials |
| Deploy | A Kubernetes cluster, kubectl, and Argo CD with access to the Git repository |

Store registry and Git credentials in Jenkins. Keep tokens out of the pipeline file and deployment manifests.

## Source

This project is based on [Om Jaju's Ultimate_CICD_Project](https://github.com/omjaju18/Ultimate_CICD_Project). The [original commit history](https://github.com/omjaju18/Ultimate_CICD_Project/commits/master/) records the upstream work.
