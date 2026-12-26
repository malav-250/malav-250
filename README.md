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

I'm a software engineer in Boston building backend services and the
infrastructure they run on — durable event processing, distributed task
execution, and AWS infrastructure in Terraform. Most recently a Software
Engineer Co-op at Crewasis in New York, and before that thirteen months as a
Software Developer Intern at Tatvasoft. My graduate studies at Northeastern
University are in Software Engineering Systems.

---

## Featured projects

### [Event-Sourced AI Agent Operations Platform](https://github.com/malav-250/agent-operations-platform)

The reliability layer an agent platform needs underneath it. An event with a registered
schema is validated *before* the append; unregistered topics pass in the default
permissive mode and are rejected in strict mode. Completion is tracked per `(handler, event)`, so one failed event
can be re-offered to the handler that missed it instead of replaying the stream.
Scheduled-task claims carry a generation: a commit from an expired claim is
refused by the database in the same transaction as the state write — fencing the
*commitment*, not the execution. Promotion is gated on governance and policy
decisions plus SHA-256 evidence verification.

**43 registered event schemas · 237 regression tests · 10 demonstrations ·
4 reproducible experiments · zero runtime dependencies** — at the
[v0.1.0](https://github.com/malav-250/agent-operations-platform/releases/tag/v0.1.0)
release.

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

`Connection.channel(timeout=...)` leaked a channel when the wait timed out: the
client gave up while the broker had already opened the channel, leaving it
allocated with no handle. The PR closes the channel on that path and tightens the
open-timeout regression tests. Filed against maintainer issue
[#1903](https://github.com/pika/pika/issues/1903); milestone 1.6.0, CI green, no
formal review yet.

---

## Also built

**Distributed GPU Training Pipeline** — a two-person graduate project on making
video training tractable. Surveillance footage is sampled through ResNet-50 into
an HDF5 feature store, so training streams tensors instead of decoding MP4.
Preprocessing parallelises to 5.95× on 8 workers; DDP reached 1.41× and FSDP
1.65× at 3 GPUs against a single-GPU baseline.
`PyTorch` · `DDP / FSDP` · `NCCL` · `HDF5`
— [Case study](https://malavgajera.is-a.dev/projects/distributed-training-infra)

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

---

Open to full-time software engineering roles starting January 2027.
