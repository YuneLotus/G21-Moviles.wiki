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









### Diagram Files and Upload Names

| Owner | Source file | Page to export | PNG upload path |
|---|---|---|---|
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 1. Pipeline general | <img width="1000" alt="diagramas-grupo-1  Pipeline general drawio" src="https://github.com/user-attachments/assets/c84917af-39b1-446e-96d2-1d0448634d1a" /> |
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 2. Deployment (UML) | <img width="1000" alt="diagramas-grupo-2  Deployment (UML) drawio" src="https://github.com/user-attachments/assets/718b4ca6-1365-4e35-932b-acafce7e90a4" />|
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 3. Pipeline BQ3 (group) | <img width="1000" alt="diagramas-grupo-3  Pipeline BQ3 (group) drawio" src="https://github.com/user-attachments/assets/72001fca-0947-4c7b-a816-6ec42d808fea" /> |
| Group |[diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 4. Authentication flow (UML sequence) | <img width="1000" alt="diagramas-grupo-4  Authentication flow (UML sequence) drawio" src="https://github.com/user-attachments/assets/99b6d43c-7ead-4dd8-9fdc-512c371c311d" /> |
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 5. Location flow (UML sequence) | <img width="1000" alt="diagramas-grupo-5  Location flow (UML sequence) drawio" src="https://github.com/user-attachments/assets/fe916d60-a46a-4668-81b3-efc940cd07cb" /> |
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 6. Open Table abandonment flow (UML sequence) | <img width="1000" alt="diagramas-grupo-6  Open Table abandonment flow (UML sequence) drawio" src="https://github.com/user-attachments/assets/15211580-2464-49c3-a307-6691c9b32880" /> |
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) | 7. Frontend architecture (Flutter) | <img width="1000" alt="diagramas-grupo-7  Frontend architecture (Flutter) drawio" src="https://github.com/user-attachments/assets/bcd51447-0900-4ac8-b996-bfda4b644966" /> |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) | 1. Pipeline BQ5 | <img width="1000" alt="diagramas-miguel-cabrera-1  Pipeline BQ5 drawio" src="https://github.com/user-attachments/assets/318f1cb1-6176-4fa8-ac0f-3d2c050746b2" /> |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) | 2. Event-driven (architecture) | <img width="1000" alt="diagramas-miguel-cabrera-2  Event-driven (architecture) drawio" src="https://github.com/user-attachments/assets/ec27328f-c305-481b-bb70-1ba0a4cac481" /> |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) | 3. Observer (UML class) | <img width="1000" alt="diagramas-miguel-cabrera-3  Observer (UML class) drawio" src="https://github.com/user-attachments/assets/6c7d8533-b556-4cd3-8a00-72a8938b0923" /> |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) | 4. Observer (UML sequence) | <img width="1000" alt="diagramas-miguel-cabrera-4  Observer (UML sequence) drawio" src="https://github.com/user-attachments/assets/8d582b03-8670-415b-942c-07096cf1257d" /> |
| Joel Niño | [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) | 1. Pipeline BQ11 | <img width="1000"  alt="diagramas-joel-1  Pipeline BQ11 drawio" src="https://github.com/user-attachments/assets/e7f0519e-8cbf-4ef3-a566-012fb48dfed2" /> |
| Joel Niño |[diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) | 2. Client-Server (UML component) | <img width="1000"  alt="diagramas-joel-2  Client-Server (UML component) drawio" src="https://github.com/user-attachments/assets/7a6b52f8-f458-4b5c-a9ea-0efd5dd9cc45" /> |
| Joel Niño | [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) | 3. Strategy (UML class) | <img width="1000"  alt="diagramas-joel-3  Strategy (UML class) drawio" src="https://github.com/user-attachments/assets/7029fffa-d719-4e03-a416-cc57ea831fc8" /> |
| Joel Niño | [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) | 4. Strategy (UML sequence) | <img width="1000" alt="diagramas-joel-4  Strategy (UML sequence) drawio" src="https://github.com/user-attachments/assets/f1103fb7-375b-4e1c-81ef-df01323587f6" /> |
| Sofía Morato | [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio)| 1. Pipeline BQ12 | <img width="1000"  alt="diagramas-sofia-morato-1  Pipeline BQ12 drawio" src="https://github.com/user-attachments/assets/a895ea07-d51b-4382-ae75-7bfcd234caf1" /> |
| Sofía Morato | [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) | 2. Layered (UML packages) | <img width="1000"  alt="diagramas-sofia-morato-2  Layered (UML packages) drawio" src="https://github.com/user-attachments/assets/aa9ec2d5-c21c-4a0c-a2ef-c94d5523544b" /> |
| Sofía Morato |[diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) | 3. Adapter (UML class) | <img width="1000"  alt="diagramas-sofia-morato-3  Adapter (UML class) drawio" src="https://github.com/user-attachments/assets/0cf76992-f75d-4608-9b09-48c74d38b12e" /> |
| Sofía Morato |[diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) | 4. Adapter (UML sequence) | <img width="1000"  alt="diagramas-sofia-morato-4  Adapter (UML sequence) drawio" src="https://github.com/user-attachments/assets/3e69b362-a942-4e20-97ac-7136b873abfe" /> |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) | 1. Pipeline BQ7 | <img width="1000"  alt="diagramas-sofia-arias-1  Pipeline BQ7 drawio" src="https://github.com/user-attachments/assets/856a2292-9e6a-4b75-a56e-d1aa953d0165" /> |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) | 2. Client-Server (UML component) | <img width="1000"  alt="diagramas-sofia-arias-2  Client-Server (UML component) drawio" src="https://github.com/user-attachments/assets/94178660-8e67-4f6f-aeaf-6856b04cb9ee" /> |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) | 3. Builder (UML class) | <img width="1000" alt="diagramas-sofia-arias-3  Builder (UML class) drawio" src="https://github.com/user-attachments/assets/8b4991d5-2326-457c-8394-9015283e4c87" /> |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) | 4. Builder (UML sequence) | <img width="1000" alt="diagramas-sofia-arias-4  Builder (UML sequence) drawio" src="https://github.com/user-attachments/assets/cf612c23-9541-4f98-a2f9-8e5b80ed2a67" /> |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) | 1. Pipeline BQ13 | <img width="1000"  alt="diagramas-daniela-1  Pipeline BQ13 drawio" src="https://github.com/user-attachments/assets/2f043516-a771-4832-b527-252dc757b5c3" /> |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) | 2. Layered (UML packages) | <img width="1000"  alt="diagramas-daniela-2  Layered (UML packages) drawio" src="https://github.com/user-attachments/assets/83e9046e-e9e2-4f6e-9659-079f48d2f9ca" /> |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) | 3. Facade (UML class) | <img width="1000"  alt="diagramas-daniela-3  Facade (UML class) drawio" src="https://github.com/user-attachments/assets/e785fe25-b98d-472f-8f94-78914bcbaa0b" /> |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) | 4. Facade (UML sequence) | <img width="1000"  alt="diagramas-daniela-4  Facade (UML sequence) drawio" src="https://github.com/user-attachments/assets/f4aa4cde-f4d6-4913-88e8-b0c7396b8872" /> |











