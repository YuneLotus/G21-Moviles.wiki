# Sprint 3 - Deliverable

## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Local Storage](#4-local-storage)
5. [Multi-threading](#5-multi-threading)
6. [Caching](#6-caching)
7. [Ethics Video](#7-ethics-video)
8. [Repository Evidence and Collaboration](#8-repository-evidence-and-collaboration)

### Team Responsibilities Overview

| Member | BQ | Platform | Strategy |
|---|---|---|---|
| Joel Niño | BQ 6 | Flutter | Local storage, eventual connectivity, caching and multi-threading of the login, main, friends, match and Open Table photo screens |
| Sofía Morato | BQ 4 and BQ 8 | Flutter | Shared infrastructure (connectivity service, pending actions queue, SQLite modules), local storage, eventual connectivity, caching and multi-threading of the schedule, Open Tables and recommendations screens |
| Miguel Cabrera | BQ 10 | Flutter | |
| Sofía Arias | BQ 2 | Kotlin | |
| Daniela Martínez | BQ 1 | Kotlin | |
| Nicolás Godoy | BQ 14 | Backend | |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin)

---

### Diagram Source Files

| Owner | Editable diagram file |
|---|---|
| Sofía Morato and Joel Niño | s3-eventual-connectivity-read-path.drawio, s3-eventual-connectivity-write-path.drawio |
| Miguel Cabrera | |
| Sofía Arias | |
| Daniela Martínez | |
| Nicolás Godoy | |

---

## 1. Features

### 1.1 All implemented functionalities

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| 1 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera, Joel Niño (welcome, login, API client), Sofía Morato (secure token storage) | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias |
| 2 | Onboarding: interests and location permission | After registering, students choose their interests and give location permission so the app can work with their place on campus. | Miguel Cabrera, Sofía Morato (location permission screen) | Daniela Martínez, Miguel Cabrera | Sofía Arias |
| 3 | Class schedule (manual) | Students add their class blocks by day and time and see their weekly schedule with their classes and free gaps. | Miguel Cabrera, Sofía Morato (schedule view); Sprint 3: Sofía Morato (the schedule is saved in SQLite and shown without a connection; the list of the day is built in an isolate) | Sofía Morato | Sofía Arias |
| 4 | Schedule import from Google Calendar | Students connect their Google account and import their classes from Google Calendar instead of typing them. | Miguel Cabrera, Joel Niño (Google connect screen), Sofía Morato (Google service) | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias |
| 5 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. Students can also generate them on demand. | Miguel Cabrera | Miguel Cabrera | Daniela Martínez |
| 6 | Matching between free gaps | From a free gap, students search for another student who is free at the same time. They can search by career or by shared interests, see the match found, and send a request. | Miguel Cabrera | Joel Niño, Daniela Martínez | Daniela Martínez |
| 7 | Match invitations and responses | Students receive match invitations, accept or reject them, and see the "It's a match" confirmation. Matches that already ended are marked as completed automatically. | Joel Niño (invitation, it's a match), Miguel Cabrera; Sprint 3: Joel Niño (invitations, matches and It's a match are saved in SQLite; accepting or declining without a connection goes to the pending actions queue) | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez |
| 8 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño; Sprint 3: Joel Niño (friends and requests are saved in SQLite; requests go to the queue without a connection; the search has an LRU cache) | Joel Niño | Daniela Martínez |
| 9 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. The main screen checks for new notifications regularly and opens the match invitation when one arrives. | Joel Niño (main screen, notification service); Sprint 3: Joel Niño (notifications are saved in SQLite; the check every 10 seconds is paused without a connection) | Miguel Cabrera | Daniela Martínez |
| 10 | GPS location and building detection | The app reads the phone's GPS and the backend finds the campus building the student is in. | Miguel Cabrera, Joel Niño (location log service), Sofía Morato (location banner); Sprint 3: Sofía Morato (the last building is saved in SharedPreferences and shown without a connection) | Sofía Morato, Joel Niño, Sofía Arias | Sofía Arias |
| 11 | Campus map | Students see the campus buildings and their current location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera | Sofía Arias |
| 12 | Nearby friends alert | When the student enters a different building, the app shows which friends are in that building and vibrates. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias |
| 13 | Open Tables | Students create an Open Table in four steps (activity, description, participants, location), see their own tables, open a table's details, and join other tables. Tables that already ended are closed automatically. | Sofía Morato (create, my tables, map), Miguel Cabrera, Joel Niño (Open Table models); Sprint 3: Sofía Morato (lists, detail and catalogs saved locally; join and leave go to the queue; LRU cache of the detail with an expiry policy; cached avatars), Joel Niño (the wizard preselects the favorite activity, BQ 6) | Sofía Arias, Miguel Cabrera | Sofía Arias |
| 14 | Open Table abandonment tracking | When a student leaves the creation wizard without publishing, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño; Sprint 3: Sofía Morato (the report goes through the queue when there is no connection) | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias |
| 15 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there that fit their upcoming gaps. | Sofía Morato (recommendations screen), Miguel Cabrera, Joel Niño (Open Table models); Sprint 3: Sofía Morato (the last answer is saved in Hive and shown at once, then updated by the network) | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez, Sofía Arias |
| 16 | Analytics endpoints and web dashboard | The backend answers each BQ through its own endpoint, and a web dashboard shows all the answers as charts grouped by type, with period and Top N filters. | – | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | –  |
| 17 | Mandatory photo when creating an Open Table | When a student creates an Open Table, the wizard asks for a photo taken with the camera or picked from the gallery. The photo is sent with the table and shown in the table detail. | Joel Niño (takePhoto and the camera permission in the Open Table wizard, OpenTablePhoto); Sprint 3: Joel Niño (the photo is compressed in an isolate, kept in pending_photos until the table is published and shown with an image cache) | Joel Niño | Sofía Arias |
| 18 | Use of the app without a connection | Students can open the app, see what they saw before and keep using the screens that do not need the network. What they do without a connection is saved and sent by itself when the connection returns. | Sofía Morato, Joel Niño, Miguel Cabrera | – | Sofía Arias, Daniela Martínez |
| 19 | Favorite activity in Open Table creation | The Open Table wizard opens with the activity that the student chooses most often already selected. | Joel Niño | Joel Niño | – |
| 20 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | – |
| 21 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low and back to light mode when it is bright. | Sofía Morato | – | – |

### 1.2 Improvements to the Sprint 2 features (Sofía Morato and Joel Niño)

| Feature | What we changed | Who | Pull requests |
|---|---|---|---|
| Whole Flutter app | We refactored the app to MVVM (views and ViewModels) and added unit tests for the main ViewModels. | Sofía Morato | Front #43 |
| Backend | We reorganized the backend in MVC layers (model, controller, view) and added ownership checks and business rules in the modules. | Joel Niño | Back #87, #88 |
| Mandatory photo in Open Tables | The photo is taken with the camera and sent with the table. | Joel Niño | Front #44, back #89 |
| Dark and light mode | The theme follows the light sensor. | Sofía Morato | Front #46 |
| Gap reminders | The reminder uses the time at which the student usually opens the app (BQ 4). | Sofía Morato | Front #47, back #91 |

---

## 2. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 1 | | | Daniela Martínez | | | |
| 2 | | | Sofía Arias | | | |
| 4 | How long after a gap starts do students open the app? | Type 2 | Sofía Morato | GET /analytics/app-open-delay?since={dateTime} and GET /analytics/app-open-delay/user/{userId}?since={dateTime} | We want to know if the app reaches students while the gap is still usable. The app uses the answer to change an existing function: the reminder of each gap is sent at the time the student usually opens the app, so it is Type 2. | Dashboard: the share of gaps in each range of minutes (0-5, 5-15, 15-30, 30+ and not opened), the most frequent range and the average. In the app: the minutes of the reminder of the student. |
| 6 | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | Type 2 | Joel Niño | GET /analytics/preferred-activity?since={dateTime} and GET /analytics/preferred-activity/user/{userId}?since={dateTime} | The app uses the answer inside the Open Table wizard, which opens with the favorite activity of the student already selected and a small "Tu favorita" label. It changes how an existing screen behaves, so it is Type 2. | Dashboard: the most preferred activity, the share of students who always repeat the same one and bars with the most preferred activities. In the app: the preselected activity. |
| 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | GET /analytics/activities/unused?since={dateTime}&limit={n} | The answer decides if an activity is kept, changed or removed from the catalog, so it is Type 3. An activity is NEVER when it has no tables, RARELY when it has less than 5 % of the tables of the period (less than 1 of every 20) and OK otherwise. | Dashboard: how many activities are never chosen and which ones, and bars from the least to the most chosen with NEVER and RARELY highlighted. |
| 10 | | | Miguel Cabrera | | | |
| 14 | | | Nicolás Godoy | | | |

### 2.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 3 wording | What changed and why |
|---|---|---|---|
| 1 | | | Daniela Martínez |
| 2 | | | Sofía Arias |
| 4 | How long after a gap starts do students open the app? | Unchanged | We kept the same question. |
| 6 | Which parts of the app do students spend the most time in during a gap? | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | The app does not track the time spent on each screen, but every Open Table already stores its activity. We changed to a question that our data can answer and that the app can use right away to preselect the activity in the wizard. |
| 8 | Which Gap features do students stop using after their first week? | Which activities are never or rarely chosen when creating Open Tables? | We do not track the use of each feature by week, but we do store the activity of each Open Table. This new question tells us which activities of the catalog nobody uses, so we can decide whether to keep, change or remove them. |
| 10 | | | Miguel Cabrera |
| 14 | | | Nicolás Godoy |

---

## 3. Eventual Connectivity

### 3.1 Flutter

#### 3.1.1 Scenarios we manage

| Scenario | What the app does |
|---|---|
| The student opens the app without a connection | The app opens with what is saved. If there is a saved session, it goes straight in. Every screen shows its own notice. |
| The connection is lost while a screen is open | The screen keeps the data it already has, shows a banner with the time of the last update and disables only the actions that need the network. |
| The student acts without a connection (join, leave, accept, send a request, report) | The action is saved in a queue of pending actions and the button changes to "Pendiente de enviar". |
| The student taps the same action many times | Only one action stays in the queue, so it is sent once. |
| The connection comes back | Each screen reloads by itself and the queue is sent in order, without the student doing anything. |
| The phone is on wifi but there is no internet | We do not trust the wifi icon. The app also sends a light request to our API with a 4 second timeout. |
| A request is too slow | Every load has a timeout (8 seconds on most screens, 15 on login and Google). The screen falls back to the saved data or to its own message, so nothing stays loading forever. |
| There is nothing saved and no connection | The screen shows its own message, with a retry when it makes sense. We never show the text of an exception. |

#### 3.1.2 Strategy

**Diagram file:** s3-eventual-connectivity-read-path.drawio · **Page:** 1. How a screen shows its data · **PNG filename:** s3-eventual-connectivity-read-path.png

![How a screen shows its data](images/s3-eventual-connectivity-read-path.png)

**Diagram file:** s3-eventual-connectivity-write-path.drawio · **Page:** 2. How an action is saved and sent · **PNG filename:** s3-eventual-connectivity-write-path.png

![How an action is saved and sent](images/s3-eventual-connectivity-write-path.png)

**Rationale:** The professor does not accept one message for the whole app, so we decided the behavior view by view. To read data we use the strategies from the slides: network falling back to cache, cache then network and cache falling back to network, and we save every network answer when it arrives (cached on network response). To change data without a connection we use a queue of pending actions saved in SQLite, so the actions survive if the student closes the app. We chose this temporary cache approach, from chapter 10 of the book, because on campus the signal comes and goes, the schedule and the tables change often and we only needed small data. We also avoided its anti-patterns: a blocked application, a message that does not say what happened, content that disappears and an unexpected result from a background process.

ConnectivityService (core/network/connectivity_service.dart) is a singleton because there is one network and every screen has to see the same state. It combines connectivity_plus with a real request to the API, and while the phone is offline it checks again every 15 seconds, because the platform only warns when the type of network changes. OfflineAwareMixin (viewmodels/offline_aware_mixin.dart) gives each ViewModel isOffline, lastUpdated, the 8 second timeout and the reload when the connection returns, and OfflineBanner shows the notice of each screen. The queue is OutboxService (core/storage/outbox_service.dart). The outbox table has a unique index on the dedupe key, so tapping Join nine times without a connection leaves one row. Rows are sent from the oldest to the newest and two flushes never run at the same time. A 409 answer counts as done, because the back already applied the action. A final 4xx answer deletes the row, because the back refused it for good (a full or ended table), except 401, 403, 408 and 429, which can pass later. A network error stops the sending without using attempts, and after 5 real failures a row is not retried. Join and leave of the same table cancel each other, and friend request accept and reject share one key, as do match invitation accept and decline.

#### 3.1.3 Sofía Morato: 8 screens

| Scenario | Screen | Strategy | Behavior without a connection | Evidence |
|---|---|---|---|---|
| Open the app | welcome_view | Works locally | It works the same. With a saved session the student goes in directly. Without one, a banner says "Sin conexión: podrás crear tu cuenta o entrar cuando vuelva internet". | <a href="images/s3-sofia-SE1.jpeg"><img src="images/s3-sofia-SE1.jpeg" width="150"></a><br><sub>SE1</sub> |
| Give location permission | location_permission_view | Works locally | The permission is a setting of the phone, so it works. A banner says "Tu edificio se calculará cuando vuelva la conexión". | <a href="images/s3-sofia-SE2.jpeg"><img src="images/s3-sofia-SE2.jpeg" width="150"></a><br><sub>SE2</sub> |
| See my schedule | schedule_view | Network falling back to cache | Classes and gaps come from SQLite, with "Sin conexión · mostrando tu último horario" and the time of the last update. generateWeek is not called. The reminders keep working because they are local. | <a href="images/s3-sofia-SE3.jpeg"><img src="images/s3-sofia-SE3.jpeg" width="150"></a><br><sub>SE3</sub> |
| See the Open Tables | open_tables_view | Network falling back to cache | The list comes from open_tables_cache (ALL) in read-only mode. The Join button is disabled with "Necesitas conexión para unirte". The location banner shows "Último edificio: ML · hace N min" from SharedPreferences and no location is sent. | <a href="images/s3-sofia-SE4a.jpeg"><img src="images/s3-sofia-SE4a.jpeg" width="150"></a><br><sub>SE4a</sub><br><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="150"></a><br><sub>SE4b-SC6</sub> |
| See my Open Tables | my_open_tables_view | Network falling back to cache | The MINE list comes from SQLite, with "Sin conexión · mostrando tus mesas guardadas". | <a href="images/s3-sofia-SE5.jpeg"><img src="images/s3-sofia-SE5.jpeg" width="150"></a><br><sub>SE5</sub> |
| Create an Open Table | create_open_table_view | Cache falling back to network (catalogs) | Activities and buildings come from the files in catalogs/. The network is only asked if there is no file or the file is older than 24 hours and there is a connection. The student can fill the whole wizard. Publish is disabled with "Publicar necesita conexión; no perderás lo que llenaste". | <a href="images/s3-sofia-SE6.jpeg"><img src="images/s3-sofia-SE6.jpeg" width="150"></a><br><sub>SE6</sub> |
| Leave the wizard | create_open_table_view | Pending actions queue | The abandonment report goes to the queue with the key open_table_abandonment:userId:time the wizard was opened, so it is sent once. The app opening is queued as app_session, with no key because every opening is a different event. | <a href="images/s3-sofia-SE10.png"><img src="images/s3-sofia-SE10.png" width="150"></a><br><sub>SE10</sub><br><a href="images/s3-sofia-SE11.png"><img src="images/s3-sofia-SE11.png" width="150"></a><br><sub>SE11</sub> |
| See a table | open_table_detail_view | Network falling back to cache | The detail comes from memory (LRU), then from SQLite and then from the network. The banner says "Sin conexión · mostrando el último detalle guardado". If that table was never saved, the screen says "Sin conexión y aún no tenemos esta mesa guardada". | <a href="images/s3-sofia-SE7.jpeg"><img src="images/s3-sofia-SE7.jpeg" width="150"></a><br><sub>SE7</sub> |
| Join or leave a table | open_table_detail_view | Pending actions queue | The action is queued, the button changes to "Pendiente de enviar", a message says "Se enviará cuando vuelva la conexión" and "Cancelar solicitud" removes it. When the queue sends it, the screen reloads and tells the student if the back refused it. | <a href="images/s3-sofia-SE9a.jpeg"><img src="images/s3-sofia-SE9a.jpeg" width="150"></a><br><sub>SE9a</sub><br><a href="images/s3-sofia-SE9b.png"><img src="images/s3-sofia-SE9b.png" width="150"></a><br><sub>SE9b</sub> |
| See recommendations | recommendations_view | Cache then network | The last answer is read from Hive and shown at once. If there is a connection, it is updated. The banner says "Sin conexión · mostrando tus últimas recomendaciones". With nothing saved the screen says "Sin conexión y aún no tenemos recomendaciones guardadas". | <a href="images/s3-sofia-SE13.jpeg"><img src="images/s3-sofia-SE13.jpeg" width="150"></a><br><sub>SE13</sub> |

**Rationale:** For the schedule, the tables and the detail we use network falling back to cache, because we want fresh data when the network answers, but a student with a bad signal still needs to see the last data. Recommendations use cache then network because a Hive object is read at once and the screen can show it while the network answers. The catalogs of the wizard almost never change, so we use cache falling back to network with 24 hours. Join, leave, abandonment and the app opening use the queue because they are actions of the student that must not be lost. Welcome and location permission need no network, so we only inform.

#### 3.1.4 Joel Niño: 9 screens and the Open Table photo

| Scenario | Screen | Strategy | Behavior without a connection | Evidence |
|---|---|---|---|---|
| Log in | login_view | Network only | The login needs the back. A banner says "Necesitas conexión para iniciar sesión" and the Reintentar button checks the connection for real. It has a 15 second timeout, so it never stays loading. | <a href="images/s3-joel-E1.jpeg"><img src="images/s3-joel-E1.jpeg" width="150"></a><br><sub>E1</sub> |
| Use the main screen | main_view | Polling paused | Navigation between tabs is local and it opens the last tab (main_last_tab). The check for notifications every 10 seconds is paused and starts again as soon as the connection returns. The notifications come from SQLite. The banner says "Sin conexión · navegación local activa · N notificaciones guardadas". | <a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="150"></a><br><sub>E3-E9</sub> |
| See friends | friends_view | Network falling back to cache and pending actions queue | Friends and requests come from SQLite, with "Sin conexión · mostrando tus amigos guardados". The search is disabled with "Buscar usuarios necesita conexión". Sending, accepting or rejecting a request is queued and the button says "Pendiente de enviar". | <a href="images/s3-joel-E5.jpeg"><img src="images/s3-joel-E5.jpeg" width="150"></a><br><sub>E5</sub><br><a href="images/s3-joel-E6.png"><img src="images/s3-joel-E6.png" width="150"></a><br><sub>E6</sub><br><a href="images/s3-joel-E7.jpeg"><img src="images/s3-joel-E7.jpeg" width="150"></a><br><sub>E7</sub><br><a href="images/s3-joel-E8.jpeg"><img src="images/s3-joel-E8.jpeg" width="150"></a><br><sub>E8</sub> |
| See my match | match_view | Network falling back to cache | The active gap and the match come from Hive and SQLite, with "Sin conexión · mostrando tu gap y tu match guardados". The button says "Buscar un match necesita conexión". | <a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="150"></a><br><sub>E3-E9</sub> |
| Search for a match | searching_match_view | Cancel and retry | If the connection is lost during the search, it is cancelled with "Se perdió la conexión durante la búsqueda" and a Reintentar button. | <a href="images/s3-joel-E10.jpeg"><img src="images/s3-joel-E10.jpeg" width="150"></a><br><sub>E10</sub> |
| Wait for an answer | waiting_view | Polling paused | The check every 3 seconds is paused. The banner says "Sin conexión · revisión en pausa" and the last saved state stays on screen. | |
| Receive an invitation | match_invitation_view | Network falling back to cache and pending actions queue | The saved invitation opens. Accepting or declining is queued with the key match_invitation_id and the button says "Pendiente de enviar". If it was never saved, the screen has its own message with Reintentar. | |
| See "It's a match" | its_a_match_view | Network falling back to cache | The saved match is shown in read-only mode, with "Sin conexión · mostrando el match guardado" and "Actualizar necesita conexión". | <a href="images/s3-joel-E15.png"><img src="images/s3-joel-E15.png" width="150"></a><br><sub>E15</sub> |
| Connect Google | google_connect_view | Network only | The button is disabled with "Conectar Google necesita conexión", because the sign in happens on Google's servers. | <a href="images/s3-joel-E16.jpeg"><img src="images/s3-joel-E16.jpeg" width="150"></a><br><sub>E16</sub> |
| Take the table photo | create_open_table_view (only the photo) | Local file and pending actions queue | The photo is copied to pending_photos/. If the app is closed or there is no connection, the wizard recovers it when it opens. The upload is multipart, so a special handler queues it with the key photo_upload:path. | <a href="images/s3-joel-E17a.jpeg"><img src="images/s3-joel-E17a.jpeg" width="150"></a><br><sub>E17a</sub><br><a href="images/s3-joel-E17b.jpeg"><img src="images/s3-joel-E17b.jpeg" width="150"></a><br><sub>E17b</sub> |

**Rationale:** Login and Google are network only because nothing useful can be done without the back, so we explain it and give a way to retry. The two timers (notifications every 10 seconds and the wait every 3 seconds) are paused without a connection so they do not waste battery or pile up failed requests, and they restart as soon as the connection returns. Friends, match, invitation and "It's a match" show what is saved because the student still wants to see them. The keys of the queue are friend_request_send:id, friend_request_id (shared by accept and reject, so there is only one decision per request), match_invitation_id (shared by accept and decline) and photo_upload:path.

#### 3.1.5 Miguel Cabrera

### 3.2 Kotlin

#### 3.2.1 Sofía Arias

#### 3.2.2 Daniela Martínez

---

## 4. Local Storage

### 4.1 Flutter

#### 4.1.1 Strategy

We use one SQLite database for the whole app, gapfinder.db (core/storage/app_database.dart). Each teammate describes their tables in a DatabaseModule and adds it in one line to databaseModules. The tables are created every time the database opens, with CREATE TABLE IF NOT EXISTS, so nobody has to coordinate versions or write migrations. Every row keeps saved_at, so the screens can say "updated at HH:mm".

**Rationale:** We chose each storage with the questions from the slides: does the data have to be private to the app, is it needed when the app starts, is it structured, and does it have to survive between sessions? All our data is private and persistent, because eventual connectivity needs it when the student opens the app without internet. We use SQLite for structured lists that we filter by user or by type and replace as a whole with the last network answer, in one transaction. We use Hive for one complete object that is read at once by a known key. We use files for JSON documents and for big or binary content. We use SharedPreferences for one small value. Saving never blocks or breaks the screen: the ViewModels do not wait for it and an error is only printed. We save only after the network answered well.

#### 4.1.2 Sofía Morato

| Data | Storage | File | Why | Evidence |
|---|---|---|---|---|
| Classes (class_blocks) and gaps (gaps) | SQLite | data/local/sofia/sofia_database_module.dart, class_block_dao.dart, gap_dao.dart | They are lists per user that are replaced as a whole with each answer. | <a href="images/s3-sofia-S2.png"><img src="images/s3-sofia-S2.png" width="150"></a><br><sub>S2</sub><br><a href="images/s3-sofia-S3.png"><img src="images/s3-sofia-S3.png" width="150"></a><br><sub>S3</sub> |
| Open Tables lists (open_tables_cache, key id + list_type: ALL or MINE) | SQLite | open_table_cache_dao.dart | The same table can be in both lists, so the key has two columns and each list is replaced on its own. | <a href="images/s3-sofia-S4.png"><img src="images/s3-sofia-S4.png" width="150"></a><br><sub>S4</sub><br><a href="images/s3-sofia-S5.png"><img src="images/s3-sofia-S5.png" width="150"></a><br><sub>S5</sub> |
| Table detail and participants (open_table_details) | SQLite | open_table_detail_dao.dart | The detail is looked up by id when the memory cache has nothing. | <a href="images/s3-sofia-S6.png"><img src="images/s3-sofia-S6.png" width="150"></a><br><sub>S6</sub> |
| Last recommendation of each user (key last_userId, box sofia_recommendations) | Hive | recommendations_hive_store.dart | It is one complete object read by key, and it is shown at once when the screen opens. | <a href="images/s3-sofia-S7.png"><img src="images/s3-sofia-S7.png" width="150"></a><br><sub>S7</sub> |
| Catalogs of activities and buildings (catalogs/activities.json, catalogs/buildings.json) | Local file | catalog_file_store.dart | They are structured JSON that almost never changes. We use them for 24 hours before asking the network again. | <a href="images/s3-sofia-S8.png"><img src="images/s3-sofia-S8.png" width="150"></a><br><sub>S8</sub> |
| Last building (last_building_name, last_building_at) and the reminders switch | SharedPreferences | last_building_prefs.dart | They are tiny values. | |
| Tests of the DAOs | | test/data/local/sofia_dao_test.dart | We tested that each list is replaced and read back, that ALL and MINE are independent and that logout removes only the data of that user. | <a href="images/s3-sofia-S1a.png"><img src="images/s3-sofia-S1a.png" width="150"></a><br><sub>S1a</sub> |

On logout, sofia_local_cache.dart removes what was saved for that user, so the next person on the phone does not see it. The catalogs stay because they are the same for everyone.

#### 4.1.3 Joel Niño

| Data | Storage | File | Why | Evidence |
|---|---|---|---|---|
| Friends, friend requests, notifications (with is_read) and matches (with gap_id) | SQLite | data/local/joel/joel_database_module.dart, json_row_dao.dart and one DAO per table | They are lists filtered by user. Each row keeps the whole object as JSON plus the columns used to filter, because the models are nested. One generic DAO serves the four tables. | <a href="images/s3-joel-4a.jpeg"><img src="images/s3-joel-4a.jpeg" width="150"></a><br><sub>4a</sub><br><a href="images/s3-joel-4b.jpeg"><img src="images/s3-joel-4b.jpeg" width="150"></a><br><sub>4b</sub><br><a href="images/s3-joel-5.jpeg"><img src="images/s3-joel-5.jpeg" width="150"></a><br><sub>5</sub><br><a href="images/s3-joel-6.jpeg"><img src="images/s3-joel-6.jpeg" width="150"></a><br><sub>6</sub> |
| Profile of the user (key profile_userId) and his gaps (key gaps_userId), box joel_user_profile | Hive | user_profile_store.dart, user_gaps_store.dart | Each is one object read by key. With the gaps saved, the Match tab knows the active gap without a connection. | <a href="images/s3-joel-3.jpeg"><img src="images/s3-joel-3.jpeg" width="150"></a><br><sub>3</sub> |
| Photo of the table (pending_photos/timestamp.jpg) | Local file | pending_photo_store.dart | A photo is a big binary file, and the camera leaves it in a temporary folder that the system can clean. It is deleted when the table is published. | <a href="images/s3-joel-8a-1.jpeg"><img src="images/s3-joel-8a-1.jpeg" width="150"></a><br><sub>8a-1</sub><br><a href="images/s3-joel-8c.jpeg"><img src="images/s3-joel-8c.jpeg" width="150"></a><br><sub>8c</sub><br><a href="images/s3-joel-9a-1.jpeg"><img src="images/s3-joel-9a-1.jpeg" width="150"></a><br><sub>9a-1</sub> |
| Last tab (main_last_tab), path of the pending photo and favorite activity (preferred_activity_userId) | SharedPreferences | main_tab_prefs.dart, preferred_activity_prefs.dart | They are single small values. The favorite activity lets the wizard preselect it without a connection. | <a href="images/s3-joel-7a.jpeg"><img src="images/s3-joel-7a.jpeg" width="150"></a><br><sub>7a</sub><br><a href="images/s3-joel-8b.jpeg"><img src="images/s3-joel-8b.jpeg" width="150"></a><br><sub>8b</sub><br><a href="images/s3-joel-9b.jpeg"><img src="images/s3-joel-9b.jpeg" width="150"></a><br><sub>9b</sub> |

#### 4.1.4 Miguel Cabrera

### 4.2 Kotlin

#### 4.2.1 Sofía Arias

#### 4.2.2 Daniela Martínez

---

## 5. Multi-threading

### 5.1 Flutter

#### 5.1.1 Strategy

Flutter runs on one thread, the main isolate, and only that thread can draw the screen. If a long task runs there, the app freezes. Following chapter 12 of the book, we send the heavy work to another place and only the result comes back to be shown. We use four techniques: a Future with a handler (.then and .catchError) for actions that must not make the student wait; a Future with a handler and async/await for loads where the next step needs the result; an Isolate for heavy CPU work, which has its own memory, so its function is at the top level and receives only simple data; and a Stream for events that arrive over time.

#### 5.1.2 Sofía Morato

| Strategy | Where | What it does and why | Evidence |
|---|---|---|---|
| Isolate | viewmodels/schedule/schedule_view_model.dart (_buildTodayItems) and schedule_processing.dart (processSchedule) | Today's classes and gaps are filtered, mixed and sorted by time inside Isolate.run. The function receives only maps with numbers and text. It runs for the schedule that comes from the network and for the one that comes from SQLite. We moved it out of the main isolate so that the main isolate only draws. | <a href="images/s3-sofia-SM2a.png"><img src="images/s3-sofia-SM2a.png" width="150"></a><br><sub>SM2a</sub><br><a href="images/s3-sofia-SM2b.png"><img src="images/s3-sofia-SM2b.png" width="150"></a><br><sub>SM2b</sub><br><a href="images/s3-sofia-SM2c.png"><img src="images/s3-sofia-SM2c.png" width="150"></a><br><sub>SM2c</sub> |
| Future with handler and async/await | viewmodels/recommendations/recommendations_view_model.dart (refresh) | await waits for the whole chain. A timeout limits it to 8 seconds, .then saves the answer in Hive and shows it, and .catchError keeps the saved answer or throws if there is none. The screen needs the answer, but the saved one must stay if the network fails. | <a href="images/s3-sofia-SM4a.png"><img src="images/s3-sofia-SM4a.png" width="150"></a><br><sub>SM4a</sub><br><a href="images/s3-sofia-SM4b.png"><img src="images/s3-sofia-SM4b.png" width="150"></a><br><sub>SM4b</sub> |
| Future with handler | viewmodels/open_tables/create_open_table_view_model.dart (reportAbandonment) | The abandonment report is not awaited. .catchError handles a failure and the student leaves the wizard without waiting. | <a href="images/s3-sofia-SM3.png"><img src="images/s3-sofia-SM3.png" width="150"></a><br><sub>SM3</sub> |
| Stream | viewmodels/offline_aware_mixin.dart and viewmodels/theme/theme_controller.dart | The connectivity stream reloads the screens by itself. The light sensor stream switches to dark mode below 10 lux and to light mode above 30 lux. | <a href="images/s3-sofia-SM5a.png"><img src="images/s3-sofia-SM5a.png" width="150"></a><br><sub>SM5a</sub><br><a href="images/s3-sofia-SM5b-code.png"><img src="images/s3-sofia-SM5b-code.png" width="150"></a><br><sub>SM5b-code</sub><br><a href="images/s3-sofia-SM5b-dark.png"><img src="images/s3-sofia-SM5b-dark.png" width="150"></a><br><sub>SM5b-dark</sub><br><a href="images/s3-sofia-SM5c-light.png"><img src="images/s3-sofia-SM5c-light.png" width="150"></a><br><sub>SM5c-light</sub> |
| Future | viewmodels/auth/location_permission_view_model.dart | The permission dialog answers once, so one await is enough. | |
| Tests | test/viewmodels/schedule_view_model_test.dart and recommendations_view_model_test.dart | We tested that the schedule is sorted, that errors are shown and that the saved recommendation stays when the network fails. | <a href="images/s3-sofia-SM1a.png"><img src="images/s3-sofia-SM1a.png" width="150"></a><br><sub>SM1a</sub> |

#### 5.1.3 Joel Niño

| Strategy | Where | What it does and why | Evidence |
|---|---|---|---|
| Isolate | viewmodels/open_tables/create_open_table_view_model.dart (_compressPhoto) and core/utils/photo_compression.dart (compressPhoto) | The photo of the table is rotated if needed, reduced to a width of 1080 px keeping the proportion and encoded as JPEG with quality 80, inside Isolate.run. Decoding and encoding a photo is heavy CPU work, so compressPhoto is a top-level function that receives only bytes. The log shows that takePhoto runs in main and compressPhoto in _RemoteRunner, and the photo went from 296.3 KB to 218.1 KB. The file is only replaced if the result is lighter. | <a href="images/s3-joel-M2a.png"><img src="images/s3-joel-M2a.png" width="150"></a><br><sub>M2a</sub><br><a href="images/s3-joel-M2b.jpeg"><img src="images/s3-joel-M2b.jpeg" width="150"></a><br><sub>M2b</sub> |
| Future with handler and async/await | viewmodels/match/match_view_model.dart (refresh) | await waits for the active gap, because the match search needs it first. Then the match is handled with .then (apply the result) and .catchError (do not stay loading). | <a href="images/s3-joel-M4a.jpeg"><img src="images/s3-joel-M4a.jpeg" width="150"></a><br><sub>M4a</sub><br><a href="images/s3-joel-M4b.jpeg"><img src="images/s3-joel-M4b.jpeg" width="150"></a><br><sub>M4b</sub> |
| Future with handler | viewmodels/friends/friends_view_model.dart (sendFriendRequest) and viewmodels/main/main_view_model.dart (registerAppOpen) | The result is handled with .then and .catchError instead of await with try/catch. | <a href="images/s3-joel-M3a.jpeg"><img src="images/s3-joel-M3a.jpeg" width="150"></a><br><sub>M3a</sub><br><a href="images/s3-joel-M3b.jpeg"><img src="images/s3-joel-M3b.jpeg" width="150"></a><br><sub>M3b</sub><br><a href="images/s3-joel-M3d.jpeg"><img src="images/s3-joel-M3d.jpeg" width="150"></a><br><sub>M3d</sub><br><a href="images/s3-joel-M3e.jpeg"><img src="images/s3-joel-M3e.jpeg" width="150"></a><br><sub>M3e</sub><br><a href="images/s3-joel-M3f.jpeg"><img src="images/s3-joel-M3f.jpeg" width="150"></a><br><sub>M3f</sub> |
| Stream | friends_view_model.dart (keys of the queue), main_view_model.dart (invitation events), match_view_model.dart (connectivity) and waiting_view_model.dart (polling) | Events that arrive over time, and the screens listen to them. | <a href="images/s3-joel-M5a.png"><img src="images/s3-joel-M5a.png" width="150"></a><br><sub>M5a</sub><br><a href="images/s3-joel-M5b.png"><img src="images/s3-joel-M5b.png" width="150"></a><br><sub>M5b</sub><br><a href="images/s3-joel-M5c.png"><img src="images/s3-joel-M5c.png" width="150"></a><br><sub>M5c</sub><br><a href="images/s3-joel-M5d.png"><img src="images/s3-joel-M5d.png" width="150"></a><br><sub>M5d</sub> |

#### 5.1.4 Miguel Cabrera

### 5.2 Kotlin

#### 5.2.1 Sofía Arias

#### 5.2.2 Daniela Martínez

---

## 6. Caching

### 6.1 Flutter

#### 6.1.1 Strategy: LRU cache with an expiry policy

The professor asked us to use the LRU as it comes and to specialize it with an expiry policy. The shared class is LruCache (core/cache/lru_cache.dart), and the policy is in core/cache/expiry_policy.dart (Joel).

**Rationale:** A cache keeps recent data in memory so the app does not ask again, but memory is small, so we need a rule for what leaves. LruCache is built on a LinkedHashMap, which is a hash map that remembers the order. The first entry is always the one used the longest time ago, and the last one is the most recent. Looking up a key, marking it as recent (remove it and insert it at the end) and removing the oldest all take O(1). A plain list would need O(n). Its parameters are maxEntries (when it is passed, the first entry leaves), name (for the log) and a ttl or an expiryPolicy. The ExpiryPolicy is an object that is asked how long an entry lives when it is created, updated or read. FixedExpiry is the old ttl, SlidingExpiry renews the time with each read, and ValueBasedExpiry calculates the time from the value. A cache made only with a ttl behaves as before, so the existing tests did not change. The cache also counts hits, misses, expired, evicted and removed entries, and describe() prints them in one line, for example: [LRU detalle mesa] hits=1 misses=1 size=1/20 expired=0 evicted=0 removed=0. The cache is not the same as local storage: it lives in memory, it is temporary and it can be lost without damage, while local storage survives restarts and is what the app uses without a connection. The order we use is memory, then SQLite, then the network.

#### 6.1.2 Sofía Morato

| What | File | Parameters and why | Evidence |
|---|---|---|---|
| LRU of table details | viewmodels/open_tables/open_table_detail_view_model.dart | 20 entries: in one gap a student looks at about 5 to 10 tables, going back and forth, so 20 covers the whole session. The life of an entry depends on the table (detailExpiry): at most 5 minutes, because people join and leave all the time; less if the table is about to end (the time that is left, never under 30 seconds); and 15 minutes if the table is already COMPLETED, because it does not change anymore. Joining, leaving or the queue sending the action removes that table from the cache, so the next load is a real one. | <a href="images/s3-sofia-SC1a.png"><img src="images/s3-sofia-SC1a.png" width="150"></a><br><sub>SC1a</sub><br><a href="images/s3-sofia-SC2a.png"><img src="images/s3-sofia-SC2a.png" width="150"></a><br><sub>SC2a</sub><br><a href="images/s3-sofia-SC2b.png"><img src="images/s3-sofia-SC2b.png" width="150"></a><br><sub>SC2b</sub><br><a href="images/s3-sofia-SC3.png"><img src="images/s3-sofia-SC3.png" width="150"></a><br><sub>SC3</sub><br><a href="images/s3-sofia-SC4a.png"><img src="images/s3-sofia-SC4a.png" width="150"></a><br><sub>SC4a</sub><br><a href="images/s3-sofia-SC4b.png"><img src="images/s3-sofia-SC4b.png" width="150"></a><br><sub>SC4b</sub><br><a href="images/s3-sofia-SC5.png"><img src="images/s3-sofia-SC5.png" width="150"></a><br><sub>SC5</sub> |
| Image cache of avatars | views/widgets/open_tables/cached_avatar.dart | cached_network_image keeps the avatar of the creator in memory and on disk. It shows a placeholder while loading and the initials if there is no URL or it fails, and it still shows without a connection after being seen once. | <a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="150"></a><br><sub>SE4b-SC6</sub> |

#### 6.1.3 Joel Niño

| What | File | Parameters and why | Evidence |
|---|---|---|---|
| LRU of friend searches | viewmodels/friends/friends_view_model.dart | 15 entries: each searched text is an entry, and typing "a", "an", "ana" makes three, so 15 covers several searches and their repetitions, and each entry is only a short list. The life depends on the result (searchExpiry): 3 minutes with results and 30 seconds with none, because a new user can appear soon. The key is the text in lowercase and without extra spaces. | <a href="images/s3-joel-C2.jpeg"><img src="images/s3-joel-C2.jpeg" width="150"></a><br><sub>C2</sub><br><a href="images/s3-joel-C3a.jpeg"><img src="images/s3-joel-C3a.jpeg" width="150"></a><br><sub>C3a</sub><br><a href="images/s3-joel-C3b-1.png"><img src="images/s3-joel-C3b-1.png" width="150"></a><br><sub>C3b-1</sub><br><a href="images/s3-joel-C3b-2.png"><img src="images/s3-joel-C3b-2.png" width="150"></a><br><sub>C3b-2</sub><br><a href="images/s3-joel-C4.png"><img src="images/s3-joel-C4.png" width="150"></a><br><sub>C4</sub> |
| Image cache of table photos | views/widgets/open_tables/open_table_photo.dart | cached_network_image keeps the photo of the table in memory and on disk, with a placeholder and a camera icon if it fails and it was never cached. Open tables, my tables and the detail all use it. | <a href="images/s3-joel-C5a.jpeg"><img src="images/s3-joel-C5a.jpeg" width="150"></a><br><sub>C5a</sub><br><a href="images/s3-joel-C5b.jpeg"><img src="images/s3-joel-C5b.jpeg" width="150"></a><br><sub>C5b</sub> |

#### 6.1.4 Miguel Cabrera

### 6.2 Kotlin

#### 6.2.1 Sofía Arias

#### 6.2.2 Daniela Martínez

---

## 7. Ethics Video

**Video link:**

---

## 8. Repository Evidence and Collaboration

We have three repositories in the GapFinder-Group21 organization: the backend, the Flutter frontend and the Kotlin frontend. In Sprint 3 each piece of work went into its own branch and reached `main` through a pull request, and a teammate other than the author merged it.

### Summary

| | Backend | Flutter frontend | Kotlin frontend |
|---|---|---|---|
| Repository | [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend) | [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart) | [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin) |
| Kanban board | [Backend board](https://github.com/orgs/GapFinder-Group21/projects/2) | [Dart board](https://github.com/orgs/GapFinder-Group21/projects/4) | [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/5) |
| Merged pull requests in Sprint 3 (Sofía Morato and Joel Niño) | 6 (#87, #88, #89, #91, #92, #94) | 18 (#43 to #61, except #45) | |
| Branch naming | `Sprint3-{Member}-{Topic}-{FRONT or BACK}` | `Sprint3-{Member}-{Topic}-{FRONT or BACK}` | |

### 8.1 Sofía Morato

**Flutter.** Sofía worked on one branch per topic, and each branch started from `main` after the previous one was merged, because each topic uses the one before: Base (shared infrastructure) → Storage → Eventual Connectivity → Caching → Multithreading → LRU expiry and fixes. This way each part could be reviewed and tested alone. Joel reviewed and merged the Base pull request and Miguel merged most of the others. Commit messages say what the branch adds, for example "Eventual Connectivity: Offline support for Sofia view" and "LRU expiry policy for the table detail and offline fixes".

**Backend.** Sofía made the pull requests of BQ 8 (activities that are never or rarely chosen) and BQ 4 (delay to open the app).

| Type | Number | Title | Branch | Merged by |
|---|---|---|---|---|
| Pull request | [Front #48](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/48) | Base: Sprint 3 shared infrastructure | Sprint3-Sofia-Base-FRONT | Joel Niño |
| Pull request | [Front #49](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/49) | Sprint 3 - Local Storage | Sprint3-Sofia-Storage-FRONT | Miguel Cabrera |
| Pull request | [Front #52](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/52) | Sprint 3 - Eventual Connectivity | Sprint3-Sofia-EventualConnectivity-FRONT | Miguel Cabrera |
| Pull request | [Front #55](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/55) | Conflicts (compilation errors after merging) | Sprint3-Sofia-EventualConnectivity-FRONT | Miguel Cabrera |
| Pull request | [Front #56](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/56) | Sprint 3 - Caching | Sprint3-Sofia-Caching-FRONT | Miguel Cabrera |
| Pull request | [Front #57](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/57) | Sprint 3 - Multithreading | Sprint3-Sofia-Multithreading-FRONT | Miguel Cabrera |
| Pull request | [Front #61](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/61) | LRU expiry policy for the table detail and offline fixes | Sprint3-Sofia-LRU-Expiry-Fixes-FRONT | Miguel Cabrera |
| Pull request | [Front #43](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/43) | Refactor to MVVM and unit tests | grupal-MVVM-pattern | Joel Niño |
| Pull request | [Front #46](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/46) | Sensor - light | front-sofia-light-sensor | Joel Niño |
| Pull request | [Front #47](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/47) | BQ type 2 (BQ 4) | front-sofia-morato-bq4 | Joel Niño |
| Pull request | [Back #92](https://github.com/GapFinder-Group21/GapFinderBackend/pull/92) | Business Question Type 3 (Least Selected Activities) | Sprint3-Sofia-BQ8-type3-BACK | Miguel Cabrera |
| Pull request | [Back #91](https://github.com/GapFinder-Group21/GapFinderBackend/pull/91) | BQ 4 app open delay | Sofia-Morato-BQ4-App-Open-Delay | Joel Niño |

### 8.2 Joel Niño

**Flutter.** Joel followed the same order of branches: Storage → Eventual Connectivity → Caching → Multithreading, then the LRU expiry policy and the BQ 6 branch. The expiry policy was a shared branch (Specialization) that everybody uses, followed by one branch that uses it in the friend search. Sofía reviewed and merged all of his pull requests, and she also reviewed the BQ 6 branch because it changes the Open Table wizard, which is her screen. Commit messages start with "Sprint 3" and the topic, for example "Sprint 3 Joel caching (LRU in memory for friend search, image cache on disk for open table photos)".

**Backend.** Joel made the pull request of BQ 6 (preferred activity) and, before it, the MVC reorganization, the ownership checks and the mandatory photo.

| Type | Number | Title | Branch | Merged by |
|---|---|---|---|---|
| Pull request | [Front #50](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/50) | Sprint 3 Joel local storage | Sprint3-Joel-Storage-FRONT | Sofía Morato |
| Pull request | [Front #51](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/51) | Sprint 3 Joel eventual connectivity | Sprint3-Joel-EventualConnectivity-FRONT | Sofía Morato |
| Pull request | [Front #53](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/53) | Sprint 3 Joel caching | Sprint3-Joel-Caching-FRONT | Sofía Morato |
| Pull request | [Front #54](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/54) | Sprint 3 Joel multithreading | Sprint3-Joel-Multithreading-FRONT | Sofía Morato |
| Pull request | [Front #58](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/58) | Sprint 3 Joel BQ6 type 2: preselect the preferred activity | Sprint3-Joel-BQ6-type2-FRONT | Sofía Morato |
| Pull request | [Front #59](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/59) | LRU: expiry policy for the shared LruCache | Sprint3-Joel-LRU-Specialization-FRONT | Sofía Morato |
| Pull request | [Front #60](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/60) | LRU: expiry policy in the friend search | Sprint3-Joel-LRU-Expiry-FRONT | Sofía Morato |
| Pull request | [Front #44](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/44) | Camera sensor: required photo when creating an Open Table | joel-camera-front | Sofía Morato |
| Pull request | [Back #94](https://github.com/GapFinder-Group21/GapFinderBackend/pull/94) | Sprint 3 Joel BQ6 type 2: preferred activity | Sprint3-Joel-BQ6-type2-BACK | Sofía Morato |
| Pull request | [Back #89](https://github.com/GapFinder-Group21/GapFinderBackend/pull/89) | Camera sensor: required photo in Open Table creation | joel-sensor-camera-back | Sofía Morato |
| Pull request | [Back #88](https://github.com/GapFinder-Group21/GapFinderBackend/pull/88) | Ownership checks and business rules across modules | grupal-general-fixes | Sofía Morato |
| Pull request | [Back #87](https://github.com/GapFinder-Group21/GapFinderBackend/pull/87) | Reorganize the backend into MVC layers | Joel-arquitectural-pattern-MVC | Sofía Morato |

### 8.3 Miguel Cabrera

### 8.4 Sofía Arias

### 8.5 Daniela Martínez

### 8.6 Nicolás Godoy

### Kanban boards

We use one Kanban board per repository:

| Board | Link |
|---|---|
| Backend | [GapFinder Backend board](https://github.com/orgs/GapFinder-Group21/projects/2) |
| Flutter frontend | [GapFinder Dart board](https://github.com/orgs/GapFinder-Group21/projects/4) |
| Kotlin frontend | [GapFinder Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/5) |
