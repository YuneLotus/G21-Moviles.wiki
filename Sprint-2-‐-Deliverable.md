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

<!--
Patrones según lo implementado en el backend. Vistas según el reparto del front Dart (por pantallas).
Daniela y Sofía Arias trabajan en el frontend de Kotlin: sus vistas van cuando las confirmen.
Nicolás no aparece en el backend ni en el reparto del front Dart: completar lo suyo.
Layered y Client-Server quedan repetidos entre dos personas: confirmen con el profesor que eso está permitido.
-->

| Member | BQ | Architectural pattern (contribution) | Design pattern (responsible) | View(s) |
|---|---|---|---|---|
| Miguel Cabrera | BQ 5 | Event-driven | Observer | Flutter: Register, Location permission, Interests, Schedule setup, Google connect, Google calendar, Gap detail, Match, Searching match, Match found, Waiting |
| Joel Niño | BQ 11 | Client-Server (security and deployment) | Strategy | Flutter: Welcome, Login, Main screen, Friends, Profile (6 screens), Match invitation, It's a match |
| Daniela Martínez | BQ 13 | Layered | Facade | Kotlin: _TBD_ |
| Sofía Arias | BQ 7 | Client-Server (REST resources) | Builder | Kotlin: _TBD_ |
| Sofía Morato | BQ 12 | Layered | Adapter | Flutter: Schedule, Campus map, Create open table, My open tables, Open table detail, Recommendations (integration) |
| Nicolás Godoy | _TBD_ | _TBD_ | _TBD_ | _TBD_ |

**Repositories**

- Backend: https://github.com/GapFinder-Group21/GapFinderBackend
- Frontend (Flutter / Dart): _TBD_
- Frontend (Kotlin): _TBD_
- Kanban board: _TBD_
- Diagrams (.drawio sources): _TBD: link to diagrams/ folder_

---

## 1. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Rationale |
|---|---|---|---|---|
| 5 | Which gap durations have the lowest match coverage? | Type 2 | Miguel Cabrera | _TBD_ |
| 7 | Which connection method leads to more accepted meetups: open tables or matches? | Type 3 | Sofía Arias | _TBD_ |
| 11 | Where do the most students have free time on campus? | Type 4 | Joel Niño | _TBD_ |
| 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | _TBD_ |
| 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type * | Daniela Martínez | _TBD_ |
| _TBD_ | _TBD_ | _TBD_ | Nicolás Godoy | _TBD_ |

<!--
Rationale: 1-2 frases sobre quién consume la respuesta y qué decisión se toma con ella (mismo estilo del Sprint 1).
- BQ 5 es Type 2: el consumidor es el estudiante dentro de la app. Expliquen qué ve el estudiante con esta
  respuesta (en el diagrama el consumidor quedó como "Student (answer shown in the app)").
- BQ 13: falta definir el tipo ("Type *"). Si es Type 4, cambien el actor del pipeline si no es Bienestar.
-->

### 1.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 2 wording | What changed and why |
|---|---|---|---|
| 3 (group, Type 2) | At which step do students most often leave the gap-publishing process? | At which step do students most often leave the Open Table creation process? | _TBD_ |
| 5 | Which gap durations most often end without a match? | Which gap durations have the lowest match coverage? | _TBD_ |
| 7 | Which connection method leads to more accepted meetups: open plans or direct invitations? | Which connection method leads to more accepted meetups: open tables or matches? | _TBD_ |
| 11 | When and where do the most students have free time on campus? | Where do the most students have free time on campus? | _TBD_ |
| 12 | Which faculties and semesters concentrate the highest amount of unmatched free time on campus? | Which careers and semesters have the highest rate of unmatched free time on campus? | _TBD_ |
| 13 | _(no changes)_ | _(no changes)_ | No changes. |