---

## 1. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Rationale |
|---|---|---|---|---|
| 5 | Which gap durations have the lowest match coverage? | Type 2 | Miguel Cabrera | Identifies poorly covered gap durations so students can make better use of free time and consider alternative connection options. The specific in-app presentation is pending. |
| 7 | Which connection method leads to more accepted meetups: open tables or matches? | Type 3 | Sofía Arias | Compares the two available connection mechanisms so the team can decide which one to strengthen or redesign. |
| 11 | Where do the most students have free time on campus? | Type 4 | Joel Niño | Provides building-level aggregates for campus administration and student organizations to plan spaces and activities outside the app. |
| 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | Provides career- and semester-level aggregates for University Wellbeing to prioritize underserved cohorts and allocate resources. Results are not reported per student. |
| 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type 2 and Type 4 | Daniela Martínez | Supports in-app group recommendations (Type 2) and helps student clubs plan activities using aggregated interest groups (Type 4). |
| Pending | Pending | Pending | Nicolás Godoy | Pending contribution details. |

### 1.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 2 wording | What changed and why |
|---|---|---|---|
| 3 (group, Type 2) | At which step do students most often leave the gap-publishing process? | At which step do students most often leave the Open Table creation process? | The measurable flow is now the four-step Open Table wizard: activity, description, participants, and location. |
| 5 | Which gap durations most often end without a match? | Which gap durations have the lowest match coverage? | Match coverage replaces absolute unmatched-gap counts so duration groups with different numbers of gaps can be compared. |
| 7 | Which connection method leads to more accepted meetups: open plans or direct invitations? | Which connection method leads to more accepted meetups: open tables or matches? | The wording now names the implemented features: Open Tables and Matches. |
| 11 | When and where do the most students have free time on campus? | Where do the most students have free time on campus? | The original question combined time and location. The revised question focuses on location using records collected during gaps. |
| 12 | Which faculties and semesters concentrate the highest amount of unmatched free time on campus? | Which careers and semesters have the highest rate of unmatched free time on campus? | A rate replaces a total amount to improve comparison across cohorts. Career replaces faculty because the app stores the academic program. |
| 13 | Unchanged | Unchanged | No changes. |

