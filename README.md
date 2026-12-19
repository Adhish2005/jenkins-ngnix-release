# Jenkins Staging Server Deployment Guide

**Document type:** Technical setup and handover guide  
**Platform:** Ubuntu Linux VPS  
**Deployment model:** Jenkins controller and deployment environment on the same VPS  
**Purpose:** Reusable deployment automation for multiple staging projects

---

# 1. Introduction

## 1.1 Objective

This guide explains how to install and configure Jenkins on a Linux staging VPS so that it can automate deployments of multiple websites and applications hosted on that server.

The setup is designed to support different application types without being tied to a particular website.

For example, a website such as `nitindubeymusic.softwarebanwao.com` may be one of the projects deployed through Jenkins. It is not the only intended project, and its application technology is not assumed.

The overall objective is to establish:

- A Jenkins installation on the staging VPS.
- Dedicated Linux users and controlled deployment permissions.
- Docker support for projects that require containers.
- A reusable Jenkins Pipeline defined through a Jenkinsfile.
- Git repository and branch selection.
- Project-specific deployment configurations.
- Deployment verification and rollback.
- A structure that prevents one project's deployment from affecting other hosted projects.

## 1.2 Important assumptions

This guide uses the following baseline:

| Component | Assumption |
|---|---|
| Operating system | Ubuntu Server 22.04 or 24.04 LTS |
| Jenkins | Jenkins LTS |
| Java | OpenJDK 21 |
| Jenkins location | Installed directly on the staging VPS |
| Deployment location | Same VPS |
| Source control | GitHub or another Git provider |
| Container runtime | Docker Engine, installed if required |
| Web server | Existing Nginx or another server, if already configured |
| Application type | Determined separately for each project |

**Important:** These are proposed deployment requirements, not confirmation of the staging server's existing configuration. Inspect the VPS before installing or changing anything.

---

# 2. Understand the architecture

The proposed deployment workflow is:

1. A developer pushes changes to a Git repository.
2. Jenkins receives a manual build request or an approved webhook event.
3. Jenkins checks out the selected repository and branch.
4. The Jenkinsfile validates the deployment parameters.
5. Jenkins identifies the deployment configuration for the selected project.
6. Jenkins prepares a new release.
7. The project-specific deployment procedure executes.
8. Jenkins verifies that the application is running.
9. If deployment fails, the previous release can be restored.

## 2.1 Architecture diagram

```text
                  Developer
                      |
                      | Git push
                      v
                 Git Repository
                      |
                      | Webhook / Manual Build
                      v
             +--------------------+
             |   Jenkins on VPS   |
             |                    |
             | Jenkinsfile        |
             | Parameter checks   |
             | Git checkout       |
             | Deployment stages  |
             +--------------------+
                      |
                      | Restricted deployment operation
                      v
             +--------------------+
             | Project Registry   |
             |                    |
             | Project A config   |
             | Project B config   |
             | Deployment scripts |
             +--------------------+
                      |
             +--------+---------+
             |                  |
             v                  v
       Project A            Project B
       Releases             Releases
       Service              Service
       Health check         Health check
             |                  |
             +--------+---------+
                      |
                      v
             Existing Web Server
             / Reverse Proxy
                      |
                      v
              Staging Websites
```

## 2.2 Core components

| Component | Responsibility |
|---|---|
| Jenkins | Coordinates the deployment process. |
| Jenkinsfile | Defines the pipeline stages and deployment workflow. |
| Git | Stores application code and pipeline definitions. |
| Docker | Runs containerized applications, where required. |
| Deployment scripts | Perform controlled project-specific operations. |
| Nginx | Handles HTTP/HTTPS traffic and reverse proxying, where used. |
| Project registry | Defines which projects Jenkins is permitted to deploy and how. |

The central design principle is project isolation: a deployment targeting Project A must not stop, overwrite, or restart Project B.

---

# 3. Prepare the staging VPS

Before installing Jenkins, establish what is already running on the server.

Do not immediately install Docker, replace Nginx configurations, or restart services. The VPS may already host live staging applications.

## 3.1 Connect to the server

From Windows PowerShell:

```powershell
ssh username@SERVER_IP
```

