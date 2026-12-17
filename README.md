# KisanMandi

A farm produce marketplace that shows farmers what their crop is worth before they sell.

> Galgotias University · .NET Full Stack capstone · Build, Understand, Defend

## Contents

- [Start here](#start-here)
- [Words you will see](#words-you-will-see)
- [The problem](#the-problem)
- [What you will build](#what-you-will-build)
- [The final demo as a story](#the-final-demo-as-a-story)
- [Why not just ask a chatbot?](#why-not-just-ask-a-chatbot)
- [The big picture](#the-big-picture)
- [One request, step by step](#one-request-step-by-step)
- [AI in this project](#ai-in-this-project)
- [Tech stack](#tech-stack)
- [Your first day](#your-first-day)
- [Solution structure](#solution-structure)
- [How you work on an issue](#how-you-work-on-an-issue)
- [The road: 8 milestones](#the-road-8-milestones)
- [Your pod's variant](#your-pods-variant)
- [Explore ideas](#explore-ideas)
- [Documents](#documents)
- [Course coverage](#course-coverage)

---

## Start here

- This repo holds your pod's capstone project: **KisanMandi**.
- Your pod builds it in 8 milestones, about one week each.
- Read this README first. It explains the words, the parts and your first day.
- Then read `POD_GUIDE.md` for roles and `CONTRIBUTING.md` for the PR rules.
- Then open issue #1 with your whole pod.

## Words you will see

- The word **project** has two meanings here. The table keeps them apart.

| Word | What it means | In this repo |
|---|---|---|
| Capstone project | The whole product your pod builds in 8 milestones | KisanMandi |
| Repo (repository) | The GitHub folder that holds all code, docs and issues | `kisanmandi-pod-b` |
| Pod | Your team of 4 or 5 students. The pod shares this repo | Pod B |
| Solution | One `.sln` file that lists every .NET project | `KisanMandi.sln` |
| .NET project | One folder with a `.csproj` file. It builds one part of the system | `src/KisanMandi.Api` |
| Layer | A group of .NET projects with one job, such as rules or database | Domain, Application, Infrastructure, Api |
| Issue | One task with a why, steps, files, tests and a done list | #1 to #38 |
| Milestone | A group of issues for one week, with a Q&A at the end | M1 to M8 |
| Branch | Your own line of work. It keeps `dev` safe until review | `feature/issue-4-domain-model` |
| PR (pull request) | Your request to merge a branch into `dev` | Opened on GitHub |
| CI | GitHub Actions builds and tests every PR | The green or red check |
| Maintainer | The person who reviews and merges PRs | Faculty, later a student co-maintainer too |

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

## The final demo as a story

- At the end, your pod shows the panel this story:

1. A farmer types "20 quintal pyaz grade A Nashik" and checks the filled listing.
2. The price panel shows the fair range and a plain explanation.
3. Two buyers bid at the same moment. One gets a clear 409.
4. The farmer accepts the best bid.
5. OrderService creates the order from the event.

## Why not just ask a chatbot?

- A chatbot does not know today's mandi price in Bulandshahr.
- A chatbot cannot hold a farmer's bids or stop two buyers winning the same lot.
- KisanMandi stores every price and bid. The database and API enforce the rules.
- The team trains the price model on its own data.
- The LLM only helps with wording. Every number comes from the database or the model.

---

## The big picture

```mermaid
flowchart LR
  U0(["Farmer"]) --> Web
  U1(["Buyer"]) --> Web
  U2(["Admin"]) --> Web
  Web["Angular web app"] --> GW["YARP gateway"]
  GW --> Api["KisanMandi.Api"]
  GW --> Svc["KisanMandi.OrderService"]
  Api --> SQL[("SQL Server")]
  Api -- events --> MQ[["RabbitMQ"]] --> Svc
  Svc --> SQL2[("OrderService database")]
  Api --> ML["trained ML.NET models"]
  Api --> LLM["LLM through IChatClient"]
```

- **Users** (Farmer, Buyer, Admin) open the Angular app in a browser.
- **The gateway** is the one front door. It sends each call to the right service.
- **KisanMandi.Api** holds most features. It saves data in SQL Server.
- **KisanMandi.OrderService** is a separate service. It gets events through RabbitMQ.
- **Trained models** give numbers. **The LLM** helps only with words.

## One request, step by step

- This is the main path through the system. The end-to-end issue builds it.

1. The user starts at the listing form.
2. The call reaches `ListingsController`.
3. The listing service runs the rules.
4. EF Core and SQL Server save the change.
5. The answer goes back to the farmer dashboard.

```mermaid
sequenceDiagram
  participant U as Farmer
  participant W as the listing form
  participant A as ListingsController
  participant S as the listing service
  participant D as EF Core and SQL Server
  U->>W: fill and submit
  W->>A: HTTP call with JWT
  A->>S: call the use case
  S->>D: save
  D-->>S: saved
  S-->>A: result
  A-->>W: 201 Created
  W-->>U: show the result
```

## AI in this project

| Feature | Approach | Why this approach |
|---|---|---|
| Fair price range | Trained: ML.NET regression (FastTree) | Numbers must be repeatable and easy to explain |
| 4-week price trend | Trained: ML.NET time-series (SSA) | Classic forecasting that runs offline |
| Listing from a sentence | AI call: LLM fills the form in English and Hindi | LLMs handle language well |
| Price explanation | AI call: LLM may use only the numbers it receives | A plain sentence helps farmers |
| Produce photo grading (explore) | Pre-trained ONNX model run locally | Optional extra |

- **Trained model:** you train it on data with ML.NET. It gives numbers, ranges and labels.
- **LLM call:** a language model turns words into fields or writes a sentence.
- The LLM provider is a setting: Ollama (local and free), Azure OpenAI, OpenAI or a fake client.
- Tests and CI use the fake client. They need no key.
- Numbers come from the database or a trained model. The LLM never makes up a number.
- `AI_GUIDE.md` explains the models, the LLM calls and the AI-native UX rules.

```mermaid
flowchart LR
  Q{"What does the feature need?"} -- a number or a label --> M["trained ML.NET model"]
  Q -- words --> L["LLM call"] --> C["your code checks the reply"]
```

## Tech stack

| Layer | Tools | What it does for you |
|---|---|---|
| Backend API | ASP.NET Core Web API on .NET 10 (LTS), controllers, Razor admin pages | Answers every request from the app |
| Data | SQL Server 2022, EF Core, migrations, views, stored procedures | Stores data and keeps it correct |
| Validation and errors | FluentValidation, ProblemDetails, global exception middleware | Rejects bad input with clear messages |
| Auth | JWT access tokens, refresh tokens, role and resource policies | Knows who you are and what you may do |
| Logging | Serilog with correlation ids | Records what happened, so you can find bugs |
| Messaging | RabbitMQ | Carries messages between services |
| Gateway | YARP reverse proxy | One front door for all services |
| Machine learning | ML.NET, Microsoft.Extensions.ML | Trains and runs your own models in C# |
| LLM | Microsoft.Extensions.AI (`IChatClient`) | Calls a language model for words, never numbers |
| Frontend | Angular 22, TypeScript, RxJS, signals, Bootstrap 5 | The screens users see on phone and laptop |
| Tests | xUnit, Moq, WebApplicationFactory, Testcontainers, Jasmine, Karma | Prove the code works, on every PR |
| Quality | dotnet format, SonarCloud or SonarQube, coverlet | Check style, coverage and risky code |
| DevOps | Docker, Docker Compose, GitHub Actions, GHCR, Kubernetes (kind or minikube) | Build, ship and run the system the same way everywhere |
| Cloud (design only) | Azure | Where the system would run for real users |

---

## Your first day

1. **Install the tools**
   - Git, the .NET 10 SDK, Node.js 22 LTS and Docker Desktop.
   - Check with `dotnet --version`, `node --version` and `docker --version`.
2. **Get the code**
   - Run the clone commands below.
   - You should see the solution file and the `src` folder.
3. **Create your settings**
   - Copy `.env.example` to `.env`.
   - `.env` holds local passwords. Git never commits it.
4. **Start the databases**
   - Docker starts SQL Server, RabbitMQ and Ollama.
   - Wait until `docker compose ps` shows `healthy`.
5. **Build and test**
   - `dotnet build` should end with `0 Warning(s)` and `0 Error(s)`.
   - `dotnet test` should show every test as passed.
6. **Run the API**
   - Open http://localhost:5080/swagger.
   - You should see the Swagger page.
7. **Run the web app**
   - Open http://localhost:4200.
   - You should see the Angular start page.
8. **Pick your first issue**
   - Open the Issues tab. Start with #1 as a pod.
   - Read `CONTRIBUTING.md` before your first PR.

```bash
git clone https://github.com/gu-code-dev/kisanmandi-pod-b.git
cd kisanmandi-pod-b
cp .env.example .env                    # set local passwords

docker compose --profile infra up -d    # SQL Server, RabbitMQ, Ollama
docker compose ps                       # wait for "healthy"
dotnet build                            # expect 0 warnings, 0 errors
dotnet test                             # expect all tests passed

dotnet run --project src/KisanMandi.Api        # terminal 1: http://localhost:5080/swagger

cd web/kisanmandi-web                       # terminal 2
npm ci
npx ng serve                            # http://localhost:4200
```

- The repo starts as a scaffold.
- Every .NET project exists, builds and passes its first tests.
- The issues add the features, one milestone at a time.
- The Compose `full` profile works after you add the Dockerfiles.
- `DEVELOPMENT_GUIDE.md` has the full setup and fixes for common problems.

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

- Each folder under `src/`, `tests/` and `tools/` is one **.NET project** with a `.csproj` file.
- The table shows the job of each one and what it may reference.

| .NET project | Its job | What goes inside | May reference |
|---|---|---|---|
| `KisanMandi.Domain` | The business rules | Entities, value objects, enums, rules, events | Nothing |
| `KisanMandi.Application` | The use cases | Services, DTOs, validators, interfaces | Domain |
| `KisanMandi.Infrastructure` | Talks to the outside world | EF Core, repositories, RabbitMQ, ML and LLM clients | Application, ML |
| `KisanMandi.Api` | Answers HTTP requests | Controllers, middleware, auth, Razor admin pages | Application, Infrastructure |
| `KisanMandi.OrderService` | Order service (reads events, tracks orders) | Message handlers, its own DbContext | Domain |
| `KisanMandi.Gateway` | The single front door | YARP routes and clusters | Nothing |
| `KisanMandi.ML` | Model input and output shapes | Input and output classes | Nothing |
| `KisanMandi.ML.Trainer` | Trains and checks the models | Training commands, metrics, the quality gate | ML |
| `KisanMandi.DataGen` | Makes and imports data | Import and generate commands | Domain |
| `KisanMandi.UnitTests` | Fast tests with no database | xUnit and Moq tests | Domain, Application |
| `KisanMandi.IntegrationTests` | Tests with a real API and database | WebApplicationFactory and Testcontainers tests | Api |

```mermaid
flowchart TB
  Api["KisanMandi.Api"] --> App["KisanMandi.Application"]
  Api --> Infra["KisanMandi.Infrastructure"]
  Infra --> App
  App --> Dom["KisanMandi.Domain"]
  Infra --> MLp["KisanMandi.ML"]
  Trainer["KisanMandi.ML.Trainer"] --> MLp
  Svc["KisanMandi.OrderService"] --> Dom
```

- Arrows point from the user to the used .NET project.
- `KisanMandi.Domain` has no arrows out. It must stay free of EF Core, HTTP and other .NET projects.

---

## How you work on an issue

```mermaid
flowchart LR
  A["Pick an issue"] --> B["Create a branch from dev"]
  B --> C["Code + tests"] --> D["Run build, format, tests"]
  D --> E["Open a PR to dev"] --> F{"CI green?"}
  F -- no --> C
  F -- yes --> G["Maintainer reviews"] --> H{"Changes asked?"}
  H -- yes --> C
  H -- no --> I["Merge into dev"] --> J["Close the issue"]
```

1. Assign the issue to yourself on GitHub.
2. Create the branch named in the issue: `git switch dev && git pull && git switch -c <branch>`.
3. Write the code and the tests. Commit in small steps.
4. Run `dotnet build`, `dotnet format` and `dotnet test` before you push.
5. Open a PR to `dev`. Write `Closes #<number>` in the description.
6. Fix any red CI check and any review comment.
7. The maintainer merges. GitHub closes the issue.

## The road: 8 milestones

```mermaid
flowchart LR
  M1["M1 Scaffold"] --> M2["M2 Database"] --> M3["M3 REST API"] --> M4["M4 Security and tests"]
  M4 --> M5["M5 AI models"] --> M6["M6 Angular"] --> M7["M7 Integration and AI"] --> M8["M8 Production and demo"]
```

| Milestone | You build | You have at the end |
|---|---|---|
| M1 | Scaffold, Pipeline and Domain Model | A layered solution in Docker and CI, a marketplace domain model and three years of price history. |
| M2 | Database Design and Data | A clean schema for prices, listings and bids, with reports and a safe bid acceptance. |
| M3 | REST API | A documented marketplace API where only one highest bid can win. |
| M4 | Security, Testing, Logging and Clean Code | A secure, tested and observable backend that passes the quality gate. |
| M5 | AI I - Train and Serve the Models | A fair-price model and a 4-week forecast, served by the API and checked in CI. |
| M6 | Angular Front End | A responsive Angular app in English and Hindi, with live bidding. |
| M7 | Integration, Microservice and AI II | An order service on a queue, an AI-native listing assistant and a grounded price explainer. |
| M8 | Production Readiness and Demo | Images, CI/CD, local Kubernetes, a cloud plan, a security review and the final demo. |

- `MILESTONES.md` lists the acceptance criteria and defense questions for each milestone.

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
