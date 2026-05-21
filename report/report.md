---
header-includes: |
  \usepackage{float}
  \floatplacement{figure}{H}
  \setlength{\LTleft}{0pt}
  \setlength{\LTright}{\fill}
  \usepackage{graphicx}
  \usepackage{geometry}
  \usepackage{booktabs}
  \usepackage{array}
  \usepackage{xcolor}
  \usepackage{lmodern}
  \makeatletter
  \renewcommand\section{\@startsection{section}{1}{\z@}{-3.5ex \@plus -1ex \@minus -.2ex}{2.3ex \@plus.2ex}{\normalfont\fontsize{20}{24}\selectfont\fontseries{b}\selectfont}}
  \renewcommand\subsection{\@startsection{subsection}{2}{\z@}{-3.25ex\@plus -1ex \@minus -.2ex}{1.5ex \@plus .2ex}{\normalfont\fontsize{16}{20}\selectfont\fontseries{b}\selectfont}}
  \renewcommand\subsubsection{\@startsection{subsubsection}{3}{\z@}{-3.25ex\@plus -1ex \@minus -.2ex}{1ex \@plus .2ex}{\normalfont\fontsize{13}{16}\selectfont\fontseries{b}\selectfont}}
  \renewcommand\paragraph{\@startsection{paragraph}{4}{\z@}{-3.25ex\@plus -1ex \@minus -.2ex}{0.3ex}{\normalfont\fontsize{11}{14}\selectfont\fontseries{b}\selectfont}}
  \makeatother

---

```{=latex}
\begin{titlepage}
  \newgeometry{margin=2.5cm}
  \centering

  % ITU Logo
  \includegraphics[width=0.45\textwidth]{images/ITUlogo.jpg}

  \vspace{1.5cm}

  % Course name
  {\LARGE\bfseries BSc DevOps, Software Evolution\\[0.3em]and Software Maintenance}

  \vspace{0.4cm}
  \noindent\rule{\textwidth}{0.8pt}
  \vspace{0.4cm}

  % Course code
  {\large BSDSESM1KU}

  \vspace{0.3cm}

  % Date
  {\large May 2025}

  \vspace{1.8cm}

  {\large Exam assignment by:}

  \vspace{0.6cm}

  \begin{tabular}{ll}
    \toprule
    \textbf{Name} & \textbf{ITU ID} \\
    \midrule
    Christian Philip Jørgensen & chpj@itu.dk \\
    Jakob Sønder               & jakso@itu.dk \\
    Jacob Sponholtz            & spon@itu.dk \\
    Ronas Jacob Coban Olsen    & rono@itu.dk \\
    Rasmus Alexander Christiansen & ralc@itu.dk \\
    \bottomrule
  \end{tabular}

  \vspace{0.6cm}
  {\large \textbf{Group:} \texttt{BSc\_group\_m}}

  \restoregeometry
\end{titlepage}
```
```{=latex}
\newpage
```

## 1. System's Perspective

### 1.1 Design and Architecture
*Author(s): Rasmus Alexander Christiansen*

This section describes the overall system architecture of MiniTwit, including how the application is structured, deployed, and monitored. The diagram above provides a visual overview of the components and their interactions across the infrastructure.

![Diagram of the system architecture](images/architecture-diagram.png)

MiniTwit is deployed across three Hetzner Cloud VPS nodes connected via a virtual private network (10.0.0.0/28).

**devops-serv1 (10.0.0.3)** is the primary node. Nginx runs here as the sole public entry point, handling TLS termination via Let's Encrypt, redirects HTTP traffic to HTTPS, and weighted load balancing across both app nodes. The primary application instance serves web UI and REST API traffic and exposes a /metrics endpoint for Prometheus. PostgreSQL 15 hosts the shared database for all application data. Promtail runs as a log shipping agent, collecting Docker container logs from this node and forwarding them to Loki on devops-serv2.  

**app-node-3 (10.0.0.4)** is the secondary application node. It runs an application replica that receives the majority of traffic from Nginx (weight=2) and connects to the shared PostgreSQL database on devops-serv1. Promtail runs here as well, shipping container logs to Loki on devops-serv2.  

**devops-serv2 (10.0.0.2)** is dedicated to observability. Prometheus scrapes the /metrics endpoint on devops-serv1 every five seconds and stores the resulting time-series data. Loki aggregates the structured log streams pushed by the Promtail agents on devops-serv1 and app-node-3. Grafana provides dashboards over both data sources using PromQL for metrics and LogQL for logs.  