Replace `username` and `SERVER_IP` with the server administrator's supplied details.

Once connected, you are working in the Ubuntu terminal.

## 3.2 Check the operating system

```bash
cat /etc/os-release
uname -a
```

Check available disk space:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check CPU resources:

```bash
nproc
```

Jenkins' Linux installation documentation lists 4 GB or more RAM and 50 GB or more disk as general starting recommendations. Actual requirements depend on the number of jobs, builds, applications and Docker images.

## 3.3 Inspect existing services

Check active listening ports:

```bash
sudo ss -tulpn
```

Check existing processes:

```bash
ps auxww | grep -E 'nginx|apache2|httpd|node|php-fpm|docker' | grep -v grep
```

If Nginx is installed:

```bash
sudo systemctl status nginx
```

Inspect enabled website configurations:

```bash
ls -l /etc/nginx/sites-enabled/
```

Inspect the complete Nginx configuration:

```bash
sudo nginx -T
```

The last command may reveal credentials or other sensitive configuration values. Do not share its complete output publicly.

If Docker is already installed:

```bash
sudo docker ps -a
```

**Checkpoint:** Document the current services, occupied ports, existing website directories and Docker containers before proceeding.

---

# 4. Update the operating system

Update the package list:

```bash
sudo apt update
```

Install available updates:

```bash
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y curl wget git ca-certificates gnupg fontconfig
```

Check Git:

```bash
git --version
```

These utilities will be used during Jenkins installation and repository checkout.

---

# 5. Install Java 21

Jenkins requires a supported Java runtime.

Install OpenJDK 21:

```bash
sudo apt install -y openjdk-21-jre
```

Verify the installation:

```bash
java -version
```

Expected output should identify Java 21.

Java is the runtime environment in which Jenkins itself executes. It is not necessarily the programming language used by the websites Jenkins deploys.

---

# 6. Install Jenkins LTS

The Long-Term Support release is recommended for this staging setup.

## 6.1 Add the official Jenkins signing key

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

## 6.2 Add the Jenkins package repository

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

## 6.3 Install Jenkins

```bash
sudo apt update
sudo apt install -y jenkins
```

The package installation creates a Linux service account named `jenkins` and configures Jenkins as a system service.

## 6.4 Start Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Check the service:

```bash
sudo systemctl status jenkins
```

Jenkins normally listens on port 8080.

Check whether that port is occupied:

```bash
sudo ss -tulpn | grep 8080
```

If another service already uses port 8080, resolve the conflict before proceeding. Do not blindly change the port or stop the existing service.

## 6.5 Retrieve the initial administrator password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins through the approved management route.

For an initial local test, this may be:

```text
http://SERVER_IP:8080
```

Do not expose port 8080 publicly as the permanent management interface. Restrict access using a VPN, private network or IP allowlist, and use HTTPS through an approved reverse proxy.

## 6.6 Complete initial setup

In the Jenkins web interface:

1. Enter the initial administrator password.
2. Select **Install suggested plugins**.
3. Create the first administrator account.
4. Set the Jenkins URL appropriately.
5. Sign in with the new administrator account.

Recommended plugins include:

- Pipeline
- Git
- Credentials Binding
- Pipeline Stage View
- GitHub integration, if GitHub is used

Plugin availability can vary by Jenkins release. Install only the plugins required by the deployment workflow.

---

# 7. Configure Jenkins security and execution

Jenkins must be able to execute deployment jobs, but it should not receive unrestricted access to the VPS.

## 7.1 Understand the Jenkins Linux account

Check the account:

```bash
id jenkins
```

Check the Jenkins service configuration:

```bash
systemctl cat jenkins
```

The standard package installation runs Jenkins under the `jenkins` Linux account.

Do not run Jenkins as root.

## 7.2 Avoid unrestricted Docker access

Docker management can effectively provide root-level control over the host.

Adding Jenkins to the `docker` group is therefore not a harmless permission change.

Avoid doing this without an explicit security decision:

```bash
sudo usermod -aG docker jenkins
```

Instead, use a restricted deployment interface. Jenkins should be permitted to execute approved deployment scripts rather than arbitrary administrative commands.

