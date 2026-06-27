# 🚀 Jenkins Shared Libraries

A collection of reusable **Jenkins Shared Library** functions that simplify CI/CD pipeline development by eliminating duplicate code and promoting modular, maintainable Jenkins pipelines.

## 📖 Overview

This repository contains reusable Groovy scripts stored in the `vars/` directory. These scripts can be imported into Jenkins Pipelines and reused across multiple projects, making pipeline development cleaner, more consistent, and easier to maintain.

Using Jenkins Shared Libraries helps implement the **DRY (Don't Repeat Yourself)** principle and standardizes CI/CD workflows.

---

# 📂 Repository Structure

```text
Jenkins-shared-libaries/
├── vars/
│   ├── clone.groovy
│   ├── docker_build.groovy
│   ├── docker_compose.groovy
│   ├── docker_push.groovy
│   └── hello.groovy
└── README.md
```

---

# 📚 Shared Library Functions

## 📥 clone.groovy

Reusable function to clone Git repositories inside Jenkins pipelines.

### Features

* Clone Git repositories
* Supports different branches
* Reduces duplicate Git checkout code
* Easy integration into any Jenkins pipeline

---

## 🐳 docker_build.groovy

Builds Docker images from a Dockerfile.

### Features

* Build Docker images
* Validate image names
* Support custom image tags
* Simplify Docker build steps

---

## 🚀 docker_push.groovy

Pushes Docker images to a Docker registry.

### Features

* Push Docker images
* Support version tags
* Automate Docker image publishing
* Reusable across projects

---

## 📦 docker_compose.groovy

Deploy applications using Docker Compose.

### Features

* Execute Docker Compose commands
* Start services
* Stop services
* Restart deployments
* Simplify application deployment

---

## 👋 hello.groovy

Simple example shared library.

### Features

* Demonstrates Jenkins Shared Library syntax
* Used for testing library integration
* Prints a sample greeting message

---

# ⚙️ How to Configure

## 1️⃣ Add the Shared Library in Jenkins

Navigate to:

```
Manage Jenkins
    → Configure System
        → Global Pipeline Libraries
```

Add:

* Library Name
* Default Version
* Git Repository URL

---

## 2️⃣ Import the Library

```groovy
@Library('jenkins-shared-libaries') _
```

---

## 3️⃣ Example Jenkins Pipeline

```groovy
@Library('jenkins-shared-libaries') _

pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                clone()
            }
        }

        stage('Build Docker Image') {
            steps {
                docker_build()
            }
        }

        stage('Push Docker Image') {
            steps {
                docker_push()
            }
        }

        stage('Deploy') {
            steps {
                docker_compose()
            }
        }

    }
}
```

---

# 🛠️ Technologies Used

* Jenkins
* Groovy
* Docker
* Docker Compose
* Git
* CI/CD Pipelines

---

# ✨ Benefits

* ✅ Reusable pipeline code
* ✅ Modular CI/CD design
* ✅ Easy maintenance
* ✅ Reduced code duplication
* ✅ Standardized Jenkins pipelines
* ✅ Easier collaboration across projects

---

# 🎯 Learning Outcomes

Through this project, I learned:

* Creating Jenkins Shared Libraries
* Writing reusable Groovy functions
* Structuring modular Jenkins Pipelines
* Docker build and deployment automation
* Implementing CI/CD best practices
* Reducing repetitive pipeline code using reusable libraries

---

## 👨‍💻 Author

**Abusufiyan Khan**

DevOps Engineer | AWS | Linux | Docker | Kubernetes | Terraform | Ansible | Jenkins | GitHub Actions | Shell Scripting
