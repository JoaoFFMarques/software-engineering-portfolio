# Software Engineering Portfolio — João Marques

**Backend engineering · Cloud-native applications · Enterprise integrations**

I am a software engineer at Amdocs, working on telecommunications SaaS within an international engineering team. This portfolio presents selected independent projects and the engineering decisions behind them. Proprietary source code and employer-confidential material are not included.

[GitHub profile](https://github.com/JoaoFFMarques) · [Game development portfolio](https://github.com/JoaoFFMarques/game-development-portfolio)

## Selected projects

| Project | Focus | Status |
|---|---|---|
| [UBS Finder](#ubs-finder) | Geospatial applications and APIs | Deployed demonstration |
| [Toca do Jota](#toca-do-jota) | Full-stack product engineering | Production application |
| [AgentForge](#agentforge) | Developer tooling and orchestration | Experimental |
| [SocialForge and LinkedIn Executor](#socialforge-and-linkedin-executor) | Reliable external integrations | LinkedIn validated; broader framework in development |
| [NASA Hackathon](#nasa-hackathon) | Mobile and conversational interfaces | Historical team project |
| [Bula](#bula) | Medication information application | Academic support project |

## UBS Finder

**Challenge:** Help users identify the public healthcare unit corresponding to their location in Brazil.

**Approach:** Separate the React/TypeScript map interface from backend services. Process geographic datasets, including KML, and combine address lookup with map visualisation. Use Firebase for cloud hosting and functions, and Express for HTTP services.

```mermaid
flowchart LR
  U[User] --> W[React map interface]
  W --> G[Geographic datasets / KML]
  W --> A[Express services]
  W --> M[Google Maps]
  A --> F[Firebase services]
```

**Engineering strengths:** Geospatial data handling, frontend/backend separation, API integration and cloud deployment.

**Stack:** TypeScript, React, Material UI, Google Maps, Express, Firebase.

**Role:** Independent developer. Deployed demonstration for Piracicaba; no usage metrics or official municipal endorsement are claimed.

<!-- visual-evidence:UBS Finder:start -->
### Live demonstration

[Open UBS Finder](https://ubs-finder.web.app/principal) — a deployed demonstration for Piracicaba, São Paulo, Brazil, rather than an official nationwide healthcare service.

| Postal code search | Map result |
|---|---|
| ![Postal code search](assets/ubs-finder/postal-code-search.webp) | ![Illustrative map result](assets/ubs-finder/map-result.webp) |

<details>
<summary>Validation and application scope</summary>

| Geocoding error feedback | Municipality validation |
|---|---|
| ![Geocoding error feedback](assets/ubs-finder/geocoding-error.webp) | ![Municipality validation](assets/ubs-finder/municipality-validation.webp) |

![About the demonstration](assets/ubs-finder/about.webp)

</details>

The screenshots illustrate the interface and its error feedback; they do not certify the accuracy of the displayed healthcare data.
<!-- visual-evidence:UBS Finder:end -->

## Toca do Jota

**Challenge:** Build a platform for publishing and organising original literary work, with separate editorial administration.

**Approach:** Maintain a public web application, an administration application and backend services. Organise the backend into application, domain, infrastructure, interface and middleware layers. Include input validation and automated testing support.

```mermaid
flowchart TD
  P[Public website] --> B[Backend services]
  A[Administration application] --> B
  B --> L[Application / domain layers]
  L --> I[Infrastructure]
  I --> F[Firebase]
```

**Scope:** Publications, categories, series, tags, content administration and subscription workflows.

**Engineering strengths:** Product ownership, separation of concerns, full-stack development and maintainability.

**Stack:** React, TypeScript, Material UI, Express, Firebase, Jest.

**Role:** Independent developer.

<!-- visual-evidence:Toca do Jota:start -->
### Live demonstration

[Open Toca do Jota](https://tocadojota.com.br/inicio)

#### Public-facing application

![Public website and featured content](assets/toca-do-jota/homepage.webp)

| Article reading interface | Content discovery cards |
|---|---|
| ![Article reading interface](assets/toca-do-jota/article-view.webp) | ![Content discovery cards](assets/toca-do-jota/content-catalog.webp) |

#### Content management system

| Administration dashboard | Content submission form and related links |
|---|---|
| ![Administration dashboard](assets/toca-do-jota/admin-dashboard.webp) | ![Content submission form](assets/toca-do-jota/content-editor.webp) |
<!-- visual-evidence:Toca do Jota:end -->

## AgentForge

**Challenge:** Coordinate software development workflows across multiple agents while managing execution boundaries and resource constraints.

**Approach:** A local TypeScript orchestration framework with task scheduling, Git worktree isolation, model routing, budget management, execution recovery and cross-review workflows. SQLite supports local persistence.

```mermaid
flowchart LR
  P[Planning] --> A[Approval]
  A --> S[Task scheduler]
  S --> W[Isolated worktrees]
  W --> R[Review and tests]
  R --> C[Candidate integration]
```

**Engineering strengths:** Workflow orchestration, process isolation, dependency-aware scheduling, recovery and resource governance.

**Stack:** Node.js, TypeScript, SQLite, Git.

**Status:** Experimental. Automated tests and selected real-agent planning workflows are documented; this is not a claim of fully validated end-to-end production operation.

## SocialForge and LinkedIn Executor

**Challenge:** Make external publishing operations controlled, auditable and resistant to duplicate execution.

**Approach:** Separate editorial approval, execution policy, durable attempt tracking and platform-specific integration. Distinguish repeatable preparation from publishing operations that must not be blindly retried after an uncertain outcome.

```mermaid
flowchart LR
  Q[Editorial queue] --> A[Approval and validation]
  A --> E[Execution core]
  E --> D[Platform adapter]
  E --> L[Durable attempt ledger]
```

**Engineering strengths:** API integration, adapter contracts, state management, revocation, duplicate prevention and failure reconciliation.

**Stack:** Node.js, TypeScript, REST APIs, Notion.

**Status:** The independent LinkedIn executor has been validated with real publishing operations. SocialForge's core has been tested with simulated APIs; additional platform integrations are not yet validated. The diagram represents the broader design, not a claim that LinkedIn is already a SocialForge adapter.

## NASA Hackathon

**Challenge:** Deliver a mobile conversational application in a multidisciplinary hackathon team.

**Contribution:** Sole software developer. Built a Flutter interface integrating Google authentication, Firebase services, messaging and Dialogflow.

**Stack:** Dart, Flutter, Firebase Authentication, Firestore, Storage, Dialogflow.

**Engineering strengths:** Rapid prototyping, mobile development, external service integration and cross-functional collaboration.

**Status:** Historical project. No current deployment or credential validity is claimed. Source link intentionally omitted pending a security review.

### Project demonstration

**2gether — Chat Game Bot** is the original Android prototype. Its cooperative game concept uses a conversational bot to introduce challenges for participants.

- [Original project page and historical Android build on itch.io](https://joaoffmarques.itch.io/2gether-chat-game)
- [Watch the original demonstration video](https://www.youtube.com/watch?v=ptchkf5zhtU)

The original build is historical; current compatibility and service availability have not been verified.

## Bula

**Challenge:** Support an undergraduate academic group with a medication information application.

**Approach:** Build a React/TypeScript frontend with medication search and detail screens, user-oriented functionality and a layered Express/Firebase backend.

**Engineering strengths:** Requirements-driven development, API design, authentication integration and separation of concerns.

**Stack:** React, TypeScript, Express, Firebase, Google authentication.

**Status:** Academic support project, not a clinically validated medical product.

## Professional background

At Amdocs, my work includes enterprise integrations, billing and payment gateways, event-driven and serverless AWS architectures, Terraform, observability and production troubleshooting. I also have experience with Java and Oracle PL/SQL legacy systems.

MBA in Software Engineering (USP/ESALQ), Technologist Degree in Digital Games (FATEC), Bachelor's Degree in Law (UNIP).

## Evidence and scope

The architectural diagrams are conceptual summaries of repository structures and documented designs. They do not disclose private infrastructure or source code. No performance, adoption or test coverage figures are asserted without supporting measurements. This portfolio is maintained separately from the underlying products.
