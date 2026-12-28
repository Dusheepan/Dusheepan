<div align="center">

<img src="assets/cloud-header.svg" width="100%" alt="Dusheepan Pirabaharan · DevOps and cloud engineering"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/dusheepan-pirabaharan/) [![GitHub repositories](https://img.shields.io/badge/GitHub-My_repositories-204C55?style=for-the-badge)](https://github.com/Dusheepan?tab=repositories)

</div>

## About me

I’m a Computer Engineering undergraduate at the **University of Ruhuna, Sri Lanka**, seeking a **DevOps or cloud engineering internship**. I like working through the questions that come up after a service starts running: which metrics tell us it’s healthy, when should an alert fire, and how do we recover from a bad release?

## Featured projects

<table>
<tr><td colspan="2" valign="top">

### [Student Task Manager](https://github.com/Amindra-Edirisuriya/Student-Task-Manager) · Team project

Our team’s task manager pairs a containerized web app with Jenkins pipelines and Terraform for an Azure VM. **My contribution** was to change alert intervals and remove a shared Docker network. [See my merged pull request](https://github.com/Amindra-Edirisuriya/Student-Task-Manager/pull/10) · [Explore monitoring in my fork](https://github.com/Dusheepan/Student-Task-Manager/tree/main/monitoring)

`Docker Compose` · `Prometheus` · `Alertmanager` · `Jenkins` · `Terraform` · `Azure`

</td></tr>
<tr><td width="50%" valign="top">

### [CI/CD Workshop](https://github.com/Dusheepan/uor-workshop-cicd)

In this guided university lab, I configured a workflow to install dependencies, run tests, and build a Node.js app. [See the runs](https://github.com/Dusheepan/uor-workshop-cicd/actions)

`GitHub Actions` · `Node.js`

</td><td width="50%" valign="top">

### [DataLedger](https://github.com/Dusheepan/DataLedger)

An AI-assisted macOS menu bar app for tracking traffic by application and Wi-Fi network. Its tests cover counter resets and network switches. [Explore the tests](https://github.com/Dusheepan/DataLedger/blob/main/Tests/main.swift)

`Swift` · `SQLite` · `macOS`

</td></tr>
</table>

## Tech stack

**Delivery, infrastructure and monitoring** · Tools in the team project and CI workshop

![Docker, Jenkins, GitHub Actions, Azure, Terraform and Prometheus](https://skillicons.dev/icons?i=docker,jenkins,githubactions,azure,terraform,prometheus)

**Applications and storage** · Technologies in Student Task Manager and DataLedger

![React, Express, Bun, MongoDB, Swift and SQLite](https://skillicons.dev/icons?i=react,express,bun,mongodb,swift,sqlite)

## GitHub activity

[![Weekly GitHub contributions](assets/weekly-activity.svg)](https://github.com/Dusheepan?tab=overview)

Snapshot from GitHub’s contribution calendar, 2026-10-04 to 2026-12-28. Each bar shows the number of contributions in that calendar week.

<details>
<summary><strong>Explore the delivery and monitoring diagrams</strong></summary>

## How Student Task Manager is delivered

The team’s [Jenkins configuration](https://github.com/Amindra-Edirisuriya/Student-Task-Manager/tree/main/jenkins) ties a release to its commit. Selecting an earlier image tag provides a rollback path.

```mermaid
flowchart LR
    A[Commit] --> B[Lint and unit tests]
    B --> C[Build tagged images]
    C --> D[Integration tests and scan]
    D --> E[Docker Hub]
    E --> F[Deploy on Azure VM]
    F --> G[Health check]
```

## How monitoring works in my fork

Prometheus collects metrics from the service and host. Alert rules determine which conditions are sent to Alertmanager. [Monitoring files](https://github.com/Dusheepan/Student-Task-Manager/tree/main/monitoring)

```mermaid
flowchart LR
    A[Express API metrics] --> C[Prometheus]
    B[Node Exporter] --> C
    C --> D[Evaluate alert rules]
    D --> E[Alertmanager]
```

</details>

## Currently learning

I’m tracing how Jenkins selects a Docker image for deployment, how Terraform connects an Azure VM to its network, and how to verify a rollback with a health check.

**Open to DevOps and cloud internships.** [Connect with me on LinkedIn](https://www.linkedin.com/in/dusheepan-pirabaharan/).
