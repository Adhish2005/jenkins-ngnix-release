# Jenkins–Docker–Nginx Release Automation
## Architecture, Handover Files and Ubuntu Server Setup Guide

**GitHub Repository:** https://github.com/Adhish2005/jenkins-ngnix-release  
**Target Environment:** Ubuntu Server 22.04 / 24.04 LTS  
**Project Status:** Local proof of concept completed; company server installation and integration pending.

---

# PART 1 — SYSTEM ARCHITECTURE

## 1. Project Objective

The objective of this project is to automate the deployment of Docker-based applications using Jenkins.

The pipeline automates the process of:

1. Retrieving deployment configuration files from GitHub.
2. Pulling the specified Docker image.
3. Validating the deployment parameters and configuration files.
4. Copying configuration files to their required destinations.
5. Validating Nginx configuration syntax.
6. Deploying the application container.
7. Deploying the Nginx reverse proxy container.
8. Verifying that the containers are running and that HTTP requests can pass through the reverse proxy.

This reduces the need for manual Docker commands and configuration file management during releases.

## 2. Architecture Overview

The system consists of five primary components:

- **Jenkins Controller:** Manages pipeline execution, job configuration, parameters and build results.
- **Jenkins Deployment Agent:** Executes the pipeline commands, checks out the repository and communicates with Docker.
- **GitHub Repository:** Stores the Jenkinsfile and Nginx configuration files.
- **Docker Engine:** Pulls images, creates containers, manages networks and performs deployments.
- **Nginx:** Acts as the reverse proxy and forwards incoming requests to the application container.

### Deployment architecture

```text
                 DEVELOPER
                     |
                     |
               Push to GitHub
                     |
                     v
              GITHUB REPOSITORY
              -----------------
              Jenkinsfile
              Nginx Configurations
              -----------------
                     |
                     |
                     v
              JENKINS CONTROLLER
              ------------------
              Pipeline Management
              Job Parameters
              Build Status
              ------------------
                     |
                     |
                     v
              DEPLOYMENT AGENT
              ------------------
              Git Checkout
              Parameter Validation
              File Copying
              Docker Commands
              ------------------
                     |
                     |
                     v
                DOCKER ENGINE
              ------------------
              Application Container
              Nginx Proxy Container
              Docker Network
              ------------------
                     |
                     |
                     v
                NGINX PROXY
                     |
                     |
               HTTP Request
                     |
                     v
              APPLICATION CONTAINER
```

The Jenkins controller manages the pipeline, while the deployment agent performs the actual deployment operations.

The agent must have access to the Docker daemon and to the filesystem paths used by the pipeline.

For this implementation, the agent and Docker daemon should operate on the same Ubuntu host unless the deployment paths and Docker bind mounts are deliberately configured for a remote Docker environment.

## 3. Application Request Flow

The application deployment consists of two Nginx configurations.

### A. Reverse Proxy Nginx

The reverse proxy is responsible for receiving incoming HTTP requests and forwarding them to the application container.

Its configuration is stored at:

`nginx/host/default.conf`

The important directive is:

```nginx
proxy_pass http://app:80;
```

Here, `app` is the Docker container name used as the upstream hostname on the shared Docker network.

### B. Application Container Nginx

The application container has its own Nginx configuration.

Its configuration is stored at:

`nginx/container/default.conf`

It defines the web root and default index page.

### Request flow

```text
Client
  |
  | HTTP request
  v
Nginx Reverse Proxy
  |
  | Docker network
  | app:80
  v
Application Container
  |
  v
Application Response
  |
  v
Nginx Reverse Proxy
  |
  v
Client
```

The reverse proxy and application containers must be connected to the same Docker network for the `app` hostname to resolve correctly.

## 4. Pipeline Execution Flow

The Jenkinsfile defines the following stages:

| Stage | Function |
|---|---|
| Validate Parameters | Checks required deployment parameters. |
| Pull Docker Image | Downloads and verifies the selected image. |
| Checkout Repository | Retrieves the selected Git branch. |
| Validate File Mappings | Checks source and destination paths. |
| Copy Configuration Files | Copies configuration files to deployment directories. |
| Validate Nginx Configurations | Runs Nginx syntax checks. |
| Verify Copied Files | Confirms that the required files exist and are not empty. |
| Deploy Application Container | Creates the application container. |
| Deploy Host Nginx Proxy | Creates the reverse proxy container. |
| Verify Nginx Deployment | Checks container status and tests HTTP connectivity. |

The pipeline reports success or failure in the Jenkins build output.

## 5. Jenkins Parameters

The pipeline accepts four parameters.