The deployment scripts should be:

- Owned by root.
- Not writable by Jenkins.
- Restricted to approved project identifiers.
- Validated against an administrator-maintained project registry.
- Unable to execute arbitrary user-supplied shell commands.

## 7.3 Create a deployment account

Create a dedicated account for deployment operations:

```bash
sudo adduser --disabled-password --gecos "" deploy-runner
```

This account will be used as the controlled deployment identity.

It should not receive unrestricted sudo access or membership in the Docker group.

The root-owned deployment interface described later will perform only approved operations.

---

# 8. Install Docker Engine

Docker is required for projects deployed as containers. It is not mandatory for static websites or applications hosted directly on the operating system.

If Docker is already installed and working, inspect the existing installation before changing it.

## 8.1 Add the official Docker repository

Install prerequisites:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

Create the keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official signing key:

```bash
sudo curl -fsSL \
https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

Set permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the repository:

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

Update package information:

```bash
sudo apt update
```

## 8.2 Install Docker

```bash
sudo apt install -y \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```

## 8.3 Start Docker

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify:

```bash
sudo systemctl status docker
sudo docker run hello-world
```

Verify Docker Compose:

```bash
sudo docker compose version
```

**Important firewall consideration:** Docker-published container ports can bypass some UFW firewall rules. Before publishing ports, review Docker's firewall guidance and the server's actual firewall configuration. Prefer binding application containers to localhost when they are accessed through a reverse proxy.

---

# 9. Establish the deployment directory structure

Keep the deployment system separate from Jenkins' own working directory.

The Jenkins package normally uses `/var/lib/jenkins` as its home directory. Your local proof of concept used `/var/jenkins_home`, which must not be assumed to exist on this VPS.

Create the proposed directory structure:

```bash
sudo mkdir -p /srv/jenkins-deployments/projects
sudo mkdir -p /srv/jenkins-deployments/scripts

sudo mkdir -p /srv/deployments
sudo mkdir -p /srv/deployment-backups
```

Example structure:

```text
/srv/
│
├── jenkins-deployments/
│   ├── projects/
│   │   ├── project-a/
│   │   │   └── deployment-config/
│   │   └── project-b/
│   │       └── deployment-config/
│   │
│   └── scripts/
│       └── deploy-project
│
├── deployments/
│   ├── project-a/
│   │   ├── releases/
│   │   └── shared/
│   │
│   └── project-b/
│       ├── releases/
│       └── shared/
│
└── deployment-backups/
```

Each project should have:

- Its own deployment directory.
- Its own configuration.
- Its own service or container identity.
- Its own health-check procedure.
- Its own rollback procedure.

Do not make the whole `/srv` directory writable by Jenkins.

## 9.1 Project registry

The project registry is an administrator-controlled list of permitted deployments.

For example:

```text
project-a:
  deployment_type: static
  deployment_root: /srv/deployments/project-a
  health_check: project-a-health-check

project-b:
  deployment_type: docker-compose
  deployment_root: /srv/deployments/project-b
  health_check: project-b-health-check
```

This is illustrative configuration, not a ready-to-run file format.

The actual registry format and parser must be agreed upon when the deployment scripts are implemented.

Jenkins must not be allowed to choose arbitrary deployment directories or overwrite arbitrary server files.

---

# 10. Configure restricted deployment permissions

A secure deployment model separates Jenkins pipeline execution from privileged server operations.

The intended flow is:

```text
Jenkins
   |
   | Approved project name and release reference
   v
Restricted deployment command
   |
   | Validates project against registry
   v
Project-specific deployment procedure
   |
   v