<!--
Pistas para redactar (1 frase cada una, con sus palabras):
- BQ 5: contar gaps "sin match" en absoluto es injusto porque hay más gaps de unas duraciones que de otras -> se pasa a una proporción (coverage).
- BQ 7: "open plans / direct invitations" no son las funcionalidades que existen en la app -> se cambian por las reales (Open Tables y Match).
- BQ 11: tenía dos preguntas en una (cuándo y dónde) -> ambigua; se acota a "dónde".
- BQ 12: "amount" no considera cuántos estudiantes hay por grupo -> se pasa a tasa (rate); y la app guarda carrera/programa, no facultad.
- BQ 3: el flujo que se mide ya no es "publicar un gap" sino el asistente de crear Open Table (ACTIVITY → DESCRIPTION →
  PARTICIPANTS → LOCATION), que es el flujo con pasos que existe en la app.
- Si la segunda BQ que cambiaron no es ninguna de estas, agreguen su fila.
- Recuerden los consumidores del Sprint 1: BQ 11 = campus administration y student organizations;
  BQ 13 (Type *) = estudiantes dentro de la app (Type 2) + clubes (Type 4). Así quedaron en los diagramas.
-->

---

## 2. Analytics Pipeline

<!-- [5 puntos individuales] Diagrama del pipeline + explicación. En la viva voce cada uno debe poder explicar su BQ dentro del pipeline. -->

### 2.1 Pipeline Diagram

<!--
Las 5 capas de los diagramas son las del libro SE4MA (cap. 9): Data source → Ingestion and integration →
Storage → Processing / computation → Presentation. Cada pipeline trae su leyenda (formas y colores).
-->

#### 2.1.1 General pipeline

<!-- Archivo: Grupo/diagramas-grupo.drawio → pestaña "1. Pipeline general" → exportar como images/pipeline-general.png -->

![General analytics pipeline](images/pipeline-general.png)

**Rationale:** _TBD_

#### 2.1.2 Pipeline per Business Question

<!-- Cada integrante escribe el rationale de SU pipeline. -->

**BQ 5 – Miguel Cabrera**
<!-- Archivo: Miguel-Cabrera/diagramas-miguel-cabrera.drawio → pestaña "1. Pipeline BQ5" → images/pipeline-bq5.png -->

![BQ 5 pipeline](images/pipeline-bq5.png)

**Rationale:** _TBD_

**BQ 7 – Sofía Arias**
<!-- Archivo: Sofia-Arias/diagramas-sofia-arias.drawio → pestaña "1. Pipeline BQ7" → images/pipeline-bq7.png -->

![BQ 7 pipeline](images/pipeline-bq7.png)

**Rationale:** _TBD_

**BQ 11 – Joel Niño**
<!-- Archivo: Joel/diagramas-joel.drawio → pestaña "1. Pipeline BQ11" → images/pipeline-bq11.png -->

![BQ 11 pipeline](images/pipeline-bq11.png)

**Rationale:** _TBD_

**BQ 12 – Sofía Morato**
<!-- Archivo: Sofia-Morato/diagramas-sofia-morato.drawio → pestaña "1. Pipeline BQ12" → images/pipeline-bq12.png -->

![BQ 12 pipeline](images/pipeline-bq12.png)

**Rationale:** _TBD_

**BQ 13 – Daniela Martínez**
<!-- Archivo: Daniela/diagramas-daniela.drawio → pestaña "1. Pipeline BQ13" → images/pipeline-bq13.png -->

![BQ 13 pipeline](images/pipeline-bq13.png)

**Rationale:** _TBD_

**_TBD_ – Nicolás Godoy**

_TBD: insert diagram._

**Rationale:** _TBD_

**Type 2 feature – Open Table creation abandonment (BQ 3, group)**
<!-- Archivo: Grupo/diagramas-grupo.drawio → pestaña "3. Pipeline BQ3 (group)" → images/pipeline-bq3.png -->

![Open Table abandonment pipeline](images/pipeline-bq3.png)

**Rationale:** _TBD_