---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

#### 2.1.1 General pipeline

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 1. Pipeline general · **Upload as:** images/pipeline-general.png

![General analytics pipeline](images/pipeline-general.png)

**Rationale:** The pipeline follows five stages: data sources, ingestion and integration, storage, processing, and presentation. Mobile input, GPS, app events, and Google Calendar data enter through REST endpoints and are stored in PostgreSQL with PostGIS. Repository queries and AnalyticsService produce results exposed through analytics endpoints. Scheduled jobs prepare weekly gaps and update expired meeting statuses; business questions are computed on demand. A single database keeps operational and analytical data together without introducing a separate warehouse.

#### 2.1.2 Pipeline per Business Question

**BQ 5 – Miguel Cabrera**

**Diagram file:** Miguel-Cabrera/diagramas-miguel-cabrera.drawio · **Page:** 1. Pipeline BQ5 · **Upload as:** images/pipeline-bq5.png

![BQ 5 pipeline](images/pipeline-bq5.png)

**Rationale:** Weekly gaps are generated from class schedules. SQL aggregates covered minutes from accepted or completed matches by gap-duration bucket, caps coverage at the gap duration, and the service ranks buckets by coverage percentage. The cap prevents coverage from exceeding the gap length.

**BQ 7 – Sofía Arias**

**Diagram file:** Sofia-Arias/diagramas-sofia-arias.drawio · **Page:** 1. Pipeline BQ7 · **Upload as:** images/pipeline-bq7.png

![BQ 7 pipeline](images/pipeline-bq7.png)

**Rationale:** Scheduled jobs update expired matches and open tables to COMPLETED. Spring Data queries retrieve completed and total counts for each method, and the service compares their percentages, including ties. COMPLETED is an operational status used as a proxy for a meetup; it does not independently confirm attendance.

**BQ 11 – Joel Niño**

**Diagram file:** Joel/diagramas-joel.drawio · **Page:** 1. Pipeline BQ11 · **Upload as:** images/pipeline-bq11.png

![BQ 11 pipeline](images/pipeline-bq11.png)

**Rationale:** The backend maps GPS coordinates to campus buildings using PostGIS ST_DWithin. The query uses DISTINCT ON to select the latest location within each gap, so repeated updates count once per gap. SQL groups and ranks the resulting observations by building.

**BQ 12 – Sofía Morato**

**Diagram file:** Sofia-Morato/diagramas-sofia-morato.drawio · **Page:** 1. Pipeline BQ12 · **Upload as:** images/pipeline-bq12.png

![BQ 12 pipeline](images/pipeline-bq12.png)

**Rationale:** SQL joins gaps, users, and match outcomes and aggregates minutes by career and semester. Covered minutes are capped at the gap duration. AnalyticsService validates date ranges, calculates rates, sorts results, and applies limits. The Type 4 output contains cohort aggregates rather than individual student records.

**BQ 13 – Daniela Martínez**

**Diagram file:** Daniela/diagramas-daniela.drawio · **Page:** 1. Pipeline BQ13 · **Upload as:** images/pipeline-bq13.png

![BQ 13 pipeline](images/pipeline-bq13.png)

**Rationale:** The query checks gap start times, counts students sharing an interest whose gaps cover each time, and uses ROW_NUMBER to retain the largest simultaneous group for each interest. Start times are sufficient because the number of available students can increase only when a gap begins. The service validates dates, sorts groups, and applies limits.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** Pending business question and pipeline details.

**Type 2 feature – Open Table creation abandonment (BQ 3, group)**

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 3. Pipeline BQ3 (group) · **Upload as:** images/pipeline-bq3.png

![Open Table abandonment pipeline](images/pipeline-bq3.png)

**Rationale:** The wizard has four ordered steps. The denominator for a step includes completed tables plus abandonments at that step or any later step. Comparing abandonment rates accounts for fewer students reaching later steps. The specific in-app use of the result is pending.

### 2.2 Pipeline Stages

