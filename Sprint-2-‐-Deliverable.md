# Sprint 2 - Deliverable

## Table of Contents

1. [Business Questions](#1-business-questions)
2. [Analytics Pipeline](#2-analytics-pipeline)
3. [Architectural Design](#3-architectural-design)
4. [Implemented Features](#4-implemented-features)
5. [Implemented Views](#5-implemented-views)
6. [Ethics Video](#6-ethics-video)
7. [Repository Evidence and Collaboration](#7-repository-evidence-and-collaboration)

### Team Responsibilities Overview

| Member | BQ | Architectural pattern (contribution) | Design pattern (responsible) | View(s) |
|---|---|---|---|---|
| Miguel Cabrera | BQ 5 | Event-driven | Observer | Flutter: Register, Location permission, Interests, Schedule setup, Google connect, Google calendar, Gap detail, Match, Searching match, Match found, Waiting |
| Joel Niño | BQ 11 | Client-Server (security and deployment) | Strategy | Flutter: Welcome, Login, Main screen, Friends, Profile (6 screens), Match invitation, It's a match |
| Daniela Martínez | BQ 13 | Layered | Facade | Kotlin: Pending |
| Sofía Arias | BQ 7 | Client-Server (REST resources) | Builder | Kotlin: Pending |
| Sofía Morato | BQ 12 | Layered | Adapter | Flutter: Schedule, Campus map, Create open table, My open tables, Open table detail, Recommendations (integration) |
| Nicolás Godoy | Pending | Pending | Pending | Pending |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): Pending
- Frontend (Kotlin): Pending
- Kanban board: Pending
---

### Diagram Source Files

These are our editable .drawio files. Each diagram is shown in its section below, with the source page and PNG filename beside it. We kept the original page names so they are easy to find in draw.io.

| Owner | Editable diagram file |
|---|---|
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) |
| Joel Niño | [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) |
| Sofía Morato | [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) |

---

## 1. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Rationale |
|---|---|---|---|---|
| 5 | Which gap durations have the lowest match coverage? | Type 2 | Miguel Cabrera | We want to see which gap lengths are harder to fill with a match. The answer can help students decide how to use that free time or try an Open Table. The screen that shows this answer is still to be documented. |
| 7 | Which connection method leads to more accepted meetups: open tables or matches? | Type 3 | Sofía Arias | We compare the two ways students can meet in GapFinder. This helps us decide which feature to improve and which one may need changes. |
| 11 | Where do the most students have free time on campus? | Type 4 | Joel Niño | Campus administration and student organizations can use these building-level results to decide where to offer spaces or activities. These decisions happen outside the app. |
| 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | University Wellbeing can use the results to see which careers and semesters have more unmatched free time and decide where to focus its programs. We show group results rather than individual students. |
| 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type 2 and Type 4 | Daniela Martínez | This answer can improve group suggestions inside the app (Type 2). It can also help student clubs plan activities around shared interests using group-level results (Type 4). |
| Pending | Pending | Pending | Nicolás Godoy | We still need to add this contribution. |

### 1.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 2 wording | What changed and why |
|---|---|---|---|
| 3 (group, Type 2) | At which step do students most often leave the gap-publishing process? | At which step do students most often leave the Open Table creation process? | We changed the flow to the Open Table wizard because it has four clear steps we can track: activity, description, participants, and location. |
| 5 | Which gap durations most often end without a match? | Which gap durations have the lowest match coverage? | We changed from a count to a coverage percentage. Otherwise, the duration groups with more gaps would be harder to compare with smaller groups. |
| 7 | Which connection method leads to more accepted meetups: open plans or direct invitations? | Which connection method leads to more accepted meetups: open tables or matches? | We replaced the original terms with the features we actually have in the app: Open Tables and Matches. |
| 11 | When and where do the most students have free time on campus? | Where do the most students have free time on campus? | The original wording asked both when and where. We focused on where, which we can answer with locations recorded during gaps. |
| 12 | Which faculties and semesters concentrate the highest amount of unmatched free time on campus? | Which careers and semesters have the highest rate of unmatched free time on campus? | We use a rate to compare groups of different sizes. We also changed faculty to career because our app stores the academic program. |
| 13 | Unchanged | Unchanged | We kept the same question. |

---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

#### 2.1.1 General pipeline

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 1. Pipeline general · **PNG filename:** pipeline-general.png

![General analytics pipeline](https://github.com/user-attachments/assets/c84917af-39b1-446e-96d2-1d0448634d1a)

**Rationale:** We organized the pipeline into five stages: data sources, ingestion, storage, processing, and presentation. The data comes from what students enter in the app, GPS updates, app events, and Google Calendar. Our REST endpoints receive it, and we store it in PostgreSQL with PostGIS. Repository queries do the calculations that involve many records, while AnalyticsService handles the rules for each question. We then return the answers through the analytics endpoints.

We use both scheduled and on-demand work. Jobs generate the weekly gaps and update meetings that have ended. The BQs are calculated when they are requested. We kept everything in one database because, at our current scale, a separate data warehouse would add complexity without giving us much benefit.

#### 2.1.2 Pipeline per Business Question

**BQ 5 – Miguel Cabrera**

**Diagram file:** [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) · **Page:** 1. Pipeline BQ5 · **PNG filename:** pipeline-bq5.png

![BQ 5 pipeline](https://github.com/user-attachments/assets/318f1cb1-6176-4fa8-ac0f-3d2c050746b2)

**Rationale:** We generate the weekly gaps from each student’s class schedule. For BQ 5, the query groups those gaps by duration and adds the minutes covered by accepted or completed matches. We cap the covered minutes at the length of the gap so coverage cannot go above 100%. AnalyticsService calculates the percentage and puts the least-covered duration groups first. Grouping by duration helps us compare short and long gaps without treating them as if they were the same.

**BQ 7 – Sofía Arias**

**Diagram file:** [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) · **Page:** 1. Pipeline BQ7 · **PNG filename:** pipeline-bq7.png

![BQ 7 pipeline](https://github.com/user-attachments/assets/856a2292-9e6a-4b75-a56e-d1aa953d0165)

**Rationale:** We compare Open Tables and Matches using the completed and total counts for each method. Scheduled jobs update their status to COMPLETED after they end, so students do not have to close them manually. Since we only need four counts, Spring Data queries are enough here. The service calculates both percentages and handles a tie. We use COMPLETED as the indicator of a finished meetup, although this status does not tell us whether everyone actually attended.

**BQ 11 – Joel Niño**

**Diagram file:** [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) · **Page:** 1. Pipeline BQ11 · **PNG filename:** pipeline-bq11.png

![BQ 11 pipeline](https://github.com/user-attachments/assets/e7f0519e-8cbf-4ef3-a566-012fb48dfed2)

**Rationale:** The phone sends GPS coordinates, and our backend uses PostGIS ST_DWithin to find the campus building. For each gap, we take the latest location recorded during that gap using DISTINCT ON. This means someone who sends several updates counts once for that gap. We then group the records by building and order them to see where more students spend their free time.

**BQ 12 – Sofía Morato**

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 1. Pipeline BQ12 · **PNG filename:** pipeline-bq12.png

![BQ 12 pipeline](https://github.com/user-attachments/assets/a895ea07-d51b-4382-ae75-7bfcd234caf1)

**Rationale:** We join gaps, users, and match results in SQL, then group the minutes by career and semester. We keep this calculation in the database so we do not have to load all the records into Java. Covered minutes are capped at the length of each gap. AnalyticsService checks the dates, calculates the unmatched-time rate, orders the results, and limits the response. Since this is a Type 4 question, the answer shows groups of students rather than individual records.

**BQ 13 – Daniela Martínez**

**Diagram file:** [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) · **Page:** 1. Pipeline BQ13 · **PNG filename:** pipeline-bq13.png

![BQ 13 pipeline](https://github.com/user-attachments/assets/2f043516-a771-4832-b527-252dc757b5c3)

**Rationale:** To find students who are free at the same time, we check the start of each gap. At each of those times, we count students who share an interest and have an active gap. ROW_NUMBER lets us keep the largest group for each interest. We only need to check gap starts because that is when the number of available students can increase. The service checks the date range, sorts the groups, and applies the requested limit.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** We still need to add Nicolás’s business question and explain its pipeline.

**Type 2 feature – Open Table creation abandonment (BQ 3, group)**

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 3. Pipeline BQ3 (group) · **PNG filename:** pipeline-bq3.png

![Open Table abandonment pipeline](https://github.com/user-attachments/assets/72001fca-0947-4c7b-a816-6ec42d808fea)

**Rationale:** The Open Table wizard has four steps in a fixed order. A student who leaves at a later step has already passed through the earlier ones. To calculate how many students reached a step, we count completed tables and abandonments at that step or any later step. We compare rates because fewer students reach the last steps. We still need to document how the app uses this answer to help students.

### 2.2 Pipeline Stages

| Stage | Technology / component | Description |
|---|---|---|
| Data collection (app events) | Mobile inputs: GPS sensor, user input (profile, schedule, matches, open tables), in-app events (wizard abandonment); Google Calendar (external) | We collect GPS updates during gaps, profile and schedule details, match and Open Table activity, and wizard cancellations. Students can also import their schedule from Google Calendar. |
| Ingestion (backend endpoints) | Spring Boot REST controllers (JWT-protected) + scheduled jobs (WeeklyGapJob, completeExpiredMatches, closeExpiredTables) | Our REST controllers check incoming requests and save the data. JWT protects the restricted endpoints. Jobs generate weekly gaps and update matches and tables that have ended. |
| Storage | PostgreSQL 16 + PostGIS 3.5 (Docker container) | We keep the app’s records in one relational database. PostGIS lets us store building geometry and work with campus locations. |
| Processing / aggregation | Native SQL / JPQL / Spring Data queries in repositories (projections) + AnalyticsService + AnalyticsFacade | We do the larger calculations in repository queries and return only the fields we need. AnalyticsService handles dates, rates, ordering, and limits; AnalyticsFacade combines the dashboard answers. |
| Visualization / consumption | GET /analytics/\* (one endpoint per BQ), GET /analytics/dashboard; app views: Pending | We return each answer through its own analytics endpoint and offer a dashboard response with all the answers. We still need to document which mobile screens use the Type 2 results. |

### 2.3 BQ-to-Pipeline Mapping

| BQ | Data collected | Where it is stored | How it is computed | Where the answer is shown |
|---|---|---|---|---|
| BQ 5 – Miguel Cabrera | Class schedule, match proposals / responses | class\_blocks → gaps, matches | GapRepository.findCoverageByDurationBucket (native SQL, duration buckets) + AnalyticsService.getMatchCoverageByGapDuration | GET /analytics/gap-coverage/by-duration, dashboard; in-app presentation pending |
| BQ 7 – Sofía Arias | Match and open table status changes | matches, open\_tables | countByStatus(COMPLETED) + count() (Spring Data) + AnalyticsService.compareConnectionMethods | GET /analytics/connection-methods/accepted-meetups, dashboard |
| BQ 11 – Joel Niño | GPS location during gaps, class schedule | location\_logs, buildings, gaps | UserLocationLogRepository.findGapPresenceByBuilding (native SQL, DISTINCT ON) + AnalyticsService.getBuildingsByGapPresence | GET /analytics/buildings/gap-presence, dashboard |
| BQ 12 – Sofía Morato | Career and semester (sign-up), class schedule, match outcomes | users, class\_blocks → gaps, matches | GapRepository.findFreeTimeByCareerAndSemester (native SQL) + AnalyticsService.getUnmatchedFreeTimeByCareerAndSemester | GET /analytics/free-time/unmatched-by-career-semester, dashboard |
| BQ 13 – Daniela Martínez | Interests in the profile, class schedule | interests, user\_interests, gaps | GapRepository.findLargestFreeGroupByInterest (native SQL, ROW\_NUMBER) + AnalyticsService.getInterestsByLargestFreeGroup | GET /analytics/interests/largest-free-groups, dashboard |
| Pending – Nicolás Godoy | Pending | Pending | Pending | Pending |
| Type 2 feature: Open Table creation abandonment | Step where the user left the creation wizard; open tables created | open\_table\_abandonments, open\_tables | OpenTableAbandonmentRepository.countGroupedByStep (JPQL) + OpenTableAbandonmentService.getMostAbandonedStep | GET /analytics/open-tables/most-abandoned-step, dashboard; in-app presentation pending |

### 2.4 Rationale

We kept the pipeline simple for the amount of data we expect from a campus. The app’s existing records also give us the data for analytics, so we use the same database for both. SQL handles the joins and group calculations close to the data, while the services handle the rules for each question.

We calculate the BQs when they are requested so we do not have to maintain separate answer tables that could become outdated. Scheduled jobs handle tasks such as preparing weekly gaps and updating meetings that have ended.

---

## 3. Architectural Design

### 3.1 Architecture: Overall Structure and Components

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 2. Deployment (UML) · **PNG filename:** deployment.png

![Deployment diagram](https://github.com/user-attachments/assets/718b4ca6-1365-4e35-932b-acafce7e90a4)

| Component | Technology | Responsibility |
|---|---|---|
| Mobile app (frontend) | Flutter (Dart): http, flutter\_secure\_storage, geolocator, flutter\_map + latlong2, url\_launcher, google\_fonts | Our Flutter app shows the screens, reads GPS coordinates, stores tokens securely, and calls the REST API. Miguel, Joel, and Morato work on this platform. |
| Mobile app (frontend) | Kotlin (Android): Pending | Daniela and Arias work on Kotlin. Their backend contributions are in section 4.2; we still need to add the frontend implementation details. |
| Backend API | Spring Boot 4.1 (Java 21, Maven), Spring Security + JWT (jjwt), Spring Data JPA, ModelMapper | Our backend handles gaps, matching, Open Tables, notifications, analytics, authentication, and the Google integration. |
| Database | PostgreSQL 16 + PostGIS 3.5 (Hibernate Spatial), pgAdmin; Docker Compose | We store the app’s records here and use PostGIS to work out campus locations. |
| External services | Google OAuth 2.0 + Google Calendar API | We use Google OAuth to connect the student’s account and Google Calendar to import class schedules. |
| Analytics | AnalyticsService + AnalyticsFacade, /analytics/\* endpoints | We calculate BQ answers when requested and return them through individual endpoints or the combined dashboard. |

**Rationale:** We keep the interface and device features in the mobile apps, and the business rules in the backend. This gives Flutter and Kotlin the same rules and data, and lets us change a rule in one place. Google requests also go through the server. We use Docker Compose to run the API, database, and pgAdmin together; the API waits until the database healthcheck succeeds before starting.

### 3.2 Architecture Design: Component Interaction

#### 3.2.1 Authentication flow (register / login / token refresh)

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 4. Authentication flow (UML sequence) · **PNG filename:** flow-auth.png

![Authentication flow](https://github.com/user-attachments/assets/99b6d43c-7ead-4dd8-9fdc-512c371c311d)

**Rationale:** We use a short-lived access token and a longer-lived refresh token. This limits how long an access token can be used if it is exposed. Flutter saves both tokens in secure storage, and the backend stores passwords as BCrypt hashes. We return the same login error for a wrong email or password so the response does not reveal which accounts exist. The frontend design includes refreshing a token and retrying the request; we still need to verify that retry in the code.

#### 3.2.2 Location flow (GPS → backend → building detection)

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 5. Location flow (UML sequence) · **PNG filename:** flow-location.png

![Location flow](https://github.com/user-attachments/assets/fe916d60-a46a-4668-81b3-efc940cd07cb)

**Rationale:** The app sends coordinates, and the backend decides which building they belong to. That way, changing the campus map does not require an app update. If the coordinates do not match a building, we clear the student’s current building. Nearby-friend results only include locations updated in the last 30 minutes. When the student changes buildings, the Flutter interaction gives haptic feedback instead of vibrating on every GPS update.

#### 3.2.3 Open Table creation and abandonment reporting

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 6. Open Table abandonment flow (UML sequence) · **PNG filename:** flow-abandonment.png

![Open Table abandonment flow](https://github.com/user-attachments/assets/15211580-2464-49c3-a307-6691c9b32880)

**Rationale:** We track the wizard’s current step and use \_abandonmentSent to avoid sending the same cancellation twice. The backend checks that the reported data makes sense for that step before using it in BQ 3. This diagram shows the intended flow. We still need to finish aligning the endpoint, request body, and handling of the back button.

### 3.3 Design Patterns and Tactics

#### 3.3.1 Architectural patterns

**Layered – Sofía Morato and Daniela Martínez**

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 2. Layered (UML packages) · **PNG filename:** layered-morato.png

![Layered – Sofía Morato](https://github.com/user-attachments/assets/aa9ec2d5-c21c-4a0c-a2ef-c94d5523544b)

**Diagram file:** [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) · **Page:** 2. Layered (UML packages) · **PNG filename:** layered-daniela.png

![Layered – Daniela Martínez](https://github.com/user-attachments/assets/83e9046e-e9e2-4f6e-9659-079f48d2f9ca)

**Rationale:** We split the backend into controllers, services, repositories, models, and DTOs. Controllers receive requests, services apply business rules, and repositories read or write data. DTOs define what the API returns. This structure helped us divide the work while keeping the same organization across features. Morato’s contribution belongs to the Flutter team’s backend work; Daniela’s belongs to the Kotlin team’s backend work and includes the analytics facade.

**Client-Server – Joel Niño and Sofía Arias**

**Diagram file:** [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) · **Page:** 2. Client-Server (UML component) · **PNG filename:** client-server-joel.png

![Client-Server – security and deployment (Joel Niño)](https://github.com/user-attachments/assets/7a6b52f8-f458-4b5c-a9ea-0efd5dd9cc45)

**Diagram file:** [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) · **Page:** 2. Client-Server (UML component) · **PNG filename:** client-server-arias.png

![Client-Server – REST resources (Sofía Arias)](https://github.com/user-attachments/assets/94178660-8e67-4f6f-aeaf-6856b04cb9ee)

**Rationale:** Both apps use the same server for data and business rules. Joel worked on JWT security and Docker deployment as part of the Flutter team. Arias worked on REST resources and their rules as part of the Kotlin team. Authentication is stateless, so an API instance does not need to keep a separate session for every logged-in student.

**Event-driven – Miguel Cabrera**

**Diagram file:** [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) · **Page:** 2. Event-driven (architecture) · **PNG filename:** event-driven.png

![Event-driven – notifications](https://github.com/user-attachments/assets/ec27328f-c305-481b-bb70-1ba0a4cac481)

**Rationale:** We use events so a service can report what happened without calling the notification code directly. For example, accepting a match publishes an event that a listener can react to. If we add another reaction later, we can add a listener without changing the match logic. Spring’s event system is enough for our current scale. Match events are connected; friendship and Open Table listeners exist, but publishing those events is still pending.

**Frontend architecture (Flutter) – Joel Niño, Sofía Morato, Miguel Cabrera**

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 7. Frontend architecture (Flutter) · **PNG filename:** frontend-architecture.png

![Frontend architecture (Flutter)](https://github.com/user-attachments/assets/bcd51447-0900-4ac8-b996-bfda4b644966)

**Rationale:** We separate Flutter screens, state providers, API services, and the core code for HTTP requests and token storage. Screens use providers and services instead of handling request details themselves. This means a change to authentication or the API client does not need to be repeated in every screen. We still need to check the code before giving this structure a more specific architectural label.

**Frontend architecture (Kotlin) – Daniela Martínez, Sofía Arias**

Diagram pending.

**Rationale:** We still need to add the Kotlin frontend diagram and its explanation. Daniela and Arias’s backend architecture contributions are explained above.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** We still need to add Nicolás’s architectural contribution and diagram.

#### 3.3.2 Design patterns

**Adapter – Sofía Morato** (Google Calendar schedule import)

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 3. Adapter (UML class) · **PNG filename:** adapter-class.png

![Adapter – class diagram](https://github.com/user-attachments/assets/0cf76992-f75d-4608-9b09-48c74d38b12e)

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 4. Adapter (UML sequence) · **PNG filename:** adapter-sequence.png

![Adapter – sequence diagram](https://github.com/user-attachments/assets/3e69b362-a942-4e20-97ac-7136b873abfe)

**Rationale:** Google Calendar returns Event objects that do not match our schedule model. We use ScheduleSource as the interface for importing a schedule, and GoogleCalendarScheduleAdapter translates Google’s events into the data GapFinder needs. The adapter also handles Google-specific errors. This lets the import service work through one interface, and we could add another schedule source by implementing that same interface.

**Strategy – Joel Niño** (match scoring)

**Diagram file:** [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) · **Page:** 3. Strategy (UML class) · **PNG filename:** strategy-class.png

![Strategy – class diagram](https://github.com/user-attachments/assets/7029fffa-d719-4e03-a416-cc57ea831fc8)

**Diagram file:** [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) · **Page:** 4. Strategy (UML sequence) · **PNG filename:** strategy-sequence.png

![Strategy – sequence diagram](https://github.com/user-attachments/assets/f1103fb7-375b-4e1c-81ef-df01323587f6)

**Rationale:** We gave the four match-scoring rules the same MatchingStrategy interface: overlap, career, interests, and effort. MatchService adds the scores from the active rules. This makes each rule easier to test or change on its own. One improvement we still have is to inject a list of strategies, since MatchService currently depends on the concrete strategy classes.

**Observer – Miguel Cabrera** (notifications)

**Diagram file:** [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) · **Page:** 3. Observer (UML class) · **PNG filename:** observer-class.png

![Observer – class diagram](https://github.com/user-attachments/assets/6c7d8533-b556-4cd3-8a00-72a8938b0923)

**Diagram file:** [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) · **Page:** 4. Observer (UML sequence) · **PNG filename:** observer-sequence.png

![Observer – sequence diagram](https://github.com/user-attachments/assets/8d582b03-8670-415b-942c-07096cf1257d)

**Rationale:** MatchService publishes events through ApplicationEventPublisher, and NotificationListener reacts to them. The service does not need to know which listeners are watching. We use immutable events so a listener cannot change the information that was published. This also lets us add more observers without changing MatchService. Publishing friendship and Open Table events is still pending.

**Builder – Sofía Arias** (open table recommendation response)

**Diagram file:** [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) · **Page:** 3. Builder (UML class) · **PNG filename:** builder-class.png

![Builder – class diagram](https://github.com/user-attachments/assets/8b4991d5-2326-457c-8394-9015283e4c87)

**Diagram file:** [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) · **Page:** 4. Builder (UML sequence) · **PNG filename:** builder-sequence.png

![Builder – sequence diagram](https://github.com/user-attachments/assets/cf612c23-9541-4f98-a2f9-8e5b80ed2a67)

**Rationale:** The recommendation response has several parts and two main cases: a student with a favorite building and a student without one. OpenTableRecommendationResponseBuilder lets us set each part by name, which is easier to follow than a constructor with several arguments. Its default values also cover the empty response. We did not add a separate builder interface because we only have one response product.

**Facade – Daniela Martínez** (analytics dashboard)

**Diagram file:** [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) · **Page:** 3. Facade (UML class) · **PNG filename:** facade-class.png

![Facade – class diagram](https://github.com/user-attachments/assets/e785fe25-b98d-472f-8f94-78914bcbaa0b)

**Diagram file:** [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) · **Page:** 4. Facade (UML sequence) · **PNG filename:** facade-sequence.png

![Facade – sequence diagram](https://github.com/user-attachments/assets/f4aa4cde-f4d6-4913-88e8-b0c7396b8872)

**Rationale:** The dashboard needs six answers that come from different methods. AnalyticsFacade brings them together in one call and uses the last 30 days by default. If a question has no data, we return an empty or null result for that part so the other answers can still be shown. We do not put all the queries in one transaction because we want each part to be handled independently.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** We still need to add Nicolás’s design pattern and diagrams.

#### 3.3.3 Summary of patterns and tactics

| Pattern / Tactic | Kind | Where it is used | Responsible | Rationale |
|---|---|---|---|---|
| Layered | Architectural pattern | controllers/ → services/ → repositories/ → models/, DTOs + ModelMapper | Sofía Morato, Daniela Martínez | We use the same layers across features so each part has a clear job. |
| Client-Server | Architectural pattern | Flutter and Kotlin apps ↔ Spring Boot REST API; security filter chain; Docker deployment | Joel Niño, Sofía Arias | Both apps use the same data and rules on the server. |
| Event-driven | Architectural pattern | Spring ApplicationEventPublisher + NotificationListener | Miguel Cabrera | A service reports an event without needing to call the code that reacts to it. |
| Adapter | Design pattern | ScheduleSource, GoogleCalendarScheduleAdapter, GoogleScheduleImportService | Sofía Morato | We keep Google-specific code behind the schedule-source interface. |
| Strategy | Design pattern | MatchingStrategy + 4 strategies, MatchService.findCandidates | Joel Niño | We can change and test each scoring rule separately. |
| Observer | Design pattern | MatchEvent / FriendshipEvent / OpenTableEvent, NotificationListener | Miguel Cabrera | We can add notification listeners without changing MatchService. |
| Builder | Design pattern | OpenTableRecommendationResponseBuilder, RecommendationService | Sofía Arias | We build each part of the response by name and use defaults for the empty case. |
| Facade | Design pattern | AnalyticsFacade, AnalyticsDashboardController | Daniela Martínez | The dashboard gets its answers through one call. |
| Ping/Echo (availability) | Tactic | pg\_isready healthcheck in docker-compose.yml; API waits for service\_healthy | Joel Niño | We wait for the database to respond before starting the API. |
| Exceptions (availability) | Tactic | GlobalExceptionHandler, AuthExceptionHandler, ScheduleSourceUnavailableException | Sofía Morato, Daniela Martínez | We handle errors in one place and return an appropriate HTTP response. |
| Graceful degradation (availability) | Tactic | Adapter skips unsupported Google events; Facade returns null / empty list when a BQ has no data | Sofía Morato, Daniela Martínez | An unsupported Google event or a BQ with no data does not stop the rest of the result. |
| Authentication (security) | Tactic | JWT (JwtService, JwtAuthFilter), AuthService (BCrypt), refresh tokens (RefreshTokenService) | Joel Niño, Sofía Arias, Sofía Morato | We check identity with tokens and store passwords as hashes. |
| Authorization (security) | Tactic | SecurityConfig: only /auth/\*\* and /google/callback are public | Joel Niño | We restrict endpoints outside the public authentication and callback routes. |
| Intermediary (modifiability) | Tactic | Spring event channel between services and notifications | Miguel Cabrera | We pass service events through Spring’s event channel. |
| Concurrency (performance) | Tactic | @Scheduled jobs: WeeklyGapJob, completeExpiredMatches | Miguel Cabrera, Daniela Martínez | Jobs handle scheduled updates separately from user requests. |
| State injection (testability) | Tactic | WeeklyGapServiceTest | Miguel Cabrera | We set up a known schedule in the test and check the gaps it produces. |
| Dependency injection (modifiability) | Tactic | Constructor injection in every Spring component | Everyone | Spring supplies dependencies through constructors, making them easier to replace in tests. |
| Layered frontend structure (Flutter; classification pending) | Architectural pattern | screens/ → providers/ (ChangeNotifier) → services/ → core/ | Miguel Cabrera, Joel Niño, Sofía Morato | We keep request details out of the screens. The exact pattern label still needs a code check. |
| Observer (Flutter state) | Design pattern | providers/: ChangeNotifier notifies the screens that listen to it | Miguel Cabrera, Joel Niño, Sofía Morato | Providers tell listening screens when their state changes. We still need to verify the implementation. |
| Encryption at rest (security, front) | Tactic | core/token\_storage.dart: tokens in flutter\_secure\_storage | Joel Niño | We save tokens in secure device storage. |
| Authentication – token refresh (security, front) | Tactic | core/api\_client.dart: adds Authorization: Bearer, refreshes the token on 401 / 403, forces logout if it expired | Joel Niño | The design renews the session without another login. We still need to verify request retry. |
| Pending (Kotlin) | Pending | Pending | Daniela Martínez, Sofía Arias | We still need to add the Kotlin frontend patterns. |

---

## 4. Implemented Features

### 4.1 Flutter app (+ backend)

Team: Miguel Cabrera, Joel Niño, and Sofía Morato.

| Item | Feature | Description | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | GPS location | The app asks for location permission and reads the phone’s GPS. It sends the coordinates to our backend, which finds the campus building and saves the location record. | **Miguel Cabrera:** Backend – location fields in UserModel / UserBasicDTO / UserCompleteDTO; Flutter – location permissions (AndroidManifest.xml, location\_permission\_screen), location\_service, user\_location\_log model and service, updateLocationByGps, GPS in current\_location\_banner<br>**Joel Niño:** Backend – PATCH /users/{id}/location/gps, NearbyFriendsService<br>**Sofía Morato:** Backend – building detection with PostGIS (GET /buildings/locate, GeometryConfig) |
| b. Type 2 BQ | Open Table creation abandonment | When a student cancels Open Table creation, we record the step where they left. Those records let us calculate the step with the highest abandonment rate for BQ 3. The endpoint, payload, and back-button flow still need to be aligned. | **Miguel Cabrera:** Backend – OpenTableAbandonmentController, OpenTableAbandonmentRepository; Flutter – open\_table\_abandonment\_service (reportAbandonment)<br>**Joel Niño:** Backend – OpenTableAbandonmentModel, OpenTableCreationStepEnum, registration and validation; Flutter – open\_table\_abandonment and stats models<br>**Sofía Morato:** Flutter – step tracking in create\_open\_table\_screen (\_currentStep, \_abandonmentSent, \_onCancel) |
| c. Context aware | Nearby friends when the building changes | When a student changes buildings, the app checks which friends are in that building. It shows an alert and gives haptic feedback so the student can notice nearby friends. | **Miguel Cabrera:** Flutter – vibration (HapticFeedback.vibrate) and nearby\_friends\_alert\_dialog<br>**Joel Niño:** Backend – NearbyFriendsService, NearbyFriendsController; Flutter – nearby\_friends\_service<br>**Sofía Morato:** Backend – GET /users/{userId}/friends/nearby; Flutter – building change detection in current\_location\_banner (\_previousBuildingName, buildingChanged) |
| d. Smart feature | Favorite building + recommended open tables | We use location history to find where the student spends the most free time. We then recommend open tables in that building that overlap their upcoming gaps. | **Miguel Cabrera:** Flutter – list of recommended tables, empty state, \_buildTableCard<br>**Joel Niño:** Backend – RecommendationController, favorite building query; Flutter – RecommendationResponse model and the favorite building banner<br>**Sofía Morato:** Backend – findMatchingOpenTables, OpenTableRecommendationResponseDTO; Flutter – RecommendationService (GET /recommendations/user/{id}/open-tables) and the screen that integrates the parts (structure, loading, errors) |
| e. Authentication | Register / login / token refresh | Students can register and log in with an email and password. Our backend returns access and refresh tokens, which Flutter stores securely. We still need to verify that a failed request is retried after token refresh. | **Miguel Cabrera:** Backend – LoginRequest, RefreshRequest, RegisterRequest, AuthController; Flutter – register\_screen, register()<br>**Joel Niño:** Backend – JwtService, JwtAuthFilter, SecurityConfig; Flutter – login\_screen, auth\_provider, token\_storage, auth\_response, login / refresh / logout<br>**Sofía Morato:** Backend – refresh tokens (RefreshTokenModel / repository / service) |
| f. External service | Google Calendar import | Students connect their Google account and import their class schedule from Google Calendar. The import skips events that are not supported as classes. | **Miguel Cabrera:** Flutter – google\_service, google\_connect\_screen, google\_calendar\_screen, google\_auth\_url\_response<br>**Joel Niño:** Backend – GoogleOAuthConfig, GoogleAuthController, GoogleCalendarService<br>**Sofía Morato:** Backend – GoogleCredential model / repository, GoogleEventMapper, Adapter |

### 4.2 Kotlin app (+ backend)

Team: Daniela Martínez and Sofía Arias. This table includes their work on the shared backend. We still need to add their Kotlin frontend work.

| Item | Feature | Documented scope | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | GPS location | Location logging and location-log DTOs. | **Sofía Arias:** Backend – location logs (UserLocationLog model / repository / service / controller); Kotlin frontend – to be added.<br>**Daniela Martínez:** Backend – location log DTOs; Kotlin frontend – to be added. |
| b. Type 2 BQ | Open Table creation abandonment | Abandonment statistics and the BQ 3 analytics API. | **Daniela Martínez:** Backend – abandonment statistics in OpenTableAbandonmentService; Kotlin frontend – to be added.<br>**Sofía Arias:** Backend – BQ 3 analytics endpoint and DTOs; Kotlin frontend – to be added. |
| c. Context aware | Nearby friends when the building changes | Contribution details pending. | **Sofía Arias:** Backend contribution to be added; Kotlin frontend – to be added.<br>**Daniela Martínez:** Backend contribution to be added; Kotlin frontend – to be added. |
| d. Smart feature | Favorite building + recommended open tables | Recommendation-service logic and response construction. | **Sofía Arias:** Backend – RecommendationService (+ Builder); Kotlin frontend – to be added.<br>**Daniela Martínez:** Backend contribution to be added; Kotlin frontend – to be added. |
| e. Authentication | Register / login / token refresh | Authentication-service logic, response DTOs, and authentication error handling. | **Sofía Arias:** Backend – AuthService; Kotlin frontend – to be added.<br>**Daniela Martínez:** Backend – AuthResponse, UserBasicDTO, AuthExceptionHandler; Kotlin frontend – to be added. |
| f. External service | Google Calendar import | Google import endpoints, import orchestration, and import-result DTOs. | **Sofía Arias:** Backend – GoogleImportController, GoogleScheduleImportService; Kotlin frontend – to be added.<br>**Daniela Martínez:** Backend – GoogleImportResult; Kotlin frontend – to be added. |

### 4.3 Additional contribution status

We still need to add Nicolás’s platform and feature contributions.

---

## 5. Implemented Views

| View | Responsible | Description | Screenshot |
|---|---|---|---|
| Register (register\_screen), Location permission, Interests, Schedule setup, Google connect, Google calendar | Miguel Cabrera | Students enter their details, give location permission, choose interests, and set up their schedule manually or through Google Calendar. | Pending |
| Gap detail, Match, Searching match, Match found, Waiting response | Miguel Cabrera | Students open a free gap and go through the match flow: search for candidates, see a match, and wait for a response. | Pending |
| Welcome, Login, Main screen (navigation + notifications) | Joel Niño | Students enter the app, log in, and use the main screen to navigate and check notifications. | Pending |
| Friends, Profile (6 screens), Match invitation, It's a match | Joel Niño | Students see friends and groups, open profiles, review a received match invitation, and see the match confirmation. | Pending |
| Schedule, Campus map | Sofía Morato | Students see their weekly class schedule and the campus map, including buildings and their current location. | Pending |
| Create open table, My open tables, Open table detail, Recommendations (integration) | Sofía Morato | Students create an Open Table step by step, see their own tables, open table details, and browse recommendations. | Pending |
| Pending (Kotlin) | Daniela Martínez | We still need to add Daniela’s Kotlin views. | Pending |
| Pending (Kotlin) | Sofía Arias | We still need to add Arias’s Kotlin views. | Pending |
| Pending | Nicolás Godoy | We still need to add Nicolás’s views and platform. | Pending |

---

## 6. Ethics Video

**Video link:** Pending

---

## 7. Repository Evidence and Collaboration

**Kanban board:** Pending

| Evidence | Details |
|---|---|
| Issues | Pending |
| Milestones | Pending |
| Pull requests | Backend: 39 merged pull requests (#2–#80), one branch per member and feature. Frontend: Pending |
| Branch and commit conventions | We use branches named after the person and task, such as Sofia-Morato-Adapter-Pattern and MIGUEL-BQ5-INDIVIDUAL. We merge the work into main through pull requests. We still need to add our commit-message convention. |

We divided the backend work by feature and phase: sensors, authentication, Google integration, recommendations, nearby friends, BQs, and patterns. Each person worked in a branch for their task and brought the changes into main through a pull request.

For Flutter, we divided complete screens together with the models, services, providers, and widgets those screens needed. This gave each person responsibility for a complete part of the app. We still need to describe how we reviewed pull requests and how we organized the Kotlin frontend work.