Application service or container
```

## 10.1 Deployment script requirements

The deployment script should be owned by root and stored in:

```text
/usr/local/sbin/deploy-project
```

It should:

1. Accept only approved project identifiers.
2. Reject unknown projects.
3. Load the project's approved deployment configuration.
4. Validate the requested release.
5. Deploy only within the project's permitted directory.
6. Restart only that project's service or container.
7. Perform a health check.
8. Restore the previous release if the deployment fails.

The script must not accept an arbitrary shell command or arbitrary destination path from Jenkins.

## 10.2 Set ownership

After creating the script and reviewing it:

```bash
sudo chown root:root /usr/local/sbin/deploy-project
sudo chmod 750 /usr/local/sbin/deploy-project
```

The actual script implementation is deliberately project-registry-dependent. It should not be copied from a generic example and enabled without testing.

## 10.3 Configure sudoers narrowly

Use:

```bash
sudo visudo -f /etc/sudoers.d/jenkins-deployment
```

An illustrative rule for a fixed deployment entry point is:

```text
jenkins ALL=(root) NOPASSWD: /usr/local/sbin/deploy-project
```

This is only safe if the script itself performs strict project and argument validation. Do not expose an unrestricted shell or a general-purpose command runner through sudo.

Validate the sudoers configuration:

```bash
sudo visudo -c
```

A stricter implementation can use a dedicated wrapper and fixed argument format. The exact rule must match the final script and its accepted arguments.

---

# 11. Configure the Jenkins deployment job

The Jenkins job will retrieve its pipeline definition from source control.

This keeps the Jenkinsfile version-controlled and makes pipeline changes auditable.

## 11.1 Prepare the Git repository

Your existing proof-of-concept repository is:

```text
https://github.com/Adhish2005/jenkins-ngnix-release.git
```

The repository contains the Jenkinsfile and Nginx configuration files used in the local demonstration.

The company may either:

- Reuse this repository after adapting it for the staging environment; or
- Create a dedicated deployment repository containing the reusable pipeline and project deployment definitions.

The second option can be cleaner when multiple application repositories are being deployed through one shared Jenkins installation.

## 11.2 Add Git credentials

If a repository is private:

1. Open Jenkins.
2. Navigate to **Manage Jenkins**.
3. Open **Credentials**.
4. Select the appropriate credentials store and domain.
5. Add a credential for the Git provider.
6. Use a suitable personal access token or SSH deploy key.
7. Give the credential a clear ID, such as `staging-git-credentials`.

Use the credential ID in the job configuration. Do not hardcode tokens or passwords inside the Jenkinsfile.

Use separate credentials for separate responsibilities where appropriate.

## 11.3 Create a Pipeline job

1. Open the Jenkins dashboard.
2. Select **New Item**.
3. Enter a name, for example:

```text
Staging-Deployment
```

4. Select **Pipeline**.
5. Click **OK**.
6. Scroll to the Pipeline section.
7. Select **Pipeline script from SCM**.
8. Set SCM to **Git**.
9. Enter the repository URL.
10. Select the appropriate credentials.
11. Specify the branch containing the Jenkinsfile.
12. Set the Script Path to:

```text
Jenkinsfile
```

13. Save the job.

The Jenkinsfile should be located at the root of the selected repository unless the Script Path specifies another location.

---

# 12. Jenkinsfile: understanding the existing implementation

The Jenkinsfile is the central part of the automation.

It defines the sequence of actions Jenkins performs when a build is started.

Your local proof of concept already established the main pipeline workflow. The staging implementation should retain that structure while making deployment operations project-specific.

## 12.1 Existing parameters

Your local pipeline used the following parameters:

| Parameter | Purpose |
|---|---|
| `DOCKER_IMAGE` | Specifies the Docker image to deploy. |
| `GIT_REPO` | Specifies the application repository. |
| `GIT_BRANCH` | Selects the Git branch. |
| `FILE_MAPPINGS` | Defines repository source paths and host destination paths. |

The file mapping format used in the proof of concept was:

```text
source/path/in/repository|destination/path/on/host
```

For example:

```text
nginx/host/default.conf|/var/jenkins_home/deployment-files/host/default.conf
nginx/container/default.conf|/var/jenkins_home/deployment-files/container/default.conf
```

These paths are examples from the local Docker setup. They must be replaced with approved staging paths.

## 12.2 Recommended staging parameters

For a reusable multi-project pipeline, introduce a project selector and deployment method.

| Parameter | Description |
|---|---|
| `PROJECT_NAME` | Selects a registered project. |
| `GIT_REPO` | Repository containing the application. |
| `GIT_BRANCH` | Branch to deploy. |
| `DEPLOYMENT_TYPE` | Application deployment method. |
| `DOCKER_IMAGE` | Docker image, where applicable. |
| `FILE_MAPPINGS` | Approved file mappings, where applicable. |

The `PROJECT_NAME` parameter should offer only projects registered by an administrator.

The `DEPLOYMENT_TYPE` parameter should not be the only source of deployment authority. The project registry must also confirm the approved deployment method.

A user must not be able to turn a static website deployment into an unrestricted Docker or host-level deployment by changing a parameter.

## 12.3 Existing pipeline stages

The local Jenkinsfile included the following major stages.

| Stage | Purpose |
|---|---|
| Validate Parameters | Checks supplied values. |
| Pull Docker Image | Downloads the required Docker image. |
| Checkout Repository | Retrieves the selected Git branch. |
| Validate File Mappings | Checks source and destination mappings. |
| Copy Configuration Files | Copies approved configuration files. |
| Validate Nginx Configurations | Checks the Nginx configuration syntax. |
| Verify Copied Files | Confirms expected files exist. |
| Deploy Application Container | Starts the application container. |
| Deploy Host Nginx Proxy | Starts the reverse proxy container. |
| Verify Nginx Deployment | Checks whether the proxy responds. |

These stages were appropriate for the local Nginx-based demonstration.

For the reusable staging pipeline, they should be adapted as follows:

| Existing stage | Staging implementation |
|---|---|
| Validate Parameters | Retain and strengthen validation. |
| Pull Docker Image | Run only for Docker-based projects. |
| Checkout Repository | Retain. |
| Validate File Mappings | Retain with strict destination allowlists. |
| Copy Configuration Files | Retain where the project requires it. |
| Validate Nginx Configurations | Run only when Nginx configuration is part of the project deployment. |
| Verify Copied Files | Retain. |
| Deploy Application Container | Replace with a project-specific deployment operation. |
| Deploy Host Nginx Proxy | Avoid replacing the shared reverse proxy; update only approved project-specific configuration if required. |
| Verify Nginx Deployment | Replace or extend with application-specific health checks. |

Additional stages should include release preparation, backup, deployment and rollback.

## 12.4 Recommended final pipeline flow

```text
Start Build
    |
    v