| Stage | Technology / component | Description |
|---|---|---|
| Data collection (app events) | Mobile inputs: GPS sensor, user input (profile, schedule, matches, open tables), in-app events (wizard abandonment); Google Calendar (external) | Collects GPS locations during gaps, profile and schedule input, match and open-table activity, and wizard abandonment events. Class schedules may also be imported from Google Calendar. |
| Ingestion (backend endpoints) | Spring Boot REST controllers (JWT-protected) + scheduled jobs (WeeklyGapJob, completeExpiredMatches, closeExpiredTables) | REST controllers validate and persist requests using JWT-protected endpoints. Scheduled jobs generate weekly gaps and update expired match and open-table statuses. |
| Storage | PostgreSQL 16 + PostGIS 3.5 (Docker container) | A single relational database stores application records. PostGIS stores building geometry and supports spatial queries. |
| Processing / aggregation | Native SQL / JPQL / Spring Data queries in repositories (projections) + AnalyticsService + AnalyticsFacade | Repositories aggregate data in SQL and return projections. AnalyticsService applies rates, ordering, limits, and validation; AnalyticsFacade combines results for the dashboard. |
| Visualization / consumption | GET /analytics/\* (one endpoint per BQ), GET /analytics/dashboard; app views: Pending | Each BQ has an analytics endpoint, and the dashboard combines the answers. The specific mobile screens consuming Type 2 answers are pending documentation. |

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

The pipeline uses the operational database for analytics, performs large joins and aggregates near the data in SQL, and keeps question-specific business rules in services. On-demand computation avoids maintaining stale precomputed answer tables, while scheduled jobs handle weekly gap generation and expired meeting statuses. This structure matches the campus-scale workload described in the project.

---

## 3. Architectural Design

### 3.1 Architecture: Overall Structure and Components

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 2. Deployment (UML) · **Upload as:** images/deployment.png

![Deployment diagram](images/deployment.png)

| Component | Technology | Responsibility |
|---|---|---|
| Mobile app (frontend) | Flutter (Dart): http, flutter\_secure\_storage, geolocator, flutter\_map + latlong2, url\_launcher, google\_fonts | Presents screens, collects GPS coordinates, securely stores tokens, and consumes the REST API. Team: Miguel Cabrera, Joel Niño, and Sofía Morato. |
| Mobile app (frontend) | Kotlin (Android): Pending | Frontend implementation details are pending. Team: Daniela Martínez and Sofía Arias; their shared-backend contributions are documented in section 4.2. |
| Backend API | Spring Boot 4.1 (Java 21, Maven), Spring Security + JWT (jjwt), Spring Data JPA, ModelMapper | Centralizes gaps, matching, open tables, notifications, analytics, JWT authentication, and Google integration. |
| Database | PostgreSQL 16 + PostGIS 3.5 (Hibernate Spatial), pgAdmin; Docker Compose | Persists application data and resolves campus-location queries through PostGIS. |
| External services | Google OAuth 2.0 + Google Calendar API | Google OAuth connects the student account; Google Calendar supplies schedule data for import. |
| Analytics | AnalyticsService + AnalyticsFacade, /analytics/\* endpoints | Computes business-question answers on demand and exposes individual endpoints and a combined dashboard. |

**Rationale:** The clients handle presentation and device interaction while the server centralizes business rules and data for both platforms. Google integration is handled on the server. Docker Compose coordinates the API, database, and pgAdmin, and the API waits for a successful database healthcheck.

### 3.2 Architecture Design: Component Interaction

#### 3.2.1 Authentication flow (register / login / token refresh)

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 4. Authentication flow (UML sequence) · **Upload as:** images/flow-auth.png

![Authentication flow](images/flow-auth.png)

**Rationale:** The backend issues short-lived JWT access tokens and longer-lived refresh tokens. Passwords are stored as BCrypt hashes, and login failures use a common response for invalid credentials. Flutter stores tokens securely. Automatic request retry after refresh is described in the frontend design; implementation verification is pending.

#### 3.2.2 Location flow (GPS → backend → building detection)

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 5. Location flow (UML sequence) · **Upload as:** images/flow-location.png

![Location flow](images/flow-location.png)

**Rationale:** The client sends coordinates and the backend identifies the building, so campus-map changes stay on the server. The current building is cleared when no building matches. Nearby-friend results consider locations updated within the last 30 minutes. The described Flutter interaction provides haptic feedback when the building changes.

#### 3.2.3 Open Table creation and abandonment reporting

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 6. Open Table abandonment flow (UML sequence) · **Upload as:** images/flow-abandonment.png

![Open Table abandonment flow](images/flow-abandonment.png)

**Rationale:** The wizard tracks the current step and uses _abandonmentSent to avoid duplicate cancellation reports. The server validates step-specific data before including the record in BQ 3. The diagram describes the intended integration. Endpoint, payload, and back-navigation alignment are pending.

### 3.3 Design Patterns and Tactics

#### 3.3.1 Architectural patterns

**Layered – Sofía Morato and Daniela Martínez**

**Diagram file:** Sofia-Morato/diagramas-sofia-morato.drawio · **Page:** 2. Layered (UML packages) · **Upload as:** images/layered-morato.png

![Layered – Sofía Morato](images/layered-morato.png)

**Diagram file:** Daniela/diagramas-daniela.drawio · **Page:** 2. Layered (UML packages) · **Upload as:** images/layered-daniela.png