### 1.2 Dependencies
*Author(s): Rasmus Alexander Christiansen*

The diagram below illustrates the relationships between the key technologies across all layers of the system. Not every dependency is shown - minor libraries and transitive dependencies are omitted for clarity. A full list with descriptions is provided in the tables below the diagram.

![Diagram of the system dependencies](images/dependencies-diagram.png)

**Application**

| Technology / Tool | Purpose |
|---|---|
| C# / .NET | Application language and runtime |
| ASP.NET Core (Razor Pages) | Web UI framework |
| ASP.NET Core (Controllers) | REST API for the simulator |
| Entity Framework Core | ORM and database migrations |
| Npgsql EF Core Provider | PostgreSQL driver for EF Core |
| ASP.NET Core Identity | User authentication and account management |
| prometheus-net | Exposes application metrics to Prometheus |
| Magick.NET | Profile image processing |
| SixLabors.ImageSharp | Image resizing and encoding |

**Infrastructure**

| Technology / Tool | Purpose |
|---|---|
| Hetzner Cloud | VPS hosting for all three nodes |
| Docker | Container runtime on all nodes |
| Docker Compose | Service orchestration on each node |
| Nginx | Reverse proxy, TLS termination, load balancing |
| PostgreSQL | Relational database |
| Let's Encrypt / Certbot | Automated TLS certificate provisioning |

**Observability**

| Technology / Tool | Purpose |
|---|---|
| Prometheus | Metrics scraping and time-series storage |
| Grafana | Dashboards for metrics and logs |
| Loki | Log aggregation and indexing |
| Promtail | Log shipping agent (Docker container logs) |

**CI/CD**

| Technology / Tool | Purpose |
|---|---|
| GitHub Actions | CI/CD pipeline automation |
| Docker Hub | Container image registry |
| SonarQube (SonarCloud) | Static analysis and quality gate |
| Codacy | Additional static analysis |
| Pandoc + XeLaTeX | Report PDF generation |

**Testing**

| Technology / Tool | Purpose |
|---|---|
| xUnit | Unit and integration test framework |
| NUnit + Playwright | End-to-end browser testing |
| Testcontainers | Spins up a PostgreSQL instance for tests |
| coverlet | Code coverage collection |


### 1.3 Current State of the System
*Author(s): Rasmus Alexander Christiansen*

The current state of the system is assessed through two static analysis tools integrated into the CI pipeline: SonarCloud and Codacy. Both run automatically on every pull request. Rather than blocking merges on quality gate failure (`continue-on-error: true` in the pipeline), the team has deliberately prioritised visibility over enforcement - the goal being that issues are made transparent and trackable, not that velocity is sacrificed to a strict gate.

#### SonarCloud

SonarCloud provides a continuous quality assessment of the codebase across security, reliability, maintainability, coverage, and duplications.

![SonarCloud project summary](images/sonarcloud-summary.png)

It is worth noting that the project was inherited from a 1.5 year old codebase originally written by students in the third-semester BDSA course. As a result, a significant portion of the issues identified by SonarCloud reflect legacy code rather than code introduced during this course. The team has primarily focused on resolving security issues and issues affecting performance, while reliability, maintainability, and code duplication issues in the inherited code have not been a priority.

The overall results show 1 security issue, 41 reliability issues, 106 maintainability issues, 75.4% test coverage, and 8.7% code duplication. There are 0 security hotspots and all hotspots have been reviewed.

The Issues view illustrates what this visibility looks like in practice:

![SonarCloud issues](images/sonarcloud-issues.png)

SonarCloud surfaces concrete, prioritised issues directly tied to source locations - for example, flagging that `AuthorDTO` in `src/Chirp.Core/DTOs/AuthorDTO.cs` should be renamed to `AuthorDto` to conform to Pascal case naming conventions. Before static analysis was introduced, issues like this existed in the codebase but were invisible. They are now explicit, categorised by severity, and can be worked through systematically.

#### Codacy

Codacy runs as a secondary static analysis tool in the CI pipeline alongside SonarCloud, providing an independent second opinion on code quality. It does not currently expose a public dashboard, but its results are available in the pipeline logs on every run.

---

## 2. Process' Perspective

### 2.1 CI/CD Pipeline
*Author(s): Ronas Olsen and Jacob Sponholtz*

<!-- Describe and illustrate all stages and tools in your CI/CD pipeline, including how
     code is built, tested, and deployed/released to production.
     Include a diagram if helpful, e.g.: ![CI/CD Pipeline](images/cicd_pipeline.png) -->