Validate Parameters
    |
    v
Load Project Configuration
    |
    v
Checkout Repository
    |
    v
Validate Source Files and Mappings
    |
    v
Prepare New Release
    |
    v
Run Project-Specific Deployment
    |
    v
Verify Application Health
    |
    +---- Success ----> Mark Build Successful
    |
    +---- Failure ----> Restore Previous Release
                         |
                         v
                    Mark Build Failed
```

## 12.5 Important changes from the local proof of concept

The following assumptions in the local Jenkinsfile must not be carried over unchanged:

| Local assumption | Required staging change |
|---|---|
| `/var/jenkins_home` | Use the actual approved staging paths. The Jenkins package normally uses `/var/lib/jenkins` for its home. |
| `local-release_release-network` | Use a project-specific network or an existing approved network. |
| Container name `app` | Use a project-specific container or service name. |
| Container name `release-nginx` | Do not use a generic shared proxy container. |
| Port `8081:80` | Use the project's approved network and port allocation. |
| Generic configuration destination | Restrict destinations to the selected project's allowlist. |
| Remove old containers before starting new ones | Use controlled replacement, health checks and rollback. |

**Critical warning:** The local proof-of-concept pipeline removes existing `app` and `release-nginx` containers before starting replacements. That is acceptable only within its isolated test environment. On a shared VPS, those names or ports may belong to other projects. Reusing the logic unchanged could interrupt unrelated websites.

---

# 13. Recommended Jenkinsfile design for staging

The final pipeline should act as an orchestrator.

It should validate and prepare the deployment, then invoke the restricted deployment interface.

A simplified conceptual Jenkinsfile structure is shown below. It is an architectural template, not a complete production-ready Jenkinsfile.

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'PROJECT_NAME',
            choices: ['project-a', 'project-b'],
            description: 'Registered staging project'
        )

        string(
            name: 'GIT_REPO',
            defaultValue: '',
            description: 'Application Git repository'
        )

        choice(
            name: 'GIT_BRANCH',
            choices: ['development', 'production'],
            description: 'Branch to deploy'
        )
    }

    stages {
        stage('Validate Parameters') {
            steps {
                echo 'Validating deployment request'
            }
        }

        stage('Load Project Configuration') {
            steps {
                echo 'Loading approved project configuration'
            }
        }

        stage('Checkout Repository') {
            steps {
                echo 'Checking out selected application branch'
            }
        }

        stage('Validate Deployment Files') {
            steps {
                echo 'Checking required files and paths'
            }
        }

        stage('Prepare Release') {
            steps {
                echo 'Preparing isolated release directory'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Calling restricted project deployment procedure'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking application health'
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully'
        }

        failure {
            echo 'Deployment failed; rollback procedure required'
        }
    }
}
```