![Layered – Daniela Martínez](images/layered-daniela.png)

**Rationale:** Controllers, services, repositories, models, and DTOs separate responsibilities. Controllers delegate business rules to services, repositories handle persistence, and DTOs define API responses. Morato contributes to this structure in the Flutter team’s backend work; Daniela contributes to it in the Kotlin team’s backend work, including the analytics facade.

**Client-Server – Joel Niño and Sofía Arias**

**Diagram file:** Joel/diagramas-joel.drawio · **Page:** 2. Client-Server (UML component) · **Upload as:** images/client-server-joel.png

![Client-Server – security and deployment (Joel Niño)](images/client-server-joel.png)

**Diagram file:** Sofia-Arias/diagramas-sofia-arias.drawio · **Page:** 2. Client-Server (UML component) · **Upload as:** images/client-server-arias.png

![Client-Server – REST resources (Sofía Arias)](images/client-server-arias.png)

**Rationale:** The shared server centralizes rules and data. Joel contributes JWT security and Docker deployment for the Flutter team; Arias contributes REST resources and business rules for the Kotlin team. Stateless authentication supports adding API instances without storing client sessions on an individual server.

**Event-driven – Miguel Cabrera**

**Diagram file:** Miguel-Cabrera/diagramas-miguel-cabrera.drawio · **Page:** 2. Event-driven (architecture) · **Upload as:** images/event-driven.png

![Event-driven – notifications](images/event-driven.png)

**Rationale:** Services publish events describing what happened and notification listeners react without direct coupling. Spring’s event channel supports additional listeners without an external broker. Match events are integrated. Friendship and open-table listeners exist, but their event publication is pending.

**Frontend architecture (Flutter) – Joel Niño, Sofía Morato, Miguel Cabrera**

**Diagram file:** Grupo/diagramas-grupo.drawio · **Page:** 7. Frontend architecture (Flutter) · **Upload as:** images/frontend-architecture.png

![Frontend architecture (Flutter)](images/frontend-architecture.png)

**Rationale:** The described Flutter structure separates screens, ChangeNotifier providers, API services, and core HTTP/token-storage components. This keeps request details out of screens. The precise architectural classification remains pending code verification.

**Frontend architecture (Kotlin) – Daniela Martínez, Sofía Arias**

Diagram pending.

**Rationale:** Pending Kotlin frontend architecture and diagram. Daniela and Arias’s backend architecture contributions are documented above.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** Pending architectural contribution and diagram.

#### 3.3.2 Design patterns

**Adapter – Sofía Morato** (Google Calendar schedule import)

**Diagram file:** Sofia-Morato/diagramas-sofia-morato.drawio · **Page:** 3. Adapter (UML class) · **Upload as:** images/adapter-class.png

![Adapter – class diagram](images/adapter-class.png)

**Diagram file:** Sofia-Morato/diagramas-sofia-morato.drawio · **Page:** 4. Adapter (UML sequence) · **Upload as:** images/adapter-sequence.png

![Adapter – sequence diagram](images/adapter-sequence.png)

**Rationale:** ScheduleSource defines the interface used by the import service. GoogleCalendarScheduleAdapter translates Google Event objects into GapFinder’s schedule model and isolates Google-specific errors. Additional sources can implement the same interface without changing the import workflow.

**Strategy – Joel Niño** (match scoring)

**Diagram file:** Joel/diagramas-joel.drawio · **Page:** 3. Strategy (UML class) · **Upload as:** images/strategy-class.png

![Strategy – class diagram](images/strategy-class.png)

**Diagram file:** Joel/diagramas-joel.drawio · **Page:** 4. Strategy (UML sequence) · **Upload as:** images/strategy-sequence.png

![Strategy – sequence diagram](images/strategy-sequence.png)

**Rationale:** MatchingStrategy provides a common interface for four scoring rules: overlap, career, interests, and effort. MatchService combines the active scores. Each rule can be tested and changed independently. MatchService currently depends on concrete strategy classes; injecting a strategy list is a future improvement.

**Observer – Miguel Cabrera** (notifications)

**Diagram file:** Miguel-Cabrera/diagramas-miguel-cabrera.drawio · **Page:** 3. Observer (UML class) · **Upload as:** images/observer-class.png

![Observer – class diagram](images/observer-class.png)

**Diagram file:** Miguel-Cabrera/diagramas-miguel-cabrera.drawio · **Page:** 4. Observer (UML sequence) · **Upload as:** images/observer-sequence.png

![Observer – sequence diagram](images/observer-sequence.png)

