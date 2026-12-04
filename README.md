# Jenkins CI/CD Pipeline with Ansible-Based Tomcat Deployment

An end-to-end CI/CD pipeline on AWS EC2 that builds a Java Maven application, checks code quality with SonarQube, stores the WAR in Nexus, and uses Ansible to install Tomcat and deploy the WAR to two worker nodes.

![Architecture](Ansible_Jenkins_Project/Architecture/java_maven_ansible_tomcat_architecture.png)

## Overview

Jenkins pulls the source code, builds and tests it with Maven, runs static analysis in SonarQube, uploads the WAR to a Nexus repository, and then runs an Ansible playbook that deploys the application to the Tomcat worker nodes over SSH.

## Architecture

| Component | Role |
|---|---|
| GitHub | Source code repository (`java-project-maven-new`) |
| Jenkins EC2 | Pipeline orchestration, Maven builds, Ansible control node |
| SonarQube EC2 | Static code analysis and quality gate |
| Nexus | Versioned WAR artifact repository |
| Tomcat Worker 1 and 2 (EC2) | Application servers that run the deployed WAR |

## Tech Stack

AWS EC2 · Jenkins · Maven · SonarQube · Nexus 3 · Ansible · Apache Tomcat 11 · Java 17 (Amazon Corretto) · Amazon Linux

## Pipeline Stages

Defined in [`jenkin_pipeline.txt`](Ansible_Jenkins_Project/jenkin_pipeline.txt):

1. **checkout**: clone the Java Maven project from GitHub
2. **Build**: `mvn compile`
3. **test**: `mvn test`
4. **Sonar**: run the SonarQube scan with `withSonarQubeEnv('sonar')`
5. **Artifacts**: `mvn clean package` to produce `target/myapp.war`
6. **nexus**: upload the WAR to the Nexus 3 repository using the `nexus` credentials
7. **Run Ansible Playbook**: run `deploy.yml` against the inventory using the `linuxcreds` credentials

## Application Build

[`pom.xml.txt`](Ansible_Jenkins_Project/pom.xml.txt) is the Maven configuration:

- Group ID `in.reyaz`, artifact `myapp`, version `8.3.3-SNAPSHOT`, packaging `war`
- Java 1.8 source and target
- Plugins: maven-compiler-plugin, maven-war-plugin, sonar-maven-plugin

## Ansible Deployment

Full notes are in [`Tomcat_Ansible_Installation_and_WAR_Deployment.txt`](Ansible_Jenkins_Project/Tomcat_Ansible_Installation_and_WAR_Deployment.txt).

**`tomcat.yml`** installs and configures Tomcat on all worker nodes:
- Downloads and extracts Apache Tomcat 11
- Installs Java 17 Amazon Corretto
- Copies `tomcat-users.xml` and the Manager `context.xml`
- Creates a `systemd` service, then starts and enables Tomcat

**`deploy.yml`** copies `myapp.war` from the Jenkins workspace into Tomcat's `webapps` directory on every worker.

Keep `tomcat.yml`, `deploy.yml`, `tomcat-users.xml` and `context.xml` together on the Ansible control node.

## How to Run

1. Launch the EC2 instances: Jenkins/Ansible, SonarQube, Nexus, and two Tomcat workers.
2. Install Jenkins plugins: Pipeline, SonarQube Scanner, Nexus Artifact Uploader, Ansible.
3. Add Jenkins credentials (`nexus`, `linuxcreds`) and configure the SonarQube server (`sonar`) and the Ansible installation (`ansible`).
4. Add the worker node IPs to the Ansible inventory (`/etc/ansible/hosts`) and confirm SSH access.
5. Prepare `tomcat-users.xml` and `context.xml` next to `tomcat.yml`, then run:
   ```bash
   ansible-playbook tomcat.yml
   ```
6. Check that Tomcat opens in a browser on port 8080 of each worker.
7. Create the Jenkins pipeline job using `jenkin_pipeline.txt` and run it.
8. Open `http://<worker-ip>:8080/myapp` to verify the deployment.

## Screenshots

| Area | Folder |
|---|---|
| EC2 instances | `Ansible_Jenkins_Project/Screenshorts/Instances/` |
| Jenkins pipeline, stages, credentials, plugins | `Ansible_Jenkins_Project/Screenshorts/Jenkins/` |
| SonarQube analysis | `Ansible_Jenkins_Project/Screenshorts/SonarQube/` |
| Nexus repository | `Ansible_Jenkins_Project/Screenshorts/Nexus/` |
| Tomcat and deployed app | `Ansible_Jenkins_Project/Screenshorts/Tomcat/` |

## Repository Structure

```
Ansible_Jenkins_Project/
├── Architecture/
├── Screenshorts/
│   ├── Instances/
│   ├── Jenkins/
│   ├── SonarQube/
│   ├── Nexus/
│   └── Tomcat/
├── jenkin_pipeline.txt
├── pom.xml.txt
└── Tomcat_Ansible_Installation_and_WAR_Deployment.txt
```

## Notes

- The playbooks follow the project notes; review paths, the Tomcat download URL and Java package for your OS before running them.
- Tomcat runs as `root` here for simplicity. Use a dedicated user for production.
- Replace the Nexus IP and any credentials in the pipeline with your own values, and never commit secrets.

## Author

**Abutalha**, MCA graduate focused on cloud, DevOps and data. [GitHub](https://github.com/Abutalha2132) · [LinkedIn](https://www.linkedin.com/in/parkote-abutalha)