This example demonstrates the structure only. The `echo` statements do not deploy anything.

The production implementation must include the actual Git checkout, credentials, project registry lookup, file validation, restricted deployment command, health checks and rollback behaviour.

## 13.1 Recommended execution responsibilities

Jenkins should:

- Receive the deployment request.
- Validate parameters.
- Check out the application code.
- Verify that the selected project is registered.
- Prepare the release input.
- Invoke the approved deployment command.
- Record the outcome.

The deployment script should:

- Validate the project identifier again.
- Read the trusted project configuration.
- Control filesystem permissions.
- Deploy the application.
- Restart only the appropriate service or container.
- Perform the rollback if required.

This division makes the Jenkinsfile reusable while keeping privileged operations under server-side control.

---

# 14. Support multiple application types

The pipeline framework should support several deployment methods.

The actual method is selected from the administrator-maintained project configuration.

## 14.1 Static websites

Typical workflow:

1. Check out the repository.
2. Verify the required website files.
3. Copy the files into a new release directory.
4. Verify file permissions.
5. Switch the active release using a controlled mechanism.
6. Check the website's HTTP response.

The application may be served directly by Nginx or another existing web server.

Docker is not required for this deployment type.

## 14.2 Node.js applications

Typical workflow:

1. Check out the repository.
2. Install dependencies using the project's approved lockfile.
3. Run the production build, if required.
4. Prepare the release.
5. Update the project's application service.
6. Restart only that project's process.
7. Perform a health check.

The application may use systemd, a process manager or Docker. The actual existing architecture must determine the deployment method.

## 14.3 PHP applications

Typical workflow:

1. Check out the repository.
2. Install required dependencies if the application requires them.
3. Prepare the new release.
4. Apply the project's deployment configuration.
5. Run required cache or migration operations according to the application's release procedure.
6. Reload or restart only the relevant service if required.
7. Verify the application.

Database migrations require special care. They should not be executed automatically without an agreed migration and rollback strategy.

## 14.4 Docker applications

Typical workflow:

1. Check out the repository or retrieve the approved image.
2. Validate the Docker Compose configuration.
3. Pull or build the image.
4. Prepare project-specific environment configuration.
5. Deploy the project using its approved Compose configuration.
6. Check container health.
7. Confirm the application responds.

Each Docker application must have unique container names, networks, volumes and port assignments where applicable.

Never use a generic container name such as `app` for every project.

---

# 15. Configure project onboarding

Before a new project can be deployed, an administrator should register it.

A project onboarding checklist should include:

1. Assign a unique project identifier.
2. Record its Git repository.
3. Define the permitted branches.
4. Identify the application type.
5. Identify its deployment directory.
6. Identify the service or container that belongs to it.
7. Define its configuration requirements.
8. Define its health-check method.
9. Define its rollback procedure.
10. Approve the required deployment permissions.

Example:

| Setting | Example |
|---|---|
| Project ID | `project-a` |
| Repository | `https://github.com/company/project-a.git` |
| Branch | `development` |
| Deployment type | `docker-compose` |
| Deployment root | `/srv/deployments/project-a` |
| Service identity | `project-a-web` |
| Health check | Approved project health endpoint |

This is an example registration record, not an existing project configuration.

A new project should not be deployable until its registration and permissions have been reviewed.

---

# 16. Configure GitHub webhook integration