| Parameter | Description |
|---|---|
| `DOCKER_IMAGE` | Docker image to be deployed. |
| `GIT_REPO` | GitHub repository containing the configuration files. |
| `GIT_BRANCH` | Git branch from which configuration files are retrieved. |
| `FILE_MAPPINGS` | Source-to-destination mappings for configuration files. |

A file mapping uses the following format:

```text
source/path|destination/path
```

Current mappings:

```text
nginx/host/default.conf|/var/jenkins_home/deployment-files/host/default.conf

nginx/container/default.conf|/var/jenkins_home/deployment-files/container/default.conf
```

The pipeline uses the selected Git branch for configuration checkout. The Jenkins job itself retrieves its Jenkinsfile from the branch configured in Pipeline from SCM.

---

# PART 2 — FILES BEING HANDED OVER

The following files and resources are included in the handover.

## 6. Repository Contents

**Repository:**  
https://github.com/Adhish2005/jenkins-ngnix-release

Relevant repository structure:

```text
jenkins-ngnix-release/
│
├── Jenkinsfile
│
└── nginx/
    ├── host/
    │   └── default.conf
    │
    └── container/
        └── default.conf
```

### File 1: Jenkinsfile

Contains the complete declarative Jenkins pipeline.

It defines:

- Pipeline agent requirements.
- Deployment parameters.
- GitHub checkout.
- Docker image retrieval.
- Configuration validation and copying.
- Nginx configuration testing.
- Container deployment.
- Deployment verification.

### File 2: nginx/host/default.conf

Contains the Nginx reverse proxy configuration.

It defines how incoming requests are forwarded to the application container.

### File 3: nginx/container/default.conf

Contains the Nginx configuration intended for the application container.

It defines the document root and default index page.

### File 4: Technical Handover and Setup Guide

This document explains the architecture, installation prerequisites, server setup, pipeline configuration, testing and known limitations.

## 7. Additional Requirements

The following are infrastructure requirements rather than repository files:

- Ubuntu Server.
- Java runtime supported by the selected Jenkins release.
- Jenkins.
- Git.
- Docker Engine and Docker CLI.
- Jenkins Pipeline and Git integration.
- A Jenkins agent with the `deployment-agent` label.
- Access to the Docker daemon.
- Required filesystem permissions.
- Network access to GitHub and the Docker image registry.

No local machine configuration, Docker Desktop configuration or local Docker-in-Docker environment needs to be transferred.

---

# PART 3 — UBUNTU SERVER SETUP GUIDE

## 8. Installation Assumptions

This guide assumes:

- Ubuntu Server 22.04 or 24.04 LTS.
- A user account with sudo privileges.
- Internet access for package installation and image downloads.
- Jenkins and Docker Engine installed on the same server for the initial setup.
- The application image is compatible with Nginx and supports the configuration mount used in the Jenkinsfile.

For a small test environment, a starting point of 2–4 CPU cores, 4–8 GB RAM and sufficient storage for Jenkins data, Docker images and application logs is reasonable. Production sizing should be based on workload.

**Architecture note:** If the company already operates a Jenkins controller, it does not need to install another controller. It can use this Ubuntu server as a dedicated deployment agent instead. In that arrangement, the agent must be registered with the existing Jenkins controller and given the `deployment-agent` label.

## 9. Step 1 — Update Ubuntu

Connect to the Ubuntu server through SSH or its terminal.

Update the package index and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the basic utilities:

```bash
sudo apt install -y \
    ca-certificates \
    curl \
    wget \
    gnupg \
    git \
    fontconfig \
    openssh-client
```

Verify the Ubuntu version:

```bash
cat /etc/os-release
```

## 10. Step 2 — Install Docker Engine

Docker Engine is responsible for running the application and Nginx containers.

The installation below uses Docker's official Ubuntu package repository.

### 10.1 Add Docker's official signing key

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 10.2 Add the Docker repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Update the package index:

```bash
sudo apt update
```

### 10.3 Install Docker Engine

