<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Thimira Sadeesha, Forward Deployed Software Engineer">
</picture>

<p align="center">
  <a href="https://sadeesha.me"><img src="https://img.shields.io/badge/Portfolio-sadeesha.me-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/thimirasadeesha/"><img src="https://img.shields.io/badge/LinkedIn-thimirasadeesha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:hello@sadeesha.me"><img src="https://img.shields.io/badge/Email-hello@sadeesha.me-6ee7b7?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://medium.com/@sadeesha"><img src="https://img.shields.io/badge/Medium-@sadeesha-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
</p>

<br>

## `~` whoami

**Forward Deployed Software Engineer. I turn factory and customer problems into production software.**

At **Maxim Impressions** I work across the whole problem: understanding what the factory floor, planning or finance team needs, designing the solution, building it, deploying it and training the people who use it. I joined as an intern in 2023, became an Associate Software Engineer in 2024 and moved into this role in January 2027.

The biggest lesson so far: the hard part is rarely the code. It is understanding what people really need.

Off the clock I build things to understand them. **CloudSim** is an AWS-style cloud platform I wrote from scratch across ~60,000 lines of Go, Rust and TypeScript, because the fastest way to learn how IAM, VPC routing and auto-scaling actually work is to implement them. It runs on a **k3s cluster I operate myself**, deployed through a GitOps pipeline.

<br>

## `~` problems solved

| Who had the problem | What I built | Built with |
|:--|:--|:--|
| **Factory floor** | Manufacturing execution system: live machine, operator and work order tracking with TV dashboards | Go · WebSocket · gRPC · MariaDB |
| **Planning, sales & finance** | ERP: sales orders, work orders, production planning, packing lists and invoicing | NestJS · Angular · MariaDB · Redis |
| **Customers & suppliers** | An SAP supplier portal's SOAP services turned into clean JSON APIs | Go · SOAP · REST |
| **Order entry** | Customer purchase orders processed into the ERP automatically | n8n |
| **Artwork & labels** | Label platform with a design, proof and release workflow, plus secure access to NAS storage | .NET · PostgreSQL · Next.js · SMB 3 |

<br>

## `~` services running

| Component | What's deployed | Measured |
|:--|:--|:--|
| **Backend architecture** | Go (Gin/GORM) · NestJS · .NET · Spring Boot · gRPC · REST · SOAP | 5+ client systems integrated, 60% less integration time |
| **Data layer** | MySQL/MariaDB · PostgreSQL · MongoDB · Redis | 50,000+ daily transactions @ 99.9% uptime |
| **Performance** | Query tuning · stored procedures · indexing · caching | 6s → 2s on BI report retrieval |
| **Real-time & IoT** | RabbitMQ · MQTT · WebSocket · RFID (Chainway, Zebra) | 75% lower latency, 200+ devices, 95% tracking accuracy |
| **Cloud & infra** | Kubernetes (k3s) · Docker · Nginx · Linux · AWS | self-managed cluster, GitOps delivery |
| **Mobile** | Flutter | 2,000+ daily active users |

<br>

## `~` how I deliver

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="How I deliver: discover, analyze, design, build, deploy, support, then feedback starts the next round">
</picture>

| Step | What I do |
|:--|:--|
| **Discover** | Sit with the factory, planning, finance or customer team that has the problem |
| **Analyze** | Map how the work runs today and find where time or data gets lost |
| **Design** | Agree the requirements and scope the smallest solution that fixes it |
| **Build** | Ship small, working pieces and review them with the people who will use them |
| **Deploy** | Release with Docker and CI/CD pipelines, and check it works in production |
| **Support** | Train users, fix production issues and feed what I learn into the next round |

<details>
<summary><b>How I deploy on my own cluster</b></summary>
<br>