### 2.2 Pipeline Stages

| Stage | Technology / component | Description |
|---|---|---|
| Data collection (app events) | Flutter app: GPS sensor, user input (profile, schedule, matches, open tables), in-app events (wizard abandonment); Google Calendar (external) | _TBD_ |
| Ingestion (backend endpoints) | Spring Boot REST controllers (JWT-protected) + scheduled jobs (`WeeklyGapJob`, `completeExpiredMatches`, `closeExpiredTables`) | _TBD_ |
| Storage | PostgreSQL 16 + PostGIS 3.5 (Docker container) | _TBD_ |
| Processing / aggregation | Native SQL / JPQL / Spring Data queries in repositories (projections) + `AnalyticsService` + `AnalyticsFacade` | _TBD_ |
| Visualization / consumption | `GET /analytics/*` (one endpoint per BQ), `GET /analytics/dashboard`; app views: _TBD_ | _TBD_ |

<!-- Pista: el pipeline es híbrido (libro cap. 9: batch vs real-time): los gaps se generan en batch y las BQ se calculan cuando se piden. -->

### 2.3 BQ-to-Pipeline Mapping

| BQ | Data collected | Where it is stored | How it is computed | Where the answer is shown |
|---|---|---|---|---|
| BQ 5 – Miguel Cabrera | Class schedule, match proposals / responses | `class_blocks` → `gaps`, `matches` | `GapRepository.findCoverageByDurationBucket` (native SQL, duration buckets) + `AnalyticsService.getMatchCoverageByGapDuration` | `GET /analytics/gap-coverage/by-duration`, dashboard; app view: _TBD_ |
| BQ 7 – Sofía Arias | Match and open table status changes | `matches`, `open_tables` | `countByStatus(COMPLETED)` + `count()` (Spring Data) + `AnalyticsService.compareConnectionMethods` | `GET /analytics/connection-methods/accepted-meetups`, dashboard |
| BQ 11 – Joel Niño | GPS location during gaps, class schedule | `location_logs`, `buildings`, `gaps` | `UserLocationLogRepository.findGapPresenceByBuilding` (native SQL, `DISTINCT ON`) + `AnalyticsService.getBuildingsByGapPresence` | `GET /analytics/buildings/gap-presence`, dashboard |
| BQ 12 – Sofía Morato | Career and semester (sign-up), class schedule, match outcomes | `users`, `class_blocks` → `gaps`, `matches` | `GapRepository.findFreeTimeByCareerAndSemester` (native SQL) + `AnalyticsService.getUnmatchedFreeTimeByCareerAndSemester` | `GET /analytics/free-time/unmatched-by-career-semester`, dashboard |
| BQ 13 – Daniela Martínez | Interests in the profile, class schedule | `interests`, `user_interests`, `gaps` | `GapRepository.findLargestFreeGroupByInterest` (native SQL, `ROW_NUMBER`) + `AnalyticsService.getInterestsByLargestFreeGroup` | `GET /analytics/interests/largest-free-groups`, dashboard |
| _TBD_ – Nicolás Godoy | _TBD_ | _TBD_ | _TBD_ | _TBD_ |
| Type 2 feature: Open Table creation abandonment | Step where the user left the creation wizard; open tables created | `open_table_abandonments`, `open_tables` | `OpenTableAbandonmentRepository.countGroupedByStep` (JPQL) + `OpenTableAbandonmentService.getMostAbandonedStep` | `GET /analytics/open-tables/most-abandoned-step`, dashboard; app: _TBD_ |

### 2.4 Rationale

_TBD_

---

## 3. Architectural Design

<!--
[15 puntos individuales]. TODO diagrama necesita un rationale corto debajo; sin rationale no cuenta.
Cada integrante: contribuye a UN patrón arquitectónico y es responsable de UN patrón de diseño.
Todos los diagramas son UML estándar (despliegue, componentes, paquetes, clases, secuencia).
-->