**Rationale:** MatchService publishes immutable events through ApplicationEventPublisher rather than calling NotificationListener directly. New observers can respond without changing MatchService. Friendship and open-table event publication remains pending.

**Builder – Sofía Arias** (open table recommendation response)

**Diagram file:** Sofia-Arias/diagramas-sofia-arias.drawio · **Page:** 3. Builder (UML class) · **Upload as:** images/builder-class.png

![Builder – class diagram](images/builder-class.png)

**Diagram file:** Sofia-Arias/diagramas-sofia-arias.drawio · **Page:** 4. Builder (UML sequence) · **Upload as:** images/builder-sequence.png

![Builder – sequence diagram](images/builder-sequence.png)

**Rationale:** OpenTableRecommendationResponseBuilder constructs the recommendation response through named parts and defaults. It handles an empty response when there is no favorite building and a populated response otherwise. A separate builder interface is unnecessary for the single product described.

**Facade – Daniela Martínez** (analytics dashboard)

**Diagram file:** Daniela/diagramas-daniela.drawio · **Page:** 3. Facade (UML class) · **Upload as:** images/facade-class.png

![Facade – class diagram](images/facade-class.png)

**Diagram file:** Daniela/diagramas-daniela.drawio · **Page:** 4. Facade (UML sequence) · **Upload as:** images/facade-sequence.png

![Facade – sequence diagram](images/facade-sequence.png)

**Rationale:** AnalyticsFacade combines six analytics results in one dashboard call with a default 30-day range. Missing data is represented by empty or null results so a missing answer does not prevent the remaining results from being returned. The facade does not wrap all queries in one transaction.

**Nicolás Godoy – pending contribution**

Diagram pending.

**Rationale:** Pending design pattern and diagrams.

#### 3.3.3 Summary of patterns and tactics

| Pattern / Tactic | Kind | Where it is used | Responsible | Rationale |
|---|---|---|---|---|
| Layered | Architectural pattern | controllers/ → services/ → repositories/ → models/, DTOs + ModelMapper | Sofía Morato, Daniela Martínez | Separates responsibilities and gives contributors a consistent structure. |
| Client-Server | Architectural pattern | Flutter and Kotlin apps ↔ Spring Boot REST API; security filter chain; Docker deployment | Joel Niño, Sofía Arias | Centralizes rules and data for both mobile clients. |
| Event-driven | Architectural pattern | Spring ApplicationEventPublisher + NotificationListener | Miguel Cabrera | Decouples event producers from their consumers. |
| Adapter | Design pattern | ScheduleSource, GoogleCalendarScheduleAdapter, GoogleScheduleImportService | Sofía Morato | Isolates Google-specific data and behavior. |
| Strategy | Design pattern | MatchingStrategy + 4 strategies, MatchService.findCandidates | Joel Niño | Allows scoring rules to change independently. |
| Observer | Design pattern | MatchEvent / FriendshipEvent / OpenTableEvent, NotificationListener | Miguel Cabrera | Adds notification reactions without changing MatchService. |
| Builder | Design pattern | OpenTableRecommendationResponseBuilder, RecommendationService | Sofía Arias | Builds responses through named parts and defaults. |
| Facade | Design pattern | AnalyticsFacade, AnalyticsDashboardController | Daniela Martínez | Combines dashboard answers through one entry point. |
| Ping/Echo (availability) | Tactic | pg\_isready healthcheck in docker-compose.yml; API waits for service\_healthy | Joel Niño | Waits for database readiness before starting the API. |
| Exceptions (availability) | Tactic | GlobalExceptionHandler, AuthExceptionHandler, ScheduleSourceUnavailableException | Sofía Morato, Daniela Martínez | Converts failures into clear HTTP responses in a common layer. |
| Graceful degradation (availability) | Tactic | Adapter skips unsupported Google events; Facade returns null / empty list when a BQ has no data | Sofía Morato, Daniela Martínez | Keeps unsupported Google events or missing BQ data from blocking the rest of the result. |
| Authentication (security) | Tactic | JWT (JwtService, JwtAuthFilter), AuthService (BCrypt), refresh tokens (RefreshTokenService) | Joel Niño, Sofía Arias, Sofía Morato | Validates identity through tokens and hashed credentials. |
| Authorization (security) | Tactic | SecurityConfig: only /auth/\*\* and /google/callback are public | Joel Niño | Protects endpoints outside the public authentication and callback routes. |
| Intermediary (modifiability) | Tactic | Spring event channel between services and notifications | Miguel Cabrera | Routes service events through an intermediary channel. |
| Concurrency (performance) | Tactic | @Scheduled jobs: WeeklyGapJob, completeExpiredMatches | Miguel Cabrera, Daniela Martínez | Schedules background lifecycle updates separately from user requests. |
| State injection (testability) | Tactic | WeeklyGapServiceTest | Miguel Cabrera | Creates a controlled schedule to verify generated gaps. |
| Dependency injection (modifiability) | Tactic | Constructor injection in every Spring component | Everyone | Provides replaceable dependencies through constructor injection. |
| Layered frontend structure (Flutter; classification pending) | Architectural pattern | screens/ → providers/ (ChangeNotifier) → services/ → core/ | Miguel Cabrera, Joel Niño, Sofía Morato | Keeps API request details out of screens; precise pattern classification is pending. |
| Observer (Flutter state) | Design pattern | providers/: ChangeNotifier notifies the screens that listen to it | Miguel Cabrera, Joel Niño, Sofía Morato | ChangeNotifier providers notify listening screens; implementation verification is pending. |
| Encryption at rest (security, front) | Tactic | core/token\_storage.dart: tokens in flutter\_secure\_storage | Joel Niño | Stores tokens using secure device storage. |
| Authentication – token refresh (security, front) | Tactic | core/api\_client.dart: adds Authorization: Bearer, refreshes the token on 401 / 403, forces logout if it expired | Joel Niño | Describes session renewal without repeated login; request-retry verification is pending. |
| Pending (Kotlin) | Pending | Pending | Daniela Martínez, Sofía Arias | Pending Kotlin frontend pattern documentation. |

