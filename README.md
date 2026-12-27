<h1 align="center">Malav Gajera</h1>
<h3 align="center">Software Engineer · Backend Systems · Distributed Systems · Cloud &amp; AI Infrastructure</h3>

<p align="center">
  <a href="https://malavgajera.is-a.dev">Portfolio</a> ·
  <a href="https://malavgajera.is-a.dev/resume.pdf">Résumé</a> ·
  <a href="https://malavgajera.is-a.dev/blog">Technical writing</a> ·
  <a href="https://linkedin.com/in/malavgajera">LinkedIn</a> ·
  <a href="mailto:gajera.ma@northeastern.edu">Email</a>
</p>

---

I'm a software engineer based in Boston, focused on backend systems,
distributed computing, and cloud infrastructure. I've built production backend
services at Crewasis and Tatvasoft, and developed systems for durable event
processing, distributed task execution, and AI infrastructure. My graduate
studies at Northeastern University are in Software Engineering Systems.

**Open to full-time software engineering opportunities starting January 2027.**

---

## Featured projects

### [Event-Sourced AI Agent Operations Platform](https://github.com/malav-250/agent-operations-platform)

Built an event-sourced Python runtime for reliable AI agent operations, with
durable event persistence, per-handler recovery, and generation-fenced
task-state transitions. The platform enforces policy-gated deployments through
scoped approvals and SHA-256 evidence verification.

At the [v0.1.0](https://github.com/malav-250/agent-operations-platform/releases/tag/v0.1.0)
release: **43 registered event schemas · 237 regression tests · 10 demonstrations ·
4 reproducible engineering experiments · zero third-party runtime dependencies**.

`Python` · `asyncio` · `SQLite (WAL)` · `Event sourcing` · `unittest`
— [Case study](https://malavgajera.is-a.dev/projects/agent-operations-platform)
· [Design write-up](https://malavgajera.is-a.dev/blog/a-lease-that-expires-is-not-a-lock)

### [Distributed Task Queue & Workflow Engine](https://github.com/malav-250/distributed-task-queue)

A task queue built around failure handling. A failing task is classified in
Celery's `on_failure` hook, written to PostgreSQL as `DEAD_LETTERED` and
forwarded to a dedicated queue — dead-lettering in the application rather than
the broker, so the failure queue is ordinary SQL and replay runs from the
database. A PostgreSQL unique constraint enforces idempotency keys, with retries
gated on a completion marker written after the task body returns. Redis backs a
three-state circuit breaker over a sliding failure-ratio window.

`Python` · `Celery` · `RabbitMQ` · `Redis` · `PostgreSQL` · `Terraform`
— [Case study](https://malavgajera.is-a.dev/projects/distributed-task-queue)
· [Why not a DLX](https://malavgajera.is-a.dev/blog/dead-letter-routing)

### [Resilient Cloud Deployment Platform](https://github.com/malav-250/cloud-tf-aws-infra)

A full AWS topology as code across three repositories: a FastAPI service, the
Terraform infrastructure, and serverless email verification. Application
artifacts are immutable Packer-baked AMIs, and a release rolls out through an
Auto Scaling Group instance refresh with a minimum-healthy-percentage floor,
advancing only as new instances pass load-balancer health checks. GitHub Actions
validates the Terraform and builds the AMI.

`AWS` · `Terraform` · `Packer` · `EC2 / ASG / ALB` · `RDS` · `Lambda`
— [Application](https://github.com/malav-250/cloud-webapp)
· [Serverless](https://github.com/malav-250/cloud-serverless)
· [Case study](https://malavgajera.is-a.dev/projects/cloud-native-app)

---

## Open source

**[pika](https://github.com/pika/pika) · [PR #1934](https://github.com/pika/pika/pull/1934) — open**

Contributed a channel lifecycle and resource-cleanup fix to pika, the Python
RabbitMQ client. `Connection.channel(timeout=...)` leaked a channel when the
timeout expired before the channel opened — the pending channel stayed
allocated against the negotiated `channel_max` with no handle to close it. The
pull request closes it on that path and adds regression tests for the failure
path. Filed against maintainer issue
[#1903](https://github.com/pika/pika/issues/1903).

---

## Also built

**Distributed GPU Training Pipeline** — a two-person graduate project on parallel
video preprocessing and distributed model training. Surveillance footage is sampled
through ResNet-50 into an HDF5 feature store, so training streams tensors instead of
decoding MP4. PyTorch DDP and FSDP benchmarks reached 1.41× and approximately 1.65×
at three GPUs against their single-GPU baselines.
`PyTorch` · `DDP / FSDP` · `NCCL` · `HDF5`
— [Case study](https://malavgajera.is-a.dev/projects/distributed-training-infra)
· [Documentation](https://github.com/malav-250/distributed-training-pipeline)

**[Vehicle Rental & Booking Platform](https://github.com/malav-250/transportation-platform)**
— a five-person graduate project: a layered Spring Boot backend over PostgreSQL
with a Next.js frontend, 44 Java classes across controller, service, repository
and model packages. I built the login endpoint, the Command pattern behind
booking actions, the admin vehicle-management UI, and an NLP chatbot.
`Java` · `Spring Boot` · `Spring Data JPA` · `PostgreSQL`
— [Case study](https://malavgajera.is-a.dev/projects/transportation-platform)

---

## Technical writing

- **[A lease that expires is not a lock](https://malavgajera.is-a.dev/blog/a-lease-that-expires-is-not-a-lock)** — exclusive execution and exclusive commitment are different problems; which one fencing actually solves.
- **[When the code is real and the description isn't](https://malavgajera.is-a.dev/blog/architectural-hallucination)** — the hallucination that fails *open*: every component real, the code working, the architecture never built.
- **[Dead-lettering without a Dead Letter Exchange](https://malavgajera.is-a.dev/blog/dead-letter-routing)** — what you give up by moving dead-letter routing out of the broker.

---

## Technical skills

- **Languages & OS** — Python, Java, C#, SQL, TypeScript, Bash, Linux
- **Frameworks & APIs** — FastAPI, Django, ASP.NET Core, Spring Boot, React
- **Data & distributed systems** — PostgreSQL, SQL Server, Redis, SQLite (WAL), Celery, RabbitMQ, event sourcing
- **Cloud & infrastructure** — AWS (EC2, ECS Fargate, Lambda, RDS, S3, ALB, IAM, KMS), Terraform, Packer, Docker, GitHub Actions
- **Testing & observability** — unittest, Pytest, xUnit, Prometheus, Grafana, CloudWatch, structured logging
