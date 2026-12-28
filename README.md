![Dusheepan — DevOps and cloud engineering](assets/cloud-header.svg)

Engineering undergraduate at the **University of Ruhuna, Sri Lanka**, seeking a **DevOps or cloud engineering internship**. I’m especially interested in what happens after a commit: how a team tests a release, deploys it, and knows when something goes wrong.

[Connect with me on LinkedIn](https://www.linkedin.com/in/dusheepan-pirabaharan/)

## Projects

| Project | What to explore |
| --- | --- |
| **[Student Task Manager](https://github.com/Amindra-Edirisuriya/Student-Task-Manager)** · team project | Our repository includes Jenkins pipelines, Docker images and Terraform for an Azure VM. I changed monitoring alert intervals and removed a shared Docker network. [My merged PR](https://github.com/Amindra-Edirisuriya/Student-Task-Manager/pull/10) · [Monitoring configuration in my fork](https://github.com/Dusheepan/Student-Task-Manager/tree/main/monitoring) |
| **[CI/CD Workshop](https://github.com/Dusheepan/uor-workshop-cicd)** · guided lab | I practiced configuring a GitHub Actions workflow that installs dependencies, runs tests, and builds a Node.js application. [Workflow](https://github.com/Dusheepan/uor-workshop-cicd/blob/main/.github/workflows/ci.yml) · [Run history](https://github.com/Dusheepan/uor-workshop-cicd/actions) |
| **[DataLedger](https://github.com/Dusheepan/DataLedger)** · AI-assisted personal project | A native macOS menu bar app for understanding network usage. It tracks traffic by app and Wi-Fi network and keeps local history in SQLite. [Accounting logic](https://github.com/Dusheepan/DataLedger/blob/main/Sources/WiFi.swift) · [Edge-case tests](https://github.com/Dusheepan/DataLedger/blob/main/Tests/main.swift) |

## Technology by project

| Area | Technologies | Where they fit |
| --- | --- | --- |
| Monitoring | Prometheus · Alertmanager | Metrics and alert timing in the Student Task Manager monitoring setup |
| Containers and delivery | Docker Compose · Jenkins · GitHub Actions | The team application’s container stack and delivery pipeline, plus my CI/CD workshop |
| Cloud infrastructure | Azure Virtual Machines · Terraform | Infrastructure defined in the team repository that I’m studying |
| Application services | React · Express · Bun · MongoDB · Nginx | The application and dependencies supported by the team pipeline |
| Native development | Swift · SQLite | DataLedger’s macOS interface and local usage history |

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

My current learning goals are to trace a deployment from commit to health check, understand the network resources behind an Azure VM, and practice rolling back a release.