---

## 4. Implemented Features

### 4.1 Flutter app (+ backend)

Team: Miguel Cabrera, Joel Niño, and Sofía Morato.

| Item | Feature | Description | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | GPS location | Requests location permission, reads GPS coordinates, and sends them to the backend for campus-building detection and location logging. | **Miguel Cabrera:** Backend – location fields in UserModel / UserBasicDTO / UserCompleteDTO; Flutter – location permissions (AndroidManifest.xml, location\_permission\_screen), location\_service, user\_location\_log model and service, updateLocationByGps, GPS in current\_location\_banner<br>**Joel Niño:** Backend – PATCH /users/{id}/location/gps, NearbyFriendsService<br>**Sofía Morato:** Backend – building detection with PostGIS (GET /buildings/locate, GeometryConfig) |
| b. Type 2 BQ | Open Table creation abandonment | Records the wizard step when a student cancels Open Table creation and computes the step with the highest abandonment rate (BQ 3). End-to-end integration alignment is pending. | **Miguel Cabrera:** Backend – OpenTableAbandonmentController, OpenTableAbandonmentRepository; Flutter – open\_table\_abandonment\_service (reportAbandonment)<br>**Joel Niño:** Backend – OpenTableAbandonmentModel, OpenTableCreationStepEnum, registration and validation; Flutter – open\_table\_abandonment and stats models<br>**Sofía Morato:** Flutter – step tracking in create\_open\_table\_screen (\_currentStep, \_abandonmentSent, \_onCancel) |
| c. Context aware | Nearby friends when the building changes | Detects building changes, queries friends in the same building, and displays a nearby-friends alert with haptic feedback. | **Miguel Cabrera:** Flutter – vibration (HapticFeedback.vibrate) and nearby\_friends\_alert\_dialog<br>**Joel Niño:** Backend – NearbyFriendsService, NearbyFriendsController; Flutter – nearby\_friends\_service<br>**Sofía Morato:** Backend – GET /users/{userId}/friends/nearby; Flutter – building change detection in current\_location\_banner (\_previousBuildingName, buildingChanged) |
| d. Smart feature | Favorite building + recommended open tables | Identifies the building where a student spends the most free time and recommends open tables there that overlap upcoming gaps. | **Miguel Cabrera:** Flutter – list of recommended tables, empty state, \_buildTableCard<br>**Joel Niño:** Backend – RecommendationController, favorite building query; Flutter – RecommendationResponse model and the favorite building banner<br>**Sofía Morato:** Backend – findMatchingOpenTables, OpenTableRecommendationResponseDTO; Flutter – RecommendationService (GET /recommendations/user/{id}/open-tables) and the screen that integrates the parts (structure, loading, errors) |
| e. Authentication | Register / login / token refresh | Supports email/password registration and login. The backend issues access and refresh tokens; Flutter stores them securely. Automatic request retry after refresh is pending verification. | **Miguel Cabrera:** Backend – LoginRequest, RefreshRequest, RegisterRequest, AuthController; Flutter – register\_screen, register()<br>**Joel Niño:** Backend – JwtService, JwtAuthFilter, SecurityConfig; Flutter – login\_screen, auth\_provider, token\_storage, auth\_response, login / refresh / logout<br>**Sofía Morato:** Backend – refresh tokens (RefreshTokenModel / repository / service) |
| f. External service | Google Calendar import | Connects a Google account and imports class schedules from Google Calendar, skipping unsupported events. | **Miguel Cabrera:** Flutter – google\_service, google\_connect\_screen, google\_calendar\_screen, google\_auth\_url\_response<br>**Joel Niño:** Backend – GoogleOAuthConfig, GoogleAuthController, GoogleCalendarService<br>**Sofía Morato:** Backend – GoogleCredential model / repository, GoogleEventMapper, Adapter |