### 3.1 Architecture: Overall Structure and Components

<!-- Archivo: Grupo/diagramas-grupo.drawio → pestaña "2. Deployment (UML)" → images/deployment.png -->

![Deployment diagram](images/deployment.png)

| Component | Technology | Responsibility |
|---|---|---|
| Mobile app (frontend) | Flutter (Dart): `http`, `flutter_secure_storage`, `geolocator`, `flutter_map` + `latlong2`, `url_launcher`, `google_fonts` | _TBD_ |
| Mobile app (frontend) | Kotlin (Android): _TBD_ | _TBD_ |
| Backend API | Spring Boot 4.1 (Java 21, Maven), Spring Security + JWT (jjwt), Spring Data JPA, ModelMapper | _TBD_ |
| Database | PostgreSQL 16 + PostGIS 3.5 (Hibernate Spatial), pgAdmin; Docker Compose | _TBD_ |
| External services | Google OAuth 2.0 + Google Calendar API | _TBD_ |
| Analytics | `AnalyticsService` + `AnalyticsFacade`, `/analytics/*` endpoints | _TBD_ |

**Rationale:** _TBD_

### 3.2 Architecture Design: Component Interaction

#### 3.2.1 Authentication flow (register / login / token refresh)

<!-- Archivo: Grupo/diagramas-grupo.drawio → pestaña "4. Authentication flow (UML sequence)" → images/flow-auth.png -->

![Authentication flow](images/flow-auth.png)

**Rationale:** _TBD_

#### 3.2.2 Location flow (GPS → backend → building detection)

<!-- Archivo: Grupo/diagramas-grupo.drawio → pestaña "5. Location flow (UML sequence)" → images/flow-location.png -->

![Location flow](images/flow-location.png)

**Rationale:** _TBD_

#### 3.2.3 Open Table creation and abandonment reporting

<!--
Archivo: Grupo/diagramas-grupo.drawio → pestaña "6. Open Table abandonment flow (UML sequence)" → images/flow-abandonment.png
El diagrama muestra el flujo CORREGIDO. Antes de la entrega arreglen en el front (según el reparto):
- Miguel: open_table_abandonment_service.dart hace POST /open-table-abandonments, pero el back espera
  POST /open-table-abandonments/user/{userId} → cambiar la ruta y llamar el método reportAbandonment(userId, abandonment).
- Joel: models/open_table_abandonment.dart manda userId en el body; el back lo toma de la URL → quitarlo del toJson.
- Sofía Morato: si el usuario sale con el botón "atrás" no se reporta → falta un PopScope que llame a _onCancel.
-->
<!-- En los flujos 3.2.1 y 3.2.2 el auto-refresh del token (ApiClient) y el GPS del banner salen de los READMEs
del front y del reparto; verifiquen contra el código real. -->


![Open Table abandonment flow](images/flow-abandonment.png)

**Rationale:** _TBD_

### 3.3 Design Patterns and Tactics

#### 3.3.1 Architectural patterns

**Layered – Sofía Morato and Daniela Martínez**
<!--
Sofia-Morato/diagramas-sofia-morato.drawio → "2. Layered (UML packages)" → images/layered-morato.png
Daniela/diagramas-daniela.drawio → "2. Layered (UML packages)" → images/layered-daniela.png
-->

![Layered – Sofía Morato](images/layered-morato.png)

![Layered – Daniela Martínez](images/layered-daniela.png)

**Rationale:** _TBD_

**Client-Server – Joel Niño and Sofía Arias**
<!--
Joel/diagramas-joel.drawio → "2. Client-Server (UML component)" → images/client-server-joel.png
Sofia-Arias/diagramas-sofia-arias.drawio → "2. Client-Server (UML component)" → images/client-server-arias.png
-->

![Client-Server – security and deployment (Joel Niño)](images/client-server-joel.png)

![Client-Server – REST resources (Sofía Arias)](images/client-server-arias.png)