```bash
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

### 10.4 Enable Docker

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify Docker:

```bash
sudo systemctl status docker
```

Check the Docker version:

```bash
sudo docker --version
```

Test Docker:

```bash
sudo docker run hello-world
```

A successful test should display a message confirming that Docker can download and run a container.

## 11. Step 3 — Install Java

Jenkins requires a supported Java runtime.

For a current Jenkins LTS installation, use Java 21.

Install it:

```bash
sudo apt install -y openjdk-21-jre
```

Verify:

```bash
java -version
```

The command should report Java 21.

## 12. Step 4 — Install Jenkins

Add the official Jenkins LTS repository.

### 12.1 Add the Jenkins signing key

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

### 12.2 Add the Jenkins repository

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### 12.3 Install Jenkins

```bash
sudo apt update
sudo apt install -y jenkins
```

### 12.4 Start Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Verify:

```bash
sudo systemctl status jenkins
```

Jenkins should report that the service is active and running.

### 12.5 Access Jenkins

By default, Jenkins listens on port 8080.

Open:

```text
http://SERVER-IP:8080
```

For initial setup, retrieve the administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Enter this password in the Jenkins setup screen.

Follow the initial setup wizard:

1. Unlock Jenkins.
2. Install suggested plugins.
3. Create an administrator account.
4. Configure the Jenkins URL.
5. Complete the setup.

For company use, Jenkins should be protected by authentication and preferably placed behind an HTTPS reverse proxy or approved internal access gateway.

## 13. Step 5 — Install Required Jenkins Plugins

Open:

**Manage Jenkins → Plugins**

Ensure the following plugins are installed:

| Plugin | Purpose |
|---|---|
| Pipeline | Supports declarative and scripted Jenkins pipelines. |
| Git | Allows Jenkins to retrieve source code from Git repositories. |
| GitHub | Provides GitHub integration and webhook functionality when required. |
| Credentials | Manages credentials used by Jenkins. |

Some installations may already include these plugins through the suggested plugin installation.

Restart Jenkins if requested by the plugin manager.

## 14. Step 6 — Prepare Jenkins for Docker Access

The Jenkins pipeline runs Docker commands from the deployment agent.

For this single-server installation, the Jenkins service account needs access to Docker.

Add Jenkins to the Docker group:

```bash
sudo usermod -aG docker jenkins
```

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

Check group membership:

```bash
id jenkins
```

The output should include the `docker` group.

Check Docker access as Jenkins:

```bash
sudo -u jenkins docker version
```

The Docker client and server information should be displayed.

**Security warning:** Membership in the Docker group effectively grants root-level control over the host. This is a significant privilege. For production, the company should approve this access model or use a dedicated, tightly controlled deployment agent and an appropriately restricted deployment architecture. Do not expose the Docker socket over an unauthenticated network connection.

## 15. Step 7 — Configure the Jenkins Deployment Agent

The Jenkinsfile contains:

```groovy
agent {
    label 'deployment-agent'
}
```

This means Jenkins must have an available agent with the exact label:

```text
deployment-agent
```

For the single-server installation in this guide, the built-in Jenkins node can execute the pipeline.

### Configure the node

1. Open Jenkins.
2. Navigate to **Manage Jenkins → Nodes**.
3. Select the built-in node, commonly named `Built-In Node`.
4. Select **Configure**.
5. Find the node labels field.
6. Add:

```text
deployment-agent
```

7. Save the configuration.

Ensure that the node has at least one available executor.

The Jenkins pipeline should now be able to select the node using the label specified in the Jenkinsfile.

**Production recommendation:** A dedicated deployment agent is preferable to running deployment workloads on the Jenkins controller. If a separate agent is used, install Java, Git and Docker CLI on that agent, configure its connection to Jenkins, and assign the `deployment-agent` label to that agent instead.

## 16. Step 8 — Create the Deployment Directory

The Jenkinsfile uses this directory:

```text
/var/jenkins_home/deployment-files/
```

Create it:

```bash
sudo mkdir -p /var/jenkins_home/deployment-files/host