![Diagram of the CI/CD Pipeline (excalidraw.com)](images/ci-cd-diagram.png)

The source code is hosted on GitHub.
We follow a modified GitFlow branching strategy: Feature development on a `develop` branch and feature branches, but without the use of release branches.
Instead `develop` is merged directly to the main branch on release, and all QA is handled as part of the CI of features to the  `develop` branch. 

The main branch is the version currently in production.
Versions are also tagged semi-automatically by the CD workflow with each new release. 

Any contributor can clone the repository, create a new feature branch, and work using their preferred tools.
Simple instructions are provided in the README on how to build, run and test locally.
To integrate a feature into the next release, the contributor opens a pull request towards `develop`.
This triggers the CI GitHub Action to run our testing suite (Unit, Integration, E2E) and static analysis tools (SonarCube, Codacy) so that we will have concrete QA evidence alongside the changes to review. 

The contributor will also get immediate feedback from the analysis tool, indicating any new issues and the test coverage on new code.
Once the contributor is happy with the new feature(s), we ask for the feature branch to be merged.

To deploy a new release, the developer must first assert the new commits on `develop`, increment the VERSION file acordningly, and open a pull-request towards main.
This pull-request first triggers the CI GitHub Action. When this action has been completed succesfully, the developer can merge towards main.
The merge triggers the CD actions, in which a new Docker image is built and uploaded to Docker Hub.
Github then connects to the server via ssh to recreate and restart the containers, using the new release image.

Finally the CD action will tag the release with version number, and create a new release on GitHub.

### 2.2 Monitoring
*Author(s): Ronas Olsen, Jacob Sponholtz and Rasmus Alexander Christiansen*

System monitoring is based on Prometheus and Grafana. 
Prometheus collects metrics from app containers over the VPN. 
Grafana is setup to poll for this data as needed for dashboard information on our app service. 
This is done on a system monitoring dashboard and a business intelligence (BI) dashboard. 