**Rationale:** _TBD_

**Event-driven – Miguel Cabrera**
<!-- Miguel-Cabrera/diagramas-miguel-cabrera.drawio → "2. Event-driven (architecture)" → images/event-driven.png -->

![Event-driven – notifications](images/event-driven.png)

**Rationale:** _TBD_

**Frontend architecture (Flutter) – Joel Niño, Sofía Morato, Miguel Cabrera**
<!--
Grupo/diagramas-grupo.drawio → "7. Frontend architecture (Flutter)" → images/frontend-architecture.png
Lo armé con la estructura de carpetas (READMEs) y el pubspec.yaml; verifiquen contra el código real.
Decidan qué patrón es (ej. Layered: screens → providers → services → core; o MVVM si los providers actúan
como ViewModel) y quién de los tres lo reclama como su contribución.
-->

![Frontend architecture (Flutter)](images/frontend-architecture.png)

**Rationale:** _TBD_

**Frontend architecture (Kotlin) – Daniela Martínez, Sofía Arias**

_TBD: insert diagram._

**Rationale:** _TBD_

**_TBD_ – Nicolás Godoy**

_TBD: insert diagram._

**Rationale:** _TBD_

#### 3.3.2 Design patterns

<!-- Cada patrón tiene dos diagramas: clases (estructura, con los roles del patrón en notas) y secuencia (cómo interactúan). -->

**Adapter – Sofía Morato** (Google Calendar schedule import)
<!-- Sofia-Morato/diagramas-sofia-morato.drawio → "3. Adapter (UML class)" y "4. Adapter (UML sequence)" -->

![Adapter – class diagram](images/adapter-class.png)

![Adapter – sequence diagram](images/adapter-sequence.png)

**Rationale:** _TBD_

**Strategy – Joel Niño** (match scoring)
<!-- Joel/diagramas-joel.drawio → "3. Strategy (UML class)" y "4. Strategy (UML sequence)" -->

![Strategy – class diagram](images/strategy-class.png)

![Strategy – sequence diagram](images/strategy-sequence.png)

**Rationale:** _TBD_

**Observer – Miguel Cabrera** (notifications)
<!-- Miguel-Cabrera/diagramas-miguel-cabrera.drawio → "3. Observer (UML class)" y "4. Observer (UML sequence)" -->

![Observer – class diagram](images/observer-class.png)

![Observer – sequence diagram](images/observer-sequence.png)

**Rationale:** _TBD_

**Builder – Sofía Arias** (open table recommendation response)
<!-- Sofia-Arias/diagramas-sofia-arias.drawio → "3. Builder (UML class)" y "4. Builder (UML sequence)" -->

![Builder – class diagram](images/builder-class.png)

![Builder – sequence diagram](images/builder-sequence.png)

**Rationale:** _TBD_

**Facade – Daniela Martínez** (analytics dashboard)
<!-- Daniela/diagramas-daniela.drawio → "3. Facade (UML class)" y "4. Facade (UML sequence)" -->

![Facade – class diagram](images/facade-class.png)

![Facade – sequence diagram](images/facade-sequence.png)

**Rationale:** _TBD_

**_TBD_ – Nicolás Godoy**

_TBD: insert diagram._

**Rationale:** _TBD_

#### 3.3.3 Summary of patterns and tactics

<!-- Falta lo del frontend (ej. MVVM, Provider/BLoC, Singleton, caché local, etc.). -->

