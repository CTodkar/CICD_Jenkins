# Jenkins CI/CD for Spring Boot

Jenkins builds a Spring Boot web app and tags its Docker image with the build number and the first 12 characters of the Git commit. For example, `42-abcdef123456` links Jenkins build 42 to the source revision `abcdef123456`.

**Two actions control a rollout.** Approve the image update in Jenkins to change the Deployment in Git. Then sync the application in Argo CD to apply that revision to Kubernetes.

```mermaid
flowchart LR
    Repo[GitHub main] -->|Checkout| CI[Jenkins]
    CI -->|Maven verify| Jar[Spring Boot JAR]
    CI -. Optional scan .-> SQ[SonarQube]
    Jar -->|Docker build and push| Hub[Docker Hub]
    CI -->|Approved image update| Git[Deployment in Git]
    Git -->|Track main| CD[Argo CD]
    CD -->|Manual sync| K8s[Kubernetes]
    Hub -->|Image pull| K8s
```

## Run locally

From the repository root, use JDK 11 and Maven to build the [application](spring-boot-app/pom.xml). The [Dockerfile](spring-boot-app/Dockerfile) expects the resulting JAR at `spring-boot-app/target/spring-boot-web.jar`.

```sh
mvn -f spring-boot-app/pom.xml clean verify
java -jar spring-boot-app/target/spring-boot-web.jar
```

Open [the home page](http://localhost:8080/). To try the container instead, stop the Java process, start a Linux-compatible Docker engine, and run these commands from the same directory.

```sh
docker build -t cicd-jenkins:local spring-boot-app
docker run --rm -p 8080:8080 cicd-jenkins:local
```

If Jenkins already uses port 8080, use `-p 8081:8080` for Docker or append `--server.port=8081` to the Java command.

## Configure Jenkins

1. Choose a Windows or Unix agent with Git, Maven, a Java 11-compatible JDK, and access to the Docker engine. Verify that the Jenkins service account can run `docker version`. Windows publishing uses PowerShell.
2. Create a **Pipeline script from SCM** job using Git, repository `https://github.com/CTodkar/CICD_Jenkins.git`, branch `*/main`, and script path [spring-boot-app/Jenkinsfile](spring-boot-app/Jenkinsfile). Configure checkout credentials if needed.
3. Enable Declarative Pipeline, Git, Credentials Binding, JUnit, and Pipeline Input Step. The manifest push uses the Git tool named `Default`.
4. Set the environment variables below in trusted Jenkins configuration. Store tokens in Jenkins Credentials and put only the credential IDs in the corresponding variables.

| Variable | Value |
| --- | --- |
| `SONAR_HOST_URL` | SonarQube URL reachable from the agent |
| `SONAR_CREDENTIALS_ID` | Secret text credential for the `CTodkar_CICD_Jenkins` SonarQube project |
| `DOCKERHUB_REPOSITORY` | Lowercase Docker Hub namespace and repository, such as `example/cicd-jenkins` |
| `DOCKERHUB_CREDENTIALS_ID` | Username and password credential with a Docker Hub push token as the password |
| `GITHUB_CREDENTIALS_ID` | Username and password credential with a token permitted to write repository contents on `main` |

For a build-only run, leave the optional integration variables unset. The Docker build still runs. The pipeline pushes manifest updates directly to `CTodkar/CICD_Jenkins`. If your branch rules require pull requests, leave the GitHub write credential unset and submit the image change through review.

## Follow a build

| Stage | Expected behavior |
| --- | --- |
| Checkout | Read the job's Git revision and calculate the image tag. |
| Build and test | Run `mvn -B -ntp clean verify`, archive the JAR, and collect available JUnit reports. The repository currently has no test classes. |
| SonarQube analysis | Scan eligible main builds when both SonarQube variables are set. The pipeline does not wait for a quality gate. |
| Build Docker image | Package the JAR as `cicd-jenkins:<build>-<short-sha>`. |
| Publish to Docker Hub | Push the tagged image on configured main builds. Pull requests, tags, and commits marked `[jenkins-image]` skip publishing. |
| Update Kubernetes image | After publishing, use the GitHub credential to commit the new image to the [Deployment](spring-boot-app-manifests/deployment.yml) after approval. The 30-minute pipeline timeout includes approval time. |

## Deploy with Argo CD

The [Application](Argo-CD/argocd-basic.yaml) assumes an existing Argo CD installation in the `argocd` namespace. It tracks [spring-boot-app-manifests](spring-boot-app-manifests) on `main` and targets the current cluster's `default` namespace.

1. Check `kubectl config current-context`. Confirm Argo CD can read the repository and the cluster can pull the published image.
2. Inspect `deployment.yml` on GitHub. **Wait until the placeholder `registry.invalid/cicd-jenkins:unpublished` has been replaced** with a published tag. If updating manually, use the full image reference from the successful Docker push.
3. Run `kubectl apply -f Argo-CD/argocd-basic.yaml`. In Argo CD, open `spring-boot-app`, review the revision and diff, then select **Sync**.
4. Verify both replicas and forward the [Service](spring-boot-app-manifests/service.yml) to a local port.

```sh
kubectl -n default rollout status deployment/spring-boot-app
kubectl -n default get pods -l app=spring-boot-app
kubectl -n default port-forward service/spring-boot-app-service 8081:80
```

Keep the forwarding command running and open [localhost:8081](http://localhost:8081/). The NodePort Service routes port 80 to container port 8080. Kubernetes allocates the node port.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Docker cannot connect | Check the engine and agent permissions under the Jenkins service account. |
| Publish or update stage skipped | Check the branch, credential IDs, and previous stage results. An image update commit intentionally skips publishing to prevent a loop. |
| Git rejects a push | Check branch rules and token permissions. If main advanced, rebuild the latest revision. |
| Argo CD shows OutOfSync | Review the manifest diff and sync the intended revision manually. |
| Pods show ImagePullBackOff | Use `kubectl -n default describe pods -l app=spring-boot-app` to check the image tag and registry access. |

## Source and adaptations

Based on [Om Jaju's Ultimate_CICD_Project](https://github.com/omjaju18/Ultimate_CICD_Project) at [revision 9bda2b9](https://github.com/omjaju18/Ultimate_CICD_Project/tree/9bda2b9d701dd04c88ed4768303d57699c98a761). See the [upstream history](https://github.com/omjaju18/Ultimate_CICD_Project/commits/master/) for the original contributions. This repository adapts the pipeline for Windows and Unix agents, adds approval before manifest updates, and defines an Argo CD Application for this repository's main branch.