sudo mkdir -p /var/jenkins_home/deployment-files/container
```

Give the Jenkins service account ownership:

```bash
sudo chown -R jenkins:jenkins /var/jenkins_home/deployment-files
```

Set appropriate permissions:

```bash
sudo chmod -R 750 /var/jenkins_home/deployment-files
```

The directory should now be writable by Jenkins.

**Important:** The directory must exist on the Docker daemon host as well as in the deployment agent's filesystem. This is necessary because Docker bind mounts resolve source paths on the Docker daemon host.

The instructions in this guide assume that both are the same Ubuntu server.

## 17. Step 9 — Create the Docker Network

The Jenkinsfile uses this Docker network:

```text
local-release_release-network
```

Create the network:

```bash
sudo docker network create local-release_release-network
```

Verify:

```bash
sudo docker network ls
```

The network should appear in the list.

This network allows the application and reverse proxy containers to communicate using their Docker container names.

The network must exist before the pipeline attempts deployment.

## 18. Step 10 — Check Port Availability

The Jenkinsfile publishes the reverse proxy using:

```text
8081:80
```

This means:

- Port 8081 is exposed on the Ubuntu host.
- Port 80 is used inside the Nginx proxy container.

Check whether port 8081 is already in use:

```bash
sudo ss -tulpn | grep ':8081'
```

If the port is occupied, the team must change the port mapping in the Jenkinsfile and ensure the host firewall and network policy allow the intended traffic.

Do not expose deployment or administration ports publicly unless explicitly required and approved.

## 19. Step 11 — Configure the Jenkins Pipeline Job

Once Jenkins and Docker are ready, configure the release pipeline.

### 19.1 Create a new job

1. Open Jenkins.
2. Select **New Item**.
3. Enter a name, for example:

```text
nginx-release-pipeline
```

4. Select **Pipeline**.
5. Click OK.

### 19.2 Configure Pipeline from SCM

Under the Pipeline section:

1. Select **Pipeline script from SCM**.
2. Select **Git**.
3. Enter the repository URL:

```text
https://github.com/Adhish2005/jenkins-ngnix-release.git
```

4. Set the branch specification:

```text
*/main
```

5. Set the script path:

```text
Jenkinsfile
```

6. Save the job.

If the repository is private, configure a Jenkins credential and select it in the Git configuration.

### 19.3 Configure job parameters

The Jenkinsfile defines its own parameters:

| Parameter | Default |
|---|---|
| DOCKER_IMAGE | nginx:alpine |
| GIT_REPO | Repository URL |
| GIT_BRANCH | main |
| FILE_MAPPINGS | Two Nginx configuration mappings |

The expected file mappings are:

```text
nginx/host/default.conf|/var/jenkins_home/deployment-files/host/default.conf