| Pattern / Tactic | Kind | Where it is used | Responsible | Rationale |
|---|---|---|---|---|
| Layered | Architectural pattern | `controllers/` → `services/` → `repositories/` → `models/`, DTOs + ModelMapper | Sofía Morato, Daniela Martínez | _TBD_ |
| Client-Server | Architectural pattern | Flutter app ↔ Spring Boot REST API; security filter chain; Docker deployment | Joel Niño, Sofía Arias | _TBD_ |
| Event-driven | Architectural pattern | Spring `ApplicationEventPublisher` + `NotificationListener` | Miguel Cabrera | _TBD_ |
| Adapter | Design pattern | `ScheduleSource`, `GoogleCalendarScheduleAdapter`, `GoogleScheduleImportService` | Sofía Morato | _TBD_ |
| Strategy | Design pattern | `MatchingStrategy` + 4 strategies, `MatchService.findCandidates` | Joel Niño | _TBD_ |
| Observer | Design pattern | `MatchEvent` / `FriendshipEvent` / `OpenTableEvent`, `NotificationListener` | Miguel Cabrera | _TBD_ |
| Builder | Design pattern | `OpenTableRecommendationResponseBuilder`, `RecommendationService` | Sofía Arias | _TBD_ |
| Facade | Design pattern | `AnalyticsFacade`, `AnalyticsDashboardController` | Daniela Martínez | _TBD_ |
| Ping/Echo (availability) | Tactic | `pg_isready` healthcheck in `docker-compose.yml`; API waits for `service_healthy` | Joel Niño | _TBD_ |
| Exceptions (availability) | Tactic | `GlobalExceptionHandler`, `AuthExceptionHandler`, `ScheduleSourceUnavailableException` | Sofía Morato, Daniela Martínez | _TBD_ |
| Graceful degradation (availability) | Tactic | Adapter skips unsupported Google events; Facade returns null / empty list when a BQ has no data | Sofía Morato, Daniela Martínez | _TBD_ |
| Authentication (security) | Tactic | JWT (`JwtService`, `JwtAuthFilter`), `AuthService` (BCrypt), refresh tokens (`RefreshTokenService`) | Joel Niño, Sofía Arias, Sofía Morato | _TBD_ |
| Authorization (security) | Tactic | `SecurityConfig`: only `/auth/**` and `/google/callback` are public | Joel Niño | _TBD_ |
| Intermediary (modifiability) | Tactic | Spring event channel between services and notifications | Miguel Cabrera | _TBD_ |
| Concurrency (performance) | Tactic | `@Scheduled` jobs: `WeeklyGapJob`, `completeExpiredMatches` | Miguel Cabrera, Daniela Martínez | _TBD_ |
| State injection (testability) | Tactic | `WeeklyGapServiceTest` | Miguel Cabrera | _TBD_ |
| Dependency injection (modifiability) | Tactic | Constructor injection in every Spring component | Everyone | _TBD_ |
| Layered / MVVM (Flutter) | Architectural pattern | `screens/` → `providers/` (ChangeNotifier) → `services/` → `core/` | _TBD_ (Joel / Sofía Morato / Miguel) | _TBD_ |
| Observer (Flutter state) | Design pattern | `providers/`: ChangeNotifier notifies the screens that listen to it | _TBD_ | _TBD_ |
| Encryption at rest (security, front) | Tactic | `core/token_storage.dart`: tokens in `flutter_secure_storage` | Joel Niño | _TBD_ |
| Authentication – token refresh (security, front) | Tactic | `core/api_client.dart`: adds `Authorization: Bearer`, refreshes the token on 401 / 403, forces logout if it expired | Joel Niño | _TBD_ |
| _TBD_ (Kotlin) | _TBD_ | _TBD_ | Daniela Martínez, Sofía Arias | _TBD_ |

---

## 4. Implemented Features

<!--
Mínimo por plataforma: a) sensor, b) BQ tipo 2, c) context aware, d) smart feature, e) autenticación, f) servicio externo.
Nota 2 del enunciado: CADA integrante debe contribuir en CADA ítem -> cada persona escribe qué hizo.
- "Backend": sale del historial de git del repo backend.
- "Flutter": sale del reparto del front Dart por pantallas (ramas FASE-2-*). Donde dice "no front task", ese
  ítem esa persona lo cubre solo en el back.