A webhook can automatically trigger Jenkins when a repository receives a push.

This is optional. Manual deployment should work before webhook automation is introduced.

## 16.1 Requirements

- Jenkins must be reachable by the Git provider through an approved HTTPS route.
- The webhook endpoint must be protected.
- The appropriate Jenkins integration must be installed.
- The job must be configured to respond to the intended event.
- The deployment branch must be explicitly controlled.

Do not expose Jenkins' port 8080 directly to the public internet just to enable webhooks.

## 16.2 Jenkins configuration

For a GitHub-integrated Jenkins job:

1. Open the job configuration.
2. Locate **Build Triggers**.
3. Enable the appropriate GitHub hook trigger.
4. Save the configuration.

The GitHub integration commonly uses the endpoint:

```text
https://JENKINS_DOMAIN/github-webhook/
```

The actual URL depends on the approved Jenkins domain and reverse proxy configuration.

## 16.3 GitHub configuration

1. Open the repository on GitHub.
2. Navigate to **Settings**.
3. Select **Webhooks**.
4. Add a webhook.
5. Enter the approved Jenkins webhook URL.
6. Select the appropriate content type.
7. Select the intended push event.
8. Save and test delivery.

The exact trigger configuration must match the installed integration and the job type.

**Branch caution:** A webhook event does not automatically make a normal Jenkins string or choice parameter select the pushed branch. The final pipeline must deliberately determine and validate the branch or commit to deploy. Never assume that a push to one branch will automatically deploy that branch just because the job has a `GIT_BRANCH` parameter.

---

# 17. Test the deployment system

Do not begin by deploying an existing website.

Create a separate test project and use it to verify the complete deployment process.

## 17.1 Initial Jenkins test

Run a job that performs only:

- Parameter validation.
- Git checkout.
- File inspection.
- Project registry validation.

Confirm that the job completes without changing any hosted service.

## 17.2 Test deployment isolation

Register a test project.

Deploy it and confirm:

- Its release directory is created.
- Its deployment files are correct.
- Its service or container starts.
- Its health check passes.
- Existing projects remain available.

## 17.3 Test failure handling

Introduce a controlled failure in the test environment.

Confirm:

- Jenkins marks the build as failed.
- The error is visible in the build console.
- The previous release remains available.
- Rollback restores the previous working version.
- Other projects remain unaffected.

## 17.4 Test repeated deployment

Deploy the same test project again.

Confirm that repeated builds do not create conflicting container names, overwrite unrelated directories or cause unexpected service restarts.

---

# 18. Monitoring and troubleshooting

## 18.1 Jenkins service status

```bash
sudo systemctl status jenkins
```

## 18.2 Jenkins logs

```bash
sudo journalctl -u jenkins -f
```

Use this to follow Jenkins service logs while troubleshooting.

## 18.3 Docker status

```bash
sudo systemctl status docker
sudo docker ps -a
```

## 18.4 Container logs

```bash
sudo docker logs CONTAINER_NAME
```

Replace `CONTAINER_NAME` with the actual project container.

## 18.5 Nginx validation

```bash
sudo nginx -t
```

If valid, Nginx should report that the configuration test succeeded.

Inspect the active configuration:

```bash
sudo nginx -T
```

Do not change or reload the shared reverse proxy as part of a project deployment unless that project's approved procedure requires it.

## 18.6 Common issues

| Issue | What to inspect |
|---|---|
| Jenkins fails to start | Java version, port conflict and system logs. |
| Git checkout fails | Repository URL, branch and credentials. |
| Permission denied | Directory ownership and restricted deployment permissions. |
| Docker command fails | Docker service, deployment wrapper and Docker permissions. |
| Nginx configuration fails | Configuration syntax and conflicting server definitions. |
| Application unavailable | Application logs, port bindings and health checks. |
| Wrong branch deployed | Webhook event handling and branch validation. |
| Another website becomes unavailable | Container names, port conflicts, shared directories and shared service restarts. |

---

# 19. Backup and rollback strategy

A successful deployment system must have a recovery strategy.

Before activating a new release:

1. Identify the currently active release.
2. Preserve its files and configuration.
3. Prepare the new release separately.
4. Run required validation.
5. Activate the new release.
6. Run the health check.
7. Restore the previous release if the check fails.

For filesystem-based applications, a release structure may look like:

```text
/srv/deployments/project-a/

├── releases/
│   ├── release-001/
│   ├── release-002/
│   └── release-003/
│
├── shared/
│   └── application-data/
│
└── current
```

The `current` entry can point to the active release using a controlled symbolic-link switch.

For Docker-based applications, preserve the previous known-good image reference and Compose configuration.

Database backups and database rollback must be treated separately. Restoring application files does not automatically restore database state.

Define:

- How many releases to retain.
- How often backups are taken.
- Where backups are stored.
- Who can restore them.
- How restoration is tested.

---

# 20. Security recommendations

The staging VPS hosts multiple projects, so deployment security is important.

Recommended controls:

- Do not run Jenkins as root.
- Restrict Jenkins management access.
- Use HTTPS for the management interface.
- Use separate credentials for Git and deployment operations.
- Do not store passwords or tokens in the Jenkinsfile.
- Avoid unrestricted Docker group membership.
- Do not give Jenkins unrestricted sudo access.
- Use root-owned deployment scripts.
- Restrict deployment paths to registered projects.
- Do not accept arbitrary shell commands as parameters.
- Keep project environment files and secrets outside public repositories.
- Restrict access to backups and deployment directories.
- Maintain logs of deployment requests and results.
- Regularly update Jenkins, plugins and Docker.
- Review permissions whenever a new project is onboarded.

---

# 21. Final deployment checklist

## Server preparation

- [ ] Ubuntu version and resources verified.
- [ ] Existing websites and services documented.
- [ ] Existing Nginx configuration backed up.
- [ ] Existing Docker workloads documented.
- [ ] Required ports identified.
- [ ] Jenkins installed and running.
- [ ] Java 21 installed.
- [ ] Docker installed if required.
- [ ] Firewall and network access reviewed.

## Jenkins configuration

- [ ] Administrator account created.
- [ ] Required plugins installed.
- [ ] Git credentials configured.
- [ ] Pipeline job created.
- [ ] Jenkinsfile retrieved from SCM.
- [ ] Parameters configured.
- [ ] Branch selection validated.
- [ ] Restricted deployment interface configured.

## Deployment framework

- [ ] Project registry created.
- [ ] Project-specific directories created.
- [ ] Deployment permissions configured.
- [ ] Deployment scripts reviewed.
- [ ] Application deployment procedures registered.
- [ ] Health checks implemented.
- [ ] Rollback implemented and tested.
- [ ] Existing projects protected from unrelated deployments.

## Automation

- [ ] Manual test build successful.
- [ ] Test project deployment successful.
- [ ] Failure handling tested.
- [ ] Rollback tested.
- [ ] Repeated deployment tested.
- [ ] Webhook configured if required.
- [ ] Webhook branch handling tested.
- [ ] Deployment logs accessible.

---

# 22. Conclusion

The completed setup should provide a centralized Jenkins deployment system on the staging VPS.

Jenkins will manage the workflow, while the Jenkinsfile defines the pipeline and controlled deployment scripts handle the privileged operations.

The framework will support multiple independently deployed projects, rather than being hardcoded to one website or application type.

The existing local Jenkins proof of concept provides the foundation for this implementation. Its Git checkout, parameter validation, file mapping, Docker and Nginx validation work can be reused where appropriate. However, its local paths, generic container names, shared network assumptions and destructive container replacement logic must be adapted before staging deployment.

The staging setup should be considered ready only after an isolated test project has been deployed successfully, failure recovery has been tested, and existing websites have been confirmed unaffected.

---

# 23. Official references

- Jenkins Linux installation: https://www.jenkins.io/doc/book/installing/linux/
- Jenkins Pipeline getting started: https://www.jenkins.io/doc/book/pipeline/getting-started/
- Jenkinsfile documentation: https://www.jenkins.io/doc/book/pipeline/jenkinsfile/
- Docker Engine installation on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Docker post-installation security considerations: https://docs.docker.com/engine/install/linux-postinstall/