nginx/container/default.conf|/var/jenkins_home/deployment-files/container/default.conf
```

Use the exact `nginx` spelling in the source paths.

The Jenkinsfile already declares the parameters. Avoid creating conflicting duplicate parameter definitions in the job configuration.

## 20. Step 12 — Verify the Deployment Image

The default image is:

```text
nginx:alpine
```

This image is used for the proof of concept.

The application container deployment stage mounts the application Nginx configuration into:

```text
/etc/nginx/conf.d/default.conf
```

Therefore, the selected application image must be compatible with this configuration path and must run Nginx.

Before using a real company image, verify:

- It contains Nginx.
- It supports the expected configuration directory.
- It listens on port 80, or the upstream configuration is changed accordingly.
- The document root and application content are correct.
- Its startup command is compatible with the deployment procedure.

If the company application uses a different runtime, such as Node.js, Java or another web server, the application deployment stage and Nginx configuration must be adapted.

## 21. Step 13 — Run the First Manual Deployment

Before configuring automatic GitHub triggers, run the pipeline manually.

1. Open the Jenkins release job.
2. Select **Build with Parameters**.
3. Confirm the Docker image.
4. Confirm the repository URL.
5. Select `main` as the Git branch.
6. Confirm both file mappings.
7. Start the build.

Open the build's **Console Output**.

The pipeline should execute each stage in order.

A successful execution should show:

- Parameters validated.
- Docker image pulled.
- Repository checked out.
- Configuration files validated.
- Configuration files copied.
- Nginx syntax checks passed.
- Application container deployed.
- Reverse proxy container deployed.
- HTTP verification passed.

## 22. Step 14 — Verify Docker Deployment

On the Ubuntu server, inspect running containers:

```bash
sudo docker ps
```

The following container names should be present:

```text
app
release-nginx
```

Inspect the Docker network:

```bash
sudo docker network inspect local-release_release-network
```

Both containers should be attached to the network.

Check the application container logs:

```bash
sudo docker logs app
```

Check the reverse proxy logs:

```bash
sudo docker logs release-nginx
```

Inspect the loaded reverse proxy configuration:

```bash
sudo docker exec release-nginx nginx -T
```

## 23. Step 15 — Test HTTP Connectivity

The reverse proxy is currently exposed on port 8081.

Run:

```bash
curl -i http://localhost:8081/
```

A successful HTTP response indicates that the proxy is responding.

For an additional test, inspect the response from inside the proxy container:

```bash
sudo docker exec release-nginx wget -qO- http://127.0.0.1/
```

The current test image may return the default Nginx welcome page.

For a real application, replace this basic test with an application-specific health endpoint and verify the expected response content.

---

# PART 4 — AUTOMATIC GITHUB DEPLOYMENT

## 24. Webhook Integration

Automatic deployment is not required for the initial manual installation.

Once the manual pipeline is working, GitHub webhook integration can be configured.

The intended workflow is:

1. A developer pushes changes to GitHub.
2. GitHub sends a push notification to Jenkins.
3. Jenkins receives the notification.
4. The configured release job starts.
5. The pipeline retrieves the relevant configuration files.
6. Deployment is executed.

### Jenkins configuration

Open the Jenkins job:

**Configure → Build Triggers**

Enable:

`GitHub hook trigger for GITScm polling`

### GitHub configuration

Open the repository:

**Settings → Webhooks → Add webhook**

The payload URL should be:

```text
https://JENKINS-PUBLIC-URL/github-webhook/
```

Set the content type to:

```text
application/json
```

Select push events.

The Jenkins endpoint must be reachable from GitHub. A private internal Jenkins server can instead use an approved company network integration or other supported event delivery mechanism.

### Branch selection consideration

The Jenkinsfile uses a separate `GIT_BRANCH` parameter to select the configuration branch.

A webhook event does not automatically guarantee that this parameter will be set to the branch that triggered the event.

The company should decide whether:

- The webhook job always deploys `main`.
- Separate jobs are used for development and production.
- The pipeline is modified to use the webhook's actual branch.

Automatic production deployment should also follow the company's approval policy.

---

# PART 5 — PRODUCTION READINESS AND HANDOVER NOTES

## 25. Important Changes Required Before Production

The current pipeline demonstrates the deployment process, but it requires additional safeguards before production use.

### A. Rollback

The current pipeline removes the existing application container before starting the replacement.

If the replacement fails, the previous working container may no longer be available.

A rollback mechanism should be implemented before production deployment.

### B. Deployment downtime

The current pipeline replaces containers rather than performing a staged deployment.

This can cause temporary service interruption.

A blue-green or other controlled deployment strategy should be considered if downtime is unacceptable.

### C. Health checks

The current pipeline checks container state and performs a basic HTTP request.

A production pipeline should use application-specific health checks and verify the expected response.

### D. Docker image versioning

Use explicit image versions or immutable image digests.

Avoid depending on mutable tags such as `latest` for controlled releases.

### E. Secrets and permissions

- Use Jenkins Credentials for private repository access.
- Use dedicated deployment identities.
- Restrict Docker access.
- Never store passwords, access tokens or agent secrets in the Jenkinsfile.
- Rotate any credentials that may have been exposed during development.

### F. Deployment paths and network

The current Jenkinsfile contains fixed paths:

```text
/var/jenkins_home/deployment-files/
```

It also uses a fixed Docker network:

```text
local-release_release-network
```

And a fixed published port:

```text
8081:80
```

These must be reviewed against the company's infrastructure before deployment.

### G. Application compatibility

The application image must be checked to ensure it supports the Nginx configuration mount.

The default `nginx:alpine` image is suitable for demonstrating the current reverse proxy arrangement, but it should not be assumed to represent the company's actual application image.

## 26. Final Handover Checklist

### Infrastructure

- [ ] Ubuntu Server prepared.
- [ ] Docker Engine installed and running.
- [ ] Java installed.
- [ ] Jenkins installed and configured.
- [ ] Jenkins deployment agent available.
- [ ] Docker permissions configured.
- [ ] Deployment directory created.
- [ ] Docker network created.
- [ ] Required ports checked.

### Jenkins

- [ ] Required plugins installed.
- [ ] Deployment agent labelled `deployment-agent`.
- [ ] GitHub repository configured.
- [ ] Jenkinsfile retrieved from `main`.
- [ ] Parameters verified.
- [ ] File mappings verified.
- [ ] First manual build completed.

### Deployment

- [ ] Application image verified.
- [ ] Nginx configuration syntax validated.
- [ ] Application container running.
- [ ] Reverse proxy container running.
- [ ] Both containers connected to the expected network.
- [ ] HTTP connectivity tested.
- [ ] Application-specific health check implemented.

### Production integration

- [ ] GitHub webhook configured, if required.
- [ ] Branch deployment policy defined.
- [ ] HTTPS and access control configured.
- [ ] Rollback mechanism implemented.
- [ ] Logging and monitoring configured.
- [ ] Production approval obtained.

---

# 27. Conclusion

The project provides a Jenkins-based deployment automation workflow that integrates GitHub, Docker and Nginx.

The Jenkins pipeline retrieves configuration files, validates them, pulls the selected Docker image, deploys the application and reverse proxy containers, and performs a basic HTTP connectivity check.

The repository and this handover document provide the implementation files and the instructions required to configure the solution on an Ubuntu Server.

The receiving team should first reproduce the manual deployment on a non-production environment. Once the deployment is verified, the pipeline can be adapted to the company's application image, infrastructure, access controls and release policies.

**Current status:** Core deployment automation demonstrated in a proof of concept. Company-server installation, application-specific integration, automatic triggers and production safeguards remain to be completed.