The most important metrics on the monitoring dashboard are HTTP traffic, error rate, request rate, latency, memory and CPU usage.
In the BI dashboard, the hightlights are a top 10 most followed, total users versus active users, total messages and avarage followers per user. (See [logging-dashboard.gif](https://github.com/RonoITU/itu-devops2026-jackhammers/blob/main/report/images/logging-dashboard.gif) and [monitoring-dashboard.gif](https://github.com/RonoITU/itu-devops2026-jackhammers/blob/main/report/images/monitoring-dashboard.gif) for reference.)


<!-- Describe how you monitor your system and what precisely you monitor
     (metrics, alerts, dashboards, tools used — e.g. Prometheus, Grafana). -->

### 2.3 Logging
*Author(s): Ronas Olsen, Jacob Sponholtz and Rasmus Alexander Christiansen*

<!-- Describe what you log in your system, how logs are collected, aggregated,
     and queried (e.g. ELK stack, Loki/Grafana, Fluentd). -->

Logs are collected from Docker containers on each VPS using Loki and Prometheus. The standard outputs from each container are directed to an instance of Prometheus. Loki running on the monitoring server collects data from these for Grafana to access as needed for dashboards or for Drilldown. All log entries have a UTC timestamp appended automatically. (See [logging-dashboard.gif](https://github.com/RonoITU/itu-devops2026-jackhammers/blob/main/report/images/logging-dashboard.gif) for reference.)

### 2.4 Security Hardening
*Author(s): Rasmus Alexander Christiansen*
<!-- Briefly describe the measures taken to security-harden your system
     (e.g. secrets management, network policies, dependency scanning, HTTPS, least-privilege). -->

#### Injecting Production Credentials at Runtime

Production credentials are managed exclusively through GitHub Secrets. The CD workflow injects PostgreSQL credentials into a `.env` file on the server at deploy time, replacing an earlier approach where credentials were hardcoded in configuration files (PR [#45](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/45)). The application's `appsettings.Production.json` was cleared of any hardcoded connection strings, making environment variables the single authoritative source.

#### Network-level Isolation and TLS Termination

Network-level isolation is layered across the stack. PostgreSQL is bound exclusively to the VPN interface (`10.0.0.3:5432`) and is never exposed on a public address (PR [#99](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/99)). The `/metrics` endpoint is restricted by Nginx to the VPN subnet (`10.0.0.0/28`), preventing external clients from being able to reach it (PR [#58](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/58)). All public traffic is TLS-terminated at Nginx using Let's Encrypt certificates, with HTTP unconditionally redirected to HTTPS (PR [#51](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/51)).

#### Image Hardening

The production Docker image uses a multi-stage build: an SDK stage for building and publishing, and a minimal Alpine runtime stage for deployment. This reduces the attack surface of the deployed container by excluding build tooling from the final image (PR [#46](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/46)). SonarCloud runs on every pull request and flags security hotspots for review. One such hotspot led directly to a Dockerfile fix where the entire source directory was being copied into the published output instead of only the relevant files (PR [#96](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/96)).

### 2.5 Availability and Scaling
*Author(s): Rasmus Alexander Christiansen*

<!-- Describe how you handle availability and scaling
     (e.g. load balancing, horizontal scaling, health checks, rolling deployments). -->

#### Load Balancing and Failover  
Traffic is distributed across two application instances behind an Nginx load balancer. `app-node-3` carries the majority of requests (`weight=2`), while the primary node `devops-serv1` handles the remainder (`weight=1`). Nginx is configures with `max_fails=2` and `fail_timeout=30s` on each upstream entry, so a failing node is automatically removed from rotation until it recovers (PR [#112](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/112), [#51](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/51)).

#### Health Checks and Automatic Recovery
The application container uses a `depends_on` health check against PostgreSQL (`pg_isready`, 10-second interval, 5 retries) before starting, preventing connection errors at boot. All production containers use `restart: unless-stopped`, so the stack recovers automatically from crashes or unplanned reboots (PR [#74](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/74)). 

#### Data Persistence and Horizontal Scaling
The PostgreSQL container stores its data in a mounted volume, that is external to the container. This ensures that our data persists independently of the container lifecycle. Horizontal scaling was demonstrated by adding `app-node-3` to the existing single-node setup, requiring updates to the Nginx upstream config and the CD deployment workflow (PR [#112](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/112)). Infrastructure as Code Python Scripts using the Hetzner Cloud API allow new app server nodes to be provisioned and configured consistently without manual steps (PR [#103](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/103)).

---

## 3. Reflection Perspective

### 3.1 Evolution and Refactoring
*Author(s): Jakob Sønder*

<!-- Describe the biggest challenges encountered when evolving and refactoring the system.
     How were they solved? Link to relevant commits, issues, or PRs. -->

#### Migrating away from Python Flask:

 This was solved in PR [#2](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/2) and [#3](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/3). A working ASP.NET application meeting similar requirements was utilized [^1]. All dependencies were upgraded to target the newest long-term ASP.NET version, .NET 10.

  [^1]: link to ASP.NET project: https://github.com/RasmusAChr/Chirp

#### Switching from SQLite to PostgreSQL:

This was solved in PR [#8](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/8). We wanted to prepare for the possibility of a production setup, where multiple containers or applications can connect to the same database over a network. The biggest challenge was that earlier EF Core migrations were created for SQLite specifically. This meant migrations had to start over. Since the switch was done before production, major issues were avoided (see [docs](https://github.com/RonoITU/itu-devops2026-jackhammers/blob/main/docs/Switch-to-postgres.md) for solution considerations, if we had been in production).

### 3.2 Operation
*Author(s): Ronas Olsen*

<!-- Describe the biggest operational challenges and how they were resolved.
     Link to relevant incidents, runbooks, or monitoring alerts. -->

#### March 10 - Scheduled maintenance:

Issue [#41](https://github.com/RonoITU/itu-devops2026-jackhammers/issues/41)

On March 3 we received a Hetzner notice about network maintenance on March 10, 
which could affect the external volume hosting our database. 
We first planned to migrate the application to another VPS, 
but couldn’t configure the floating IP and DNS in time. 
Instead, we moved the database from the external volume to the existing VPS and ran there during the maintenance. 
Afterwards, we set up a floating IP to allow for traffic redirection at short notice.

#### March 26 - Network configuration:

After refactoring our infrastructure to use a floating IP, 
we had incidents where Hetzner network updates caused the VPS to drop 
the floating IP because it wasn’t configured persistently. 
The app was running, but the monitoring showed traffic drops. 
After a second incident on April 11, we correctly configured the floating IP in Netplan, 
the network settings tool on the VPS.

#### April 21 - Business Intelligence metrics:

Issue [#101](https://github.com/RonoITU/itu-devops2026-jackhammers/issues/101)

As our production database grew in size, our background routine to update metrics for BI turned out to be severely inefficient. 
It reached the point where the background routine would pin a vCPU core to 100% for 45 minutes to update the metrics once. 
As a first measure, we made it possible to disable metrics for replica app containers (PR [#102](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/102)). 
Then on a slightly longer term, we refactored the background routine to have a more acceptable computational complexity (PR [#105](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/105)). 

### 3.3 Maintenance
*Author(s): Jakob Sønder*

<!-- Describe challenges related to maintaining the system over the term
     (dependency updates, technical debt, documentation, etc.).
     Link to relevant issues or commits. -->


The biggest maintenance challenges encountered concerned surrounding systems intended to improve MiniTwit stability. An example was ensuring that coverage reports, integration tests and SonarCube agreed on where test results were generated and how they were reported (PR [#93](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/93), [#94](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/94), [#95](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/95)). 

Another example, was maintenance challenges involving the move to a smaller Alpine-based runtime image for deployment (PR [#46](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/46)). This improved deployment size, but introduced maintenance issues around certificates, root access and timezone data (PR [#48](https://github.com/RonoITU/itu-devops2026-jackhammers/pull/48)).

### 3.4 DevOps Reflection
*Author(s): Jacob Sponholtz*

<!-- Reflect on the "DevOps" style of your work. What did you do differently compared to
     previous development projects? What worked well and what did not? -->

In previous development projects, our processes related to the management of infrastructure and the stages of development were far more limited.
Infrastructure would consist of a pre-made app platform and a system of trunk based development, in some cases with automated deployment to the platform.
A lot of case specific knowledge on how to use and maintain or refactor the app would be lost to time, to the peril of the product owner and end users.

For the DevOps course, we have started from the ground up in terms of being able to deploy, monitor, and recover the application in consistent ways.
We have taken a step forward in provisioning and codifying the infrastructure from the ground up.
We have made architectural decisions in anticipation of our needs, in ways that are far more flexible than what is given on pre-made platforms; and we have created a semi-automated release and deployment process that embeds a lot of the quality assurance required to work confidently and continuously as a team.

The biggest operational lesson has been that the effort towards Infrastructure as Code, the composition of services and continuous monitoring, pays off with lower technical debt, better reliability, stronger security, and higher confidence in the end product.
Several of the operational incidents we experienced during the simulation could to some extent have been eliminated or resolved faster by even stronger adherence to or experience with DevOps.

In conclusion, we have built a solid foundational experience that will enable us to handle the maintenance, evolution, and deployment of a wide range of software and infrastructure projects.

---

## 4. Use of Generative AI
*Author(s): Rasmus Alexander Christiansen*

**GitHub Copilot** was used to assist with boilerplate code generation throughout development. It provided inline auto-completion that often matched the intended behavior being implemented, and helped untangle unfamiliar functionality across the broader codebase. This sped up the coding process significantly, particularly for repetitive or structurally predictable code.

**Microsoft Copilot** was used for general consultation when extending the infrastructure, serving as a quick reference for exploring options and approaches before committing to a direction.

**Claude** was used for more in-depth technical discussions, typically involving specific code examples. It helped provide clarity on complex topics and was particularly useful when a concept required more thorough explanation than a quick search could offer.

**Grammarly** is a writing assistant that uses generative AI for some of its suggestions. It was used during the final stage of our report writing to refine and reasses phrasing.

<!-- Reflection if word count allows: -->
 
<!-- Did the tools speed up your work? Did they introduce errors or bad
     practices that you had to fix? What would you do differently? -->

## Appendix A. Cloud costs

With Hetzner Cloud we will have spent around € 75,- including the 25% VAT. 
Spanning from the beginning with a single cost-optimized VPS, until the end of the simulation with 3 VPS instances including slightly higher-tier instances. 
Apart from provisioning enough servers to demonstrate replication of the database and app service, 
we had to scale up our primary server (`devops-serv1`) as the combined load from clients and BI requests on the database increased. 

| Feb    | Mar     | Apr     | May     |
|--------|---------|---------|---------|
| € 2.69 | € 14.71 | € 26.76 | € 30.63 |
| Start of sim with 2 vCPU cost-optimal | Scale app to 4 vCPU, monitoring VPS 2 vCPU cost-optimal, floating IP | Replica instance with 2 vCPU regular tier, general price increases on Hetzner | Full month cloud cost |

## Appendix B. Local execution of test suite in JetBrains Rider
![Shows local execution of test suite](./images/tests-in_rider.png)