Everything in [`k8s-config`](https://github.com/ThimiraSadeesha/k8s-config) is the source of truth for what runs in `dev` and `prod`. Push to a branch, GitHub Actions builds the image to GHCR → CI writes the new tag into the matching Kustomize overlay → the overlay is applied. Production waits behind a required reviewer.

- **Kustomize** base with `dev` / `prod` overlays
- **Least-privilege CI RBAC**: a service account scoped to one namespace that cannot read secrets, delete resources, or reach other namespaces
- **Network policies**, per-namespace resource quotas and limit ranges
- **Automated TLS** via cert-manager cluster issuer
- **Monitoring**: Grafana + VictoriaMetrics, node-exporter, kube-state-metrics

</details>

<br>

## `~` featured builds

<p align="center">
  <a href="https://github.com/ThimiraSadeesha/aws-simulation"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-cloudsim-dark.svg"><img width="49%" src="assets/card-cloudsim-light.svg" alt="CloudSim: Local AWS-style cloud training simulator with IAM, VPC networking and guided labs"></picture></a>
  <a href="https://pocket.auren.rest/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pocket-dark.svg"><img width="49%" src="assets/card-pocket-light.svg" alt="Pocket: Free monthly budget planner that shows what you really saved"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/ThimiraSadeesha/repliq-db-cli"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-repliq-db-dark.svg"><img width="49%" src="assets/card-repliq-db-light.svg" alt="Repliq DB: CLI that backs up and copies whole MySQL databases, on npm and Homebrew"></picture></a>
  <a href="https://github.com/ThimiraSadeesha/zent-app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-zent-dark.svg"><img width="49%" src="assets/card-zent-light.svg" alt="Zent: Watch Linux servers and manage their Docker containers over SSH"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/ThimiraSadeesha/k8s-config"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-k8s-config-dark.svg"><img width="49%" src="assets/card-k8s-config-light.svg" alt="K3s cluster: Source of truth for the Kubernetes cluster I run myself"></picture></a>
  <a href="https://github.com/ThimiraSadeesha/lumilogger"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-lumilogger-dark.svg"><img width="49%" src="assets/card-lumilogger-light.svg" alt="Lumi Logger: Small TypeScript logging library for Node.js, published on npm"></picture></a>
</p>

**CloudSim**: an AWS-style cloud simulation and training platform. Go backend with a full IAM policy engine (explicit Deny > Allow > implicit deny), a Rust `tokio`/`axum` simulation engine running lifecycle state machines, an event bus and network/load-balancer/auto-scaling simulation, a Next.js console and an AWS-CLI-style Go CLI. Simulates EC2, VPC, IAM/STS, S3, ELB, Auto Scaling, CloudWatch, SQS, SNS and DynamoDB, with guided labs validated against live simulator state. Covered by Go race tests, Rust criterion benchmarks, Vitest, Playwright e2e and a full-stack system test for restart and engine-failure recovery.

**[Pocket](https://pocket.auren.rest/)**: a free monthly budget planner, live now. It works out what you really saved, splits spending into needs and wants, spreads big bills over the months before they are due, and imports your Excel budget. Built with Next.js, Supabase and MariaDB.

<details>
<summary><b>More from the workshop</b></summary>
<br>

| Repo | What it is |
|:--|:--|
| [`n8n-automations`](https://github.com/ThimiraSadeesha/n8n-automations) | AI recruitment workflow: LLM screening, calendar scheduling, Airtable logging |
| [`nodejs-k8s`](https://github.com/ThimiraSadeesha/nodejs-k8s) | Node.js deployment and orchestration on Kubernetes |
| [`postgres-replication-docker`](https://github.com/ThimiraSadeesha/postgres-replication-docker) | PostgreSQL primary/replica replication with Docker |
| [`my-portfolio`](https://github.com/ThimiraSadeesha/my-portfolio) | sadeesha.me |

Both **Repliq DB** and **Lumi Logger** are published on npm.

</details>

<br>

## `~` toolbox

<table align="center">
<tr>
  <td align="right"><b>Languages</b></td>
  <td><img src="https://skillicons.dev/icons?i=go,ts,rust,java,py,dart,cs&perline=11" height="38" alt="Go, TypeScript, Rust, Java, Python, Dart, C#"></td>
</tr>
<tr>
  <td align="right"><b>Backend</b></td>
  <td><img src="https://skillicons.dev/icons?i=nestjs,nodejs,dotnet,spring,fastapi,flask,graphql&perline=11" height="38" alt="NestJS, Node.js, .NET, Spring Boot, FastAPI, Flask, GraphQL"></td>
</tr>
<tr>
  <td align="right"><b>Frontend &amp; mobile</b></td>
  <td><img src="https://skillicons.dev/icons?i=nextjs,react,angular,vue,flutter,tailwind&perline=11" height="38" alt="Next.js, React, Angular, Vue, Flutter, Tailwind"></td>
</tr>
<tr>
  <td align="right"><b>Data &amp; messaging</b></td>
  <td><img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,redis,rabbitmq,sqlite,neo4j&perline=11" height="38" alt="MySQL, PostgreSQL, MongoDB, Redis, RabbitMQ, SQLite, Neo4j"></td>
</tr>
<tr>
  <td align="right"><b>Cloud &amp; DevOps</b></td>
  <td><img src="https://skillicons.dev/icons?i=kubernetes,docker,aws,nginx,linux,githubactions,grafana,prometheus&perline=11" height="38" alt="Kubernetes, Docker, AWS, Nginx, Linux, GitHub Actions, Grafana, Prometheus"></td>
</tr>
</table>

<p align="center">
  <sub>Also: ERP · MES · SAP/SOAP integration · gRPC · MQTT · Kustomize · k3s · GHCR · VictoriaMetrics · Frappe/ERPNext · n8n · RFID (Chainway &amp; Zebra SDKs) · Postman · Jira</sub>
</p>

<br>

## `~` writing

- [**I Built a Web Server From Scratch in Go**](https://www.linkedin.com/pulse/i-built-web-server-from-scratch-go-here-what-actually-sadeesha-w00oc/): what actually happens beneath an HTTP framework
- [**Monorepos Explained: The Smart Way Big Tech Manages Millions of Lines of Code**](https://www.linkedin.com/pulse/monorepos-explained-smart-way-big-tech-manages-lines-code-sadeesha-f3kec/): monorepo architecture and tooling, for a general engineering audience

<br>

## `~` credentials

<p align="center">
  <img src="https://img.shields.io/badge/Certifications-Go%20·%20Docker%20·%20Neo4j%20·%20Postman-10b981?style=flat-square" alt="Certifications">
  <img src="https://img.shields.io/badge/In%20progress-AWS%20Cloud%20Practitioner-f59e0b?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS in progress">
  <img src="https://img.shields.io/badge/B.IT-University%20of%20Moratuwa-059669?style=flat-square" alt="University of Moratuwa">
</p>

<br>

## `~` currently

```
▸ building manufacturing, label and integration platforms at Maxim Impressions
▸ going deeper on Go, distributed systems and cloud-native architecture
▸ extending CloudSim: Lambda, RDS and CloudFormation are still 501 Not Implemented
▸ working toward AWS Certified Cloud Practitioner
```

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="Built in Colombo, open to remote, hybrid and relocation">
</picture>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ThimiraSadeesha&style=flat-square&color=10b981&label=profile+views" alt="Profile views">
</p>