- Daniela y Sofía Arias trabajan en Kotlin: si son dos apps, el enunciado pide duplicar la tabla por app.
-->

### 4.1 Flutter app (+ backend)

| Item | Feature | Description | Responsible(s) and contribution |
|---|---|---|---|
| a. Sensor | GPS location | _TBD_ | **Miguel Cabrera:** back – location fields in `UserModel` / `UserBasicDTO` / `UserCompleteDTO`; Flutter – location permissions (`AndroidManifest.xml`, `location_permission_screen`), `location_service`, `user_location_log` model and service, `updateLocationByGps`, GPS in `current_location_banner`<br>**Joel Niño:** back – `PATCH /users/{id}/location/gps`, `NearbyFriendsService`; Flutter – no front task<br>**Sofía Morato:** back – building detection with PostGIS (`GET /buildings/locate`, `GeometryConfig`); Flutter – no front task<br>**Sofía Arias:** back – location logs (`UserLocationLog` model / repository / service / controller)<br>**Daniela Martínez:** back – location log DTOs<br>**Nicolás Godoy:** _TBD_ |
| b. Type 2 BQ | Open Table creation abandonment | _TBD_ | **Miguel Cabrera:** back – `OpenTableAbandonmentController`, `OpenTableAbandonmentRepository`; Flutter – `open_table_abandonment_service` (`reportAbandonment`)<br>**Joel Niño:** back – `OpenTableAbandonmentModel`, `OpenTableCreationStepEnum`, registration and validation; Flutter – `open_table_abandonment` and stats models<br>**Sofía Morato:** Flutter – step tracking in `create_open_table_screen` (`_currentStep`, `_abandonmentSent`, `_onCancel`)<br>**Daniela Martínez:** back – abandonment statistics in `OpenTableAbandonmentService`<br>**Sofía Arias:** back – BQ 3 analytics endpoint and DTOs<br>**Nicolás Godoy:** _TBD_ |
| c. Context aware | Nearby friends when the building changes | _TBD_ | **Miguel Cabrera:** Flutter – vibration (`HapticFeedback.vibrate`) and `nearby_friends_alert_dialog`<br>**Joel Niño:** back – `NearbyFriendsService`, `NearbyFriendsController`; Flutter – `nearby_friends_service`<br>**Sofía Morato:** back – `GET /users/{userId}/friends/nearby`; Flutter – building change detection in `current_location_banner` (`_previousBuildingName`, `buildingChanged`)<br>**Sofía Arias:** _TBD_<br>**Daniela Martínez:** _TBD_<br>**Nicolás Godoy:** _TBD_ |
| d. Smart feature | Favorite building + recommended open tables | _TBD_ | **Miguel Cabrera:** Flutter – list of recommended tables, empty state, `_buildTableCard`<br>**Joel Niño:** back – `RecommendationController`, favorite building query; Flutter – `RecommendationResponse` model and the favorite building banner<br>**Sofía Morato:** back – `findMatchingOpenTables`, `OpenTableRecommendationResponseDTO`; Flutter – `RecommendationService` (`GET /recommendations/user/{id}/open-tables`) and the screen that integrates the parts (structure, loading, errors)<br>**Sofía Arias:** back – `RecommendationService` (+ Builder)<br>**Daniela Martínez:** _TBD_<br>**Nicolás Godoy:** _TBD_ |
| e. Authentication | Register / login / token refresh | _TBD_ | **Miguel Cabrera:** back – `LoginRequest`, `RefreshRequest`, `RegisterRequest`, `AuthController`; Flutter – `register_screen`, `register()`<br>**Joel Niño:** back – `JwtService`, `JwtAuthFilter`, `SecurityConfig`; Flutter – `login_screen`, `auth_provider`, `token_storage`, `auth_response`, `login` / `refresh` / `logout`<br>**Sofía Arias:** back – `AuthService`<br>**Sofía Morato:** back – refresh tokens (`RefreshTokenModel` / repository / service); Flutter – no front task<br>**Daniela Martínez:** back – `AuthResponse`, `UserBasicDTO`, `AuthExceptionHandler`<br>**Nicolás Godoy:** _TBD_ |
| f. External service | Google Calendar import | _TBD_ | **Miguel Cabrera:** Flutter – `google_service`, `google_connect_screen`, `google_calendar_screen`, `google_auth_url_response`<br>**Joel Niño:** back – `GoogleOAuthConfig`, `GoogleAuthController`, `GoogleCalendarService`; Flutter – no front task<br>**Sofía Arias:** back – `GoogleImportController`, `GoogleScheduleImportService`<br>**Sofía Morato:** back – `GoogleCredential` model / repository, `GoogleEventMapper`, Adapter; Flutter – no front task<br>**Daniela Martínez:** back – `GoogleImportResult`<br>**Nicolás Godoy:** _TBD_ |

