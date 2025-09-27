# Mini Project: End-to-End CI/CD with Azure DevOps

## 📌 Project Overview

This project demonstrates an **end-to-end CI/CD pipeline** using **Azure DevOps** with integrations for code quality, security, artifact management, and deployment. It highlights my practical DevOps skills in building, scanning, publishing, and deploying a Java application.

## 🛠️ Tools & Technologies

* **Azure DevOps** – CI/CD pipelines (Classic pipeline)
* **Java & Maven** – Build and dependency management
* **SonarQube** – Static code analysis & quality gates
* **OWASP Dependency Check** – Security vulnerability scanning
* **JFrog Artifactory (OSS)** – Artifact repository for build outputs
* **Azure App Service** – Deployment of the packaged application

## 🚀 Pipeline Workflow

### 1️⃣ Continuous Integration (CI)

* **Maven Build**: Runs the Maven lifecycle (`compile`, `test`, `package`)
* **SonarQube Analysis**: Analyzes code quality and enforces rules
* **OWASP Dependency Check**: Detects vulnerable dependencies
* **Publish Artifacts**: Stores build outputs (JAR files) in Azure DevOps and uploads to JFrog Artifactory

### 2️⃣ Continuous Deployment (CD)

* **Download Artifacts**: Retrieves JAR files from JFrog Artifactory
* **Deploy to Azure App Service**: Deploys the application to a web app hosted on Azure

## 📂 Repository Structure

```bash
.
├── docs/                   # Documentation & screenshots (from homework)
├── azure-pipelines/        # Pipeline YAML or classic exports
├── pom.xml                 # Maven project configuration
├── src/                    # Java application source code
└── README.md               # This file
```

## ⚡ Key Learnings

* Setting up a complete DevOps pipeline with **CI + CD** stages
* Integrating **code quality (SonarQube)** and **security scanning (OWASP)** into the pipeline
* Managing artifacts with **JFrog Artifactory**
* Automating deployment to **Azure App Service**

## 📸 Screenshots

All pipeline runs, configurations, and outputs are included in the `docs/` folder.

## 🔗 Links

* [SonarQube](https://www.sonarsource.com/products/sonarqube/)
* [JFrog Artifactory](https://jfrog.com/artifactory/)
* [OWASP Dependency Check](https://owasp.org/www-project-dependency-check/)
* [Azure DevOps](https://azure.microsoft.com/services/devops/)
* [Azure App Service](https://azure.microsoft.com/services/app-service/)

---

✅ This project shows how I integrated **CI/CD, code quality, security scanning, artifact management, and deployment** into one automated flow. It reflects my ability to deliver reliable and secure pipelines in a professional DevOps environment.
.
