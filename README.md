# KisanMandi

A farm produce marketplace that shows farmers what their crop is worth before they sell.

> Galgotias University · .NET Full Stack capstone · Build, Understand, Defend

## Contents

- [The problem](#the-problem)
- [What you will build](#what-you-will-build)
- [Why not just ask a chatbot?](#why-not-just-ask-a-chatbot)
- [AI in this project](#ai-in-this-project)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Solution structure](#solution-structure)
- [Your pod's variant](#your-pods-variant)
- [Explore ideas](#explore-ideas)
- [Documents](#documents)
- [Course coverage](#course-coverage)

---

## The problem

- Small farmers usually sell through middlemen.
- They rarely see what the same crop fetches in the next mandi.
- They lose a large part of the crop's value.
- KisanMandi shows mandi prices and predicts a fair price range with a model you train.
- Farmers list produce, and verified buyers bid on it safely.

## What you will build

- **Fair-price panel:** Recent mandi prices for a crop and district, with a 4-week trend.
- **AI price guidance:** A trained model suggests a fair price range for each listing.
- **Listings and bidding:** Farmers set a reserve price. Buyers bid. The farmer accepts the best bid.
- **Orders:** An accepted bid becomes an order with dispatch and delivery steps. The app simulates payments.
- **Listing assistant:** The farmer types a few words. An LLM fills the listing in English and Hindi.
- **Two languages:** The whole app works in English and Hindi.

## Why not just ask a chatbot?

- A chatbot does not know today's mandi price in Bulandshahr.
- A chatbot cannot hold a farmer's bids or stop two buyers winning the same lot.
- KisanMandi stores every price and bid. The database and API enforce the rules.
- The team trains the price model on its own data.
- The LLM only helps with wording. Every number comes from the database or the model.

---

## AI in this project

| Feature | Approach | Why this approach |
|---|---|---|
| Fair price range | Trained: ML.NET regression (FastTree) | Numbers must be repeatable and easy to explain |
| 4-week price trend | Trained: ML.NET time-series (SSA) | Classic forecasting that runs offline |
| Listing from a sentence | AI call: LLM fills the form in English and Hindi | LLMs handle language well |
| Price explanation | AI call: LLM may use only the numbers it receives | A plain sentence helps farmers |
| Produce photo grading (explore) | Pre-trained ONNX model run locally | Optional extra |

- The LLM provider is a setting: Ollama (local and free), Azure OpenAI, OpenAI or a fake client.
- Tests and CI use the fake client. They need no key.
- Numbers come from the database or a trained model. The LLM never makes up a number.
- `AI_GUIDE.md` explains the models, the LLM calls and the AI-native UX rules.

## Tech stack

| Layer | Tools |
|---|---|
| Backend API | ASP.NET Core Web API on .NET 10 (LTS), controllers, Razor admin pages |
| Data | SQL Server 2022, EF Core, migrations, views, stored procedures |
| Validation and errors | FluentValidation, ProblemDetails, global exception middleware |
| Auth | JWT access tokens, refresh tokens, role and resource policies |
| Logging | Serilog with correlation ids |
| Messaging | RabbitMQ |
| Gateway | YARP reverse proxy |
| Machine learning | ML.NET, Microsoft.Extensions.ML |
| LLM | Microsoft.Extensions.AI (`IChatClient`) |
| Frontend | Angular 22, TypeScript, RxJS, signals, Bootstrap 5 |
| Tests | xUnit, Moq, WebApplicationFactory, Testcontainers, Jasmine, Karma |
| Quality | dotnet format, SonarCloud or SonarQube, coverlet |
| DevOps | Docker, Docker Compose, GitHub Actions, GHCR, Kubernetes (kind or minikube) |
| Cloud (design only) | Azure |

---

## Quick start

```bash
git clone https://github.com/gu-code-dev/kisanmandi-pod-b.git
cd kisanmandi-pod-b
cp .env.example .env                    # set local passwords

docker compose --profile infra up -d    # SQL Server, RabbitMQ, Ollama
dotnet build
dotnet test

cd web/kisanmandi-web
npm ci
npx ng serve                            # http://localhost:4200
```

- The repo starts as a scaffold.
- Every project exists, builds and passes its first tests.
- The issues add the features, one milestone at a time.
- The Compose `full` profile works after you add the Dockerfiles.
- `DEVELOPMENT_GUIDE.md` has the full setup.

## Solution structure

```
KisanMandi.sln
src/
  KisanMandi.Domain/            entities, value objects, rules, events
  KisanMandi.Application/       services, DTOs, validators, interfaces
  KisanMandi.Infrastructure/    EF Core, repositories, RabbitMQ, ML and LLM clients
  KisanMandi.Api/               controllers, middleware, auth, Razor admin pages
  KisanMandi.OrderService/ order service (reads events, tracks orders)
  KisanMandi.Gateway/           YARP gateway
  KisanMandi.ML/                model input and output classes
  KisanMandi.ML.Trainer/        console app that trains and checks models
tools/KisanMandi.DataGen/       data importer and generator
tests/
  KisanMandi.UnitTests/
  KisanMandi.IntegrationTests/
web/kisanmandi-web/          Angular app
models/                  trained model files
data/                    sample data
deploy/k8s/              Kubernetes manifests
docs/                    plans, reviews and logs
```

---

## Your pod's variant

- This repository belongs to **Pod B**.
- Your variant: **Pooled listings**. Farmers in a producer organisation pool their produce. The winning bid splits by share.
- The other pod builds **Reverse auction** in its own repository.
- Both pods build the same core issues.

## Explore ideas

- **When:** Start only after faculty accept M6.
- **How many:** Pick at most two.

### Ideas

- Add Hindi voice input with the browser's speech API.
- Grade produce photos with a local ONNX model.
- Add a low-bandwidth mode for basic phones.
- Read live prices from the data.gov.in price API.

## Documents

| File | Use it for |
|---|---|
| `MILESTONES.md` | Key output, acceptance criteria and defense questions for each milestone |
| `POD_GUIDE.md` | Roles, ways of working, timeline and Q&A rules |
| `ISSUES_TRACKER.md` | All issues at a glance |
| `GITHUB_ISSUES.md` | Full text of each issue |
| `AI_GUIDE.md` | Trained models, LLM calls and AI-native UX rules |
| `CONTRIBUTING.md` | Branches, commits, PRs and coding rules |
| `DEVELOPMENT_GUIDE.md` | Setup and daily workflow |

## Course coverage

| Course modules | Where you use them |
|---|---|
| 1 to 2: C#, modern .NET | M1 domain model, data generator, async, LINQ, configuration |
| 3 to 4: Git, tooling | M1 branches, PR flow, CI, debugging exercises |
| 5: SQL | M2 schema, constraints, views, procedures, transactions, indexes |
| 6: ASP.NET Core, EF Core | M3 REST API, DTOs, versioning, concurrency, Razor admin |
| 7, 9, 10: Security, logging, SOLID | M4 JWT, policies, Serilog, patterns |
| 8: Testing | M4 onward, coverage gate in CI |
| 11 to 15: HTML, CSS, JS, TS, Angular | M6 Angular app and tests |
| 16 to 17: Integration, microservices | M7 end-to-end flow, OrderService, gateway |
| 18: Docker, CI/CD, Kubernetes | M1 Compose and CI, M8 images, CD and Kubernetes |
| 19: Cloud | M8 cloud plan and cost |
| 20: OWASP | M4 and M8 security review, including the LLM Top 10 |
| 21: AI | M5 model training, M7 LLM features and AI-native UX |
| 22: Agile | Board, standups, PR reviews and retros |
