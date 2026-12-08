<div align="center">

# 🪐 TaskOrbit v2 — Future Edition

**Mission Control for your day.**

A futuristic todo app with priorities, categories, due dates, live stats, search and a dark space theme,
running on **AWS ECS Fargate** with its image stored in **Amazon ECR**.





</div>

> Built from the original TaskOrbit project, rebuilt with an advanced future UI and a complete,
> production-shaped deploy path.
> Hosting guide: [`DEPLOY.md`](DEPLOY.md) · How it fits together: [`ARCHITECTURE.md`](ARCHITECTURE.md)

---

## 📑 Table of contents

- [Overview](#-overview)
- [Features](#-features)
- [Quick start](#-quick-start)
- [API reference](#-api-reference)
- [Deploy to AWS](#%EF%B8%8F-deploy-to-aws-ecr--ecs)
- [CI/CD](#-cicd--pick-one)
- [Project layout](#-project-layout)
- [Troubleshooting](#-troubleshooting)
- [Important notes](#%EF%B8%8F-important-notes)
- [Author](#-author)

---

## 🔭 Overview

```
Browser ──► ALB (:80) ──► ECS Fargate tasks (:8000) ◄── image from ECR
                                   ▲
   GitHub Actions / Jenkins / Azure: test → scan → build → push ECR → deploy ECS
```

| Layer | Detail |
|---|---|
| Frontend | Plain HTML, CSS and JS served by Express. No build step, no framework |
| Backend | Express 4, single file `app.js`, REST API |
| Container | `node:20-alpine`, multi-stage, non-root user, built-in health check |
| Hosting | ECS Fargate (2 tasks) behind an Application Load Balancer |
| Registry | Amazon ECR |
| Infra as code | Terraform (VPC, ALB, ECR, ECS, IAM, CloudWatch) |

---

## ✨ Features

**The future UI**

- **Space theme by default**: animated starfield, aurora glow, glassmorphism cards, orbiting planet logo
- **Progress ring**: live completion ring plus a plain-words status ("3 missions in orbit, 60% complete")
- **Due-date intelligence**: "Due today", "Due tomorrow", "Due in 3d", and red **Overdue · 2d late** badges
- **Priority pills**: Low / Medium / High, colour-coded at a glance
- **Category chips**: built automatically from your tasks; tap to filter, tap again to clear
- **Sorting**: newest, due date or priority
- **Toasts**: "🚀 Mission launched!", "✅ Mission complete!"
- **Keyboard shortcuts**: `/` to search, `N` for a new task
- **Light theme**: switch with the ☀️ / 🌙 button
- **Live deploy badge**: the footer shows version, Node.js runtime and uptime from `/api/meta`

No build step, so the Docker image stays small and fast.

---

## 🚀 Quick start

**Requirements:** Node.js 20+ (Docker optional)

```bash
npm install && npm test
npm start                     # http://localhost:8000
```

Or with Docker:

```bash
docker compose up --build     # http://localhost:8000
```

---

## 🔌 API reference

| Method | Path | Notes |
|---|---|---|
| `GET` | `/health` | ALB / ECS health check |
| `GET` | `/api/meta` | name, version, runtime, region, uptime |
| `GET` | `/api/todos?status=active\|done&category=&q=` | list / filter / search |
| `POST` | `/api/todos` | body: `{title, priority, category, due}` |
| `PUT` | `/api/todos/:id` | partial update |
| `DELETE` | `/api/todos/:id` | delete one |
| `DELETE` | `/api/todos?completed=true` | clear all completed |
| `GET` | `/api/stats` | totals, overdue, completion % |

Quick test:

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Ship to ECS","priority":"high"}'
```

---

## ☁️ Deploy to AWS (ECR + ECS)

Full step-by-step guide: [`DEPLOY.md`](DEPLOY.md). Short version:

```bash
# 1. Infrastructure first (VPC, ALB, ECR, ECS cluster/service, IAM, logs)
cd terraform && terraform init && terraform apply -target=aws_ecr_repository.app

# 2. Push the first image
cd .. && ./scripts/push-image.sh

# 3. Create the rest and open the app
cd terraform && terraform apply
terraform output alb_url
```

Every deploy after that: `./scripts/deploy.sh`, or let CI/CD do it.

**Public ECR option:** if you use a public ECR repository in `us-east-1` instead of the default private
one in `ap-south-1`, follow *Path C* in [`DEPLOY.md`](DEPLOY.md) and point the task definition's `image`
at your public URI. Pick one path and stick to it.

**Ports:** the app listens on **8000** everywhere (container, health check, ALB target group, security group).

**Tear down:**

```bash
cd terraform && terraform destroy
```

---

## 🔁 CI/CD — pick one

| Tool | File | What it does |
|---|---|---|
| **GitHub Actions** | `.github/workflows/deploy.yml` | test → Trivy scan → build → push ECR → deploy ECS. Secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_ACCOUNT_ID` |
| **Jenkins** | `Jenkinsfile` (simple) or `DevSecOps/Jenkinsfile` (SonarQube + OWASP + Trivy) | Credentials: `aws-creds` (access key/secret) and `aws-account-id` (secret text) |
| **Azure DevOps** | `azure-pipelines.yml` | Define the AWS values as secret pipeline variables |

---

## 📁 Project layout

```
taskorbit/
├── app.js                   # Express app + REST API
├── views/index.html         # Future UI: space theme, progress ring, orbit logo
├── public/style.css         # Glassmorphism + starfield + aurora theme
├── public/app.js            # Filters, chips, sort, toasts, shortcuts
├── test.js                  # Node test suite (health, meta, CRUD, validation)
├── Dockerfile               # Multi-stage Node 20 Alpine, non-root, healthcheck
├── docker-compose.yaml      # Local run with healthcheck + named volume
├── ecs/task-definition.json # Fargate task definition (with container health check)
├── terraform/               # VPC, ALB, ECR, ECS service, IAM, CloudWatch logs
├── scripts/                 # push-image.sh (first push) + deploy.sh (redeploy)
├── .github/workflows/       # GitHub Actions: test → scan → ECR → ECS
├── Jenkinsfile              # Jenkins pipeline
├── DevSecOps/Jenkinsfile    # SonarQube + OWASP + Trivy pipeline
├── azure-pipelines.yml      # Azure DevOps pipeline
├── sonar-project.properties
├── DEPLOY.md                # Step-by-step hosting guide
└── ARCHITECTURE.md          # Diagram, data flow, costs, future roadmap
```

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `failed to solve: no build stage in current context` | `LABEL` lines placed above the first `FROM` in the Dockerfile | Put `LABEL` lines after a `FROM` line (inside a stage) |
| ALB returns 503 | Tasks not healthy yet, or no image pushed | Wait 1–2 minutes; confirm the image exists in ECR |
| Health check failing | App not listening on 8000 | Check that `PORT` is 8000 and `/health` responds |
| Push says unauthorized | ECR login expired | Run the `aws ecr get-login-password ... \| docker login ...` command again |
| Old version still serving | New deployment not picked up | `aws ecs update-service --force-new-deployment` |

---

## ⚠️ Important notes

- **Data is ephemeral.** Todos are stored in a JSON file inside the container, so they are per-task and lost on redeploy.
  For real persistence, move `load()` / `save()` in `app.js` to DynamoDB or RDS and add permissions to
  `taskorbit-ecs-task-role`. See the roadmap in [`ARCHITECTURE.md`](ARCHITECTURE.md).
- **Public subnets.** Tasks run in public subnets with public IPs to avoid NAT Gateway cost. For production, use
  private subnets with NAT / VPC endpoints and HTTPS (ACM certificate on the ALB).
- **Terraform and task definitions.** The ECS service ignores `task_definition` changes because CI/CD registers new revisions.
- **Cost.** ALB + 2 Fargate tasks run roughly a few dollars per day. Destroy the stack when you're done.

---

## 📄 License

Released under the MIT License. See [`LICENSE`](LICENSE).

---

## 👤 Author

**Kamalnath GK**
GitHub: [@KAMAL4264](https://github.com/KAMAL4264)
