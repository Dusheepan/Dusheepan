# Dusheepan

I’m an engineering undergraduate at the University of Ruhuna, Sri Lanka, seeking a DevOps or cloud engineering internship. I’m interested in how teams deploy a service, monitor it, and recover when a release goes wrong.

## Featured project

**[Student Task Manager](https://github.com/Amindra-Edirisuriya/Student-Task-Manager)** is a team project with a React frontend, an Express API, and MongoDB. Our repository includes a Jenkins pipeline for testing and building container images, Terraform configuration for an Azure VM, and deployment scripts that check service health.

**My contribution** focused on monitoring and container networking. I changed alert timing and removed a shared Docker network. [Review my merged pull request](https://github.com/Amindra-Edirisuriya/Student-Task-Manager/pull/10) or [explore the monitoring configuration in my fork](https://github.com/Dusheepan/Student-Task-Manager/tree/main/monitoring).

## CI/CD practice

In the [University of Ruhuna CI/CD workshop](https://github.com/Dusheepan/uor-workshop-cicd), I practiced configuring a GitHub Actions pipeline. Its [workflow](https://github.com/Dusheepan/uor-workshop-cicd/blob/main/.github/workflows/ci.yml) installs dependencies, runs tests, and builds the application. The [run history](https://github.com/Dusheepan/uor-workshop-cicd/actions) shows the results.

My current learning goals are to trace a deployment from commit to health check, understand the network resources behind an Azure VM, and practice rolling back a release.