### 4.2 Kotlin app

| Item | Feature | Description | Responsible(s) and contribution |
|---|---|---|---|
| a. Sensor | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |
| b. Type 2 BQ | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |
| c. Context aware | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |
| d. Smart feature | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |
| e. Authentication | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |
| f. External service | _TBD_ | _TBD_ | **Daniela Martínez:** _TBD_<br>**Sofía Arias:** _TBD_ |

<!--
Nota 1 del enunciado: los subgrupos de 2 pueden elegir entre a) sensor y c) context aware.
Si la app de Kotlin la hacen solo Daniela y Sofía Arias, aplica.
-->

---

## 5. Implemented Views

<!--
[15 puntos individuales en viva voce] Cada integrante codifica al menos una vista y debe poder explicarla.
Vistas Flutter según el reparto del front Dart (cada persona se queda con pantallas completas y con los
modelos, servicios, providers y widgets que esas pantallas usan). Elijan cuál presenta cada uno.
-->

| View | Responsible | Description | Screenshot |
|---|---|---|---|
| Register (`register_screen`), Location permission, Interests, Schedule setup, Google connect, Google calendar | Miguel Cabrera | _TBD_ | _TBD_ |
| Gap detail, Match, Searching match, Match found, Waiting response | Miguel Cabrera | _TBD_ | _TBD_ |
| Welcome, Login, Main screen (navigation + notifications) | Joel Niño | _TBD_ | _TBD_ |
| Friends, Profile (6 screens), Match invitation, It's a match | Joel Niño | _TBD_ | _TBD_ |
| Schedule, Campus map | Sofía Morato | _TBD_ | _TBD_ |
| Create open table, My open tables, Open table detail, Recommendations (integration) | Sofía Morato | _TBD_ | _TBD_ |
| _TBD_ (Kotlin) | Daniela Martínez | _TBD_ | _TBD_ |
| _TBD_ (Kotlin) | Sofía Arias | _TBD_ | _TBD_ |
| _TBD_ | Nicolás Godoy | _TBD_ | _TBD_ |

---

## 6. Ethics Video

**Video link:** _TBD_

---

## 7. Repository Evidence and Collaboration

<!--
Sin evidencia de colaboración, los multiplicadores quedan en 0 y la nota del sprint es 0.
Dato del backend (git): 39 pull requests fusionados (#2 a #80), con ramas por persona y tema
(ej. Sofia-Morato-Adapter-Pattern, Joel-Strategy-Design-Pattern, MIGUEL-BQ5-INDIVIDUAL).
Ojo: en main aparecen como "Merge pull request", no como squash; si el curso exige squash and merge, revísenlo.
Falta el frontend.
-->

**Kanban board:** _TBD_

| Evidence | Details |
|---|---|
| Issues | _TBD_ |
| Milestones | _TBD_ |
| Pull requests | Backend: 39 merged pull requests (#2–#80), one branch per member and feature. Frontend: _TBD_ |
| Commit conventions | _TBD_ |

_TBD: short description of how the team organized and reviewed the work._