### 4.2 Kotlin app (+ backend)

Team: Daniela Martínez and Sofía Arias. The following rows record their documented contributions to the shared backend. Kotlin frontend implementation details are pending.

| Item | Feature | Documented scope | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | GPS location | Location logging and location-log DTOs. | **Sofía Arias:** Backend – location logs (UserLocationLog model / repository / service / controller); Kotlin frontend – pending documentation.<br>**Daniela Martínez:** Backend – location log DTOs; Kotlin frontend – pending documentation. |
| b. Type 2 BQ | Open Table creation abandonment | Abandonment statistics and the BQ 3 analytics API. | **Daniela Martínez:** Backend – abandonment statistics in OpenTableAbandonmentService; Kotlin frontend – pending documentation.<br>**Sofía Arias:** Backend – BQ 3 analytics endpoint and DTOs; Kotlin frontend – pending documentation. |
| c. Context aware | Nearby friends when the building changes | Contribution details pending. | **Sofía Arias:** Backend contribution pending documentation; Kotlin frontend – pending documentation.<br>**Daniela Martínez:** Backend contribution pending documentation; Kotlin frontend – pending documentation. |
| d. Smart feature | Favorite building + recommended open tables | Recommendation-service logic and response construction. | **Sofía Arias:** Backend – RecommendationService (+ Builder); Kotlin frontend – pending documentation.<br>**Daniela Martínez:** Backend contribution pending documentation; Kotlin frontend – pending documentation. |
| e. Authentication | Register / login / token refresh | Authentication-service logic, response DTOs, and authentication error handling. | **Sofía Arias:** Backend – AuthService; Kotlin frontend – pending documentation.<br>**Daniela Martínez:** Backend – AuthResponse, UserBasicDTO, AuthExceptionHandler; Kotlin frontend – pending documentation. |
| f. External service | Google Calendar import | Google import endpoints, import orchestration, and import-result DTOs. | **Sofía Arias:** Backend – GoogleImportController, GoogleScheduleImportService; Kotlin frontend – pending documentation.<br>**Daniela Martínez:** Backend – GoogleImportResult; Kotlin frontend – pending documentation. |

### 4.3 Additional contribution status

Nicolás Godoy’s platform assignment and feature contributions are pending documentation.

---

## 5. Implemented Views

| View | Responsible | Description | Screenshot |
|---|---|---|---|
| Register (register\_screen), Location permission, Interests, Schedule setup, Google connect, Google calendar | Miguel Cabrera | Registration and onboarding: student details, location permission, interests, manual schedule setup or Google connection, and Calendar import. | Pending |
| Gap detail, Match, Searching match, Match found, Waiting response | Miguel Cabrera | Free-gap details and match proposal workflow: search, candidates, match found, and waiting for a response. | Pending |
| Welcome, Login, Main screen (navigation + notifications) | Joel Niño | Welcome, login, and main navigation with notifications. | Pending |
| Friends, Profile (6 screens), Match invitation, It's a match | Joel Niño | Friends and groups, profile screens, received match invitations, and the match confirmation screen. | Pending |
| Schedule, Campus map | Sofía Morato | Weekly class schedule and campus map with buildings and current location. | Pending |
| Create open table, My open tables, Open table detail, Recommendations (integration) | Sofía Morato | Open Table creation wizard, owned tables, table details, and recommendations with banner and list integration. | Pending |
| Pending (Kotlin) | Daniela Martínez | Pending Kotlin view documentation. | Pending |
| Pending (Kotlin) | Sofía Arias | Pending Kotlin view documentation. | Pending |
| Pending | Nicolás Godoy | Pending view and platform documentation. | Pending |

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
| Branch and commit conventions | Member-and-task branches, such as Sofia-Morato-Adapter-Pattern and MIGUEL-BQ5-INDIVIDUAL, are integrated into main through pull requests. A formal commit-message convention is pending documentation. |

The team divided backend work by implementation phase and feature, including sensors, authentication, Google integration, recommendations, context-aware behavior, business questions, and patterns. Contributors integrated member-and-task branches through pull requests. Flutter work was divided by complete screens and their supporting models, services, providers, and widgets. The pull-request review process and Kotlin frontend workflow are pending documentation.
