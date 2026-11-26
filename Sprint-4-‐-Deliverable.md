# Sprint 4 - Deliverable

## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Value Proposition](#3-value-proposition)
4. [Micro-optimizations](#4-micro-optimizations)
5. [Eventual Connectivity](#5-eventual-connectivity)
6. [Local Storage](#6-local-storage)
7. [Multi-threading](#7-multi-threading)
8. [Caching](#8-caching)
9. [Ethics Video](#9-ethics-video)
10. [Repository Evidence and Collaboration](#10-repository-evidence-and-collaboration)

**IMPORTANT**

To test the Google import functionality, click **"Connect with Google"**. When the browser opens the Gmail sign in window, use the account below.

| Field | Value |
|---|---|
| Email | [gapfinder1@gmail.com](mailto:gapfinder1@gmail.com) |
| Password | Gap123456 |

To see the new screens with data (matches to rate, friends to chat with and gaps to hide), you can sign in with the seed student `mateo.garcia@uniandes.edu.co`, who has 29 friends and finished matches. The password of the seed students is in the description of the Firebase invitation. A completely new account can also be created from the app.

### Team Responsibilities Overview

| Member | Platform | New feature | New view | BQ | Micro-optimization |
|---|---|---|---|---|---|
| Sofía Morato | Flutter | My matches and ratings | My matches (`/my-matches`) with the rating sheet | BQ 13 (Type 3) | Logos at the size they are drawn |
| Joel Niño | Flutter | Chat with friends | Chat with a friend (`/chat`) | BQ 14 (Type 3) | Pause the background work when the app is hidden |
| Miguel Cabrera | Flutter | Study mode (match settings) | Study mode (`/study-mode`) | BQ 15 (Type 3) | Build each tab only when it is opened |
| Sofía Arias | Kotlin | | | BQ 16 (Type 3) | |
| Daniela Martínez | Kotlin | | | BQ 17 (Type 1) | |

All the new features of the Flutter app have local storage, caching, multi-threading and eventual connectivity. Their endpoints are shared with the Kotlin app, so both apps work with the same data.

**Repositories**

| Repository | Link |
|---|---|
| Backend | [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend) |
| Frontend (Flutter / Dart) | [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart) |
| Frontend (Kotlin) | [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin) |
| Kanban boards | [Backend board](https://github.com/orgs/GapFinder-Group21/projects/8) · [Dart board](https://github.com/orgs/GapFinder-Group21/projects/7) · [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/9) |

---

## 1. Features

### 1.1 All implemented functionalities

The **Sprint** column says when each functionality was added. Functionalities 1 to 16 are from Sprint 2, 17 to 21 from Sprint 3 and 22 to 24 from Sprint 4. The Sprint 3 work on the old functionalities (local storage, eventual connectivity, caching and multi-threading) is explained in the Sprint 3 deliverable.

| # | Sprint | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|---|
| 1 | 2 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera, Joel Niño, Sofía Morato | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias, Daniela Martínez |
| 2 | 2 | Onboarding with interests and location permission | After registering, students choose their interests and give location permission. | Miguel Cabrera, Sofía Morato | Daniela Martínez, Miguel Cabrera | Sofía Arias |
| 3 | 2 | Class schedule (manual) | Students add their class blocks and see their weekly schedule with their classes and free gaps. | Miguel Cabrera, Sofía Morato | Sofía Morato | Sofía Arias, Daniela Martínez |
| 4 | 2 | Schedule import from Google Calendar | Students import their classes from Google Calendar instead of typing them. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias, Daniela Martínez |
| 5 | 2 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. | Miguel Cabrera | Miguel Cabrera | Daniela Martínez |
| 6 | 2 | Matching between free gaps | From a free gap, students search for another student who is free at the same time, by career, interests or effort, and send a request. | Miguel Cabrera | Joel Niño, Daniela Martínez | Daniela Martínez |
| 7 | 2 | Match invitations and responses | Students accept or reject match invitations and see the "It's a match" confirmation. Matches that already ended are completed automatically. | Joel Niño, Miguel Cabrera | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez |
| 8 | 2 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño | Joel Niño | Daniela Martínez |
| 9 | 2 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. | Joel Niño | Miguel Cabrera | Daniela Martínez |
| 10 | 2 | GPS location and building detection | The app reads the GPS and the backend finds the campus building the student is in. | Miguel Cabrera, Joel Niño, Sofía Morato | Sofía Morato, Joel Niño, Sofía Arias | Sofía Arias, Daniela Martínez |
| 11 | 2 | Campus map | Students see the campus buildings and their location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera | Sofía Arias |
| 12 | 2 | Nearby friends alert | When the student enters a different building, the app shows which friends are there. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias, Daniela Martínez |
| 13 | 2 | Open Tables | Students create an Open Table in four steps, see their own tables, open a table's details and join other tables. | Sofía Morato, Miguel Cabrera, Joel Niño | Sofía Arias, Miguel Cabrera | Sofía Arias, Daniela Martínez |
| 14 | 2 | Open Table abandonment tracking | When a student leaves the creation wizard, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias, Daniela Martínez |
| 15 | 2 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there. | Sofía Morato, Miguel Cabrera, Joel Niño | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez, Sofía Arias |
| 16 | 2 | Analytics endpoints and web dashboard | Each BQ has its own endpoint, and a web dashboard shows all the answers as charts grouped by type. | None | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | None |
| 17 | 3 | Photo when creating an Open Table | The wizard asks for a photo taken with the camera or picked from the gallery. | Joel Niño | Joel Niño | Sofía Arias |
| 18 | 3 | Use of the app without a connection | Students see what they saw before, and what they do without a connection is sent when it returns. | Sofía Morato, Joel Niño, Miguel Cabrera | None | Sofía Arias, Daniela Martínez |
| 19 | 3 | Favorite activity in Open Table creation | The wizard opens with the activity that the student chooses most often already selected. | Joel Niño | Joel Niño | None |
| 20 | 3 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | None |
| 21 | 3 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low. | Sofía Morato | None | None |
| 22 | **4** | My matches and ratings | Students see the history of all their matches and rate the finished ones with 1 to 5 stars and an optional comment of up to 300 characters. They see the rating the other person gave them only after they rate. A match cannot be rated twice. | Sofía Morato | Sofía Morato | Sofía Arias |
| 23 | **4** | Chat with friends | Students send and read messages with a friend whose request they accepted. It is a simple chat with one conversation screen and new messages every 5 seconds while it is open. It has no read receipts and no list of conversations. | Joel Niño | Joel Niño | |
| 24 | **4** | Study mode (match settings) | A student who is going to study hides for a while (30 min, 1 hour or until the gap ends) or hides a whole gap of the week. While it is on, they do not appear as a match candidate nor as a nearby friend. | Miguel Cabrera | Miguel Cabrera | |

The changes that the Flutter team made after the Sprint 3 oral exam are in section 1.3. The Sprint 4 backend also has a fix of the login (GapFinderBackend PR #107).

### 1.2 New views (one per teammate)

| Member | View | How the student gets there | What it has |
|---|---|---|---|
| Sofía Morato | **My matches** (`my_matches_view.dart`, route `/my-matches`) and its rating sheet | **Mis matches** button in the header of the Match tab | A summary with the average rating received and how many matches are left to rate, the chips Por calificar, Calificados and Todos, one card per match (photo, name, career, date, state and stars) and a bottom sheet with 5 stars and a comment with a 300 counter |
| Joel Niño | **Chat with a friend** (`chat_view.dart`, route `/chat`) | Tapping the card of a friend in Friends. Friends shows the guide text "Toca la card de un amigo para abrir su chat" and a chat icon on each card | Bubbles with the time and the state of each message (✓ sent, clock pending, ⚠ failed with a Retry button) and a text field with a send button (max 500 characters). Its design is the same as the chat of the Kotlin app (GapFinderFrontEnd-Dart PR #98) |
| Miguel Cabrera | **Study mode** (`study_mode_view.dart`, route `/study-mode`) | Settings icon in the header of the Match tab | A switch "Estoy estudiando ahora" with the chips 30 min, 1 h and until the gap ends, the gaps of the week with an "Ocultar" switch, the active periods with "Quitar" and a countdown. The Match tab shows the banner "Modo estudio activo hasta HH:mm — no apareces en matches" and turns off the search button |
| Sofía Arias | | | |
| Daniela Martínez | | | |

**Evidence**

Image 1 was taken on the real test phone. The captures marked with (emulator) were taken on an Android emulator with the app of `main`.

<table><tr><td align="center" valign="top"><a href="images/s4-match-header-entries.png"><img src="images/s4-match-header-entries.png" width="300"></a><br><sub><b>Image 1</b>. Header of the Match tab. The settings icon opens Study mode and the Mis matches button opens My matches</sub></td></tr></table>

**My matches (Sofía Morato)**

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-mymatches.png"><img src="images/s4-sofia-mymatches.png" width="300"></a><br><sub><b>Image 2</b>. My matches in Calificados, with the stars the student gave and "Aún no te califica" while the other student has not rated (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-rating-sheet.png"><img src="images/s4-sofia-rating-sheet.png" width="300"></a><br><sub><b>Image 3</b>. Rating sheet with 4 stars and a comment (22/300) (emulator)</sub></td></tr></table>

**Chat with a friend (Joel Niño)**

<table><tr><td align="center" valign="top"><a href="images/s4-joel-friends-guide.png"><img src="images/s4-joel-friends-guide.png" width="300"></a><br><sub><b>Image 4</b>. Friends with the guide text "Toca la card de un amigo para abrir su chat" and the chat icon on each card (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-joel-chat.png"><img src="images/s4-joel-chat.png" width="300"></a><br><sub><b>Image 5</b>. Chat with a friend, with the time of each bubble and ✓ when the message reached the server (emulator)</sub></td></tr></table>

**Study mode (Miguel Cabrera)**

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-study-mode.png"><img src="images/s4-miguel-study-mode.png" width="300"></a><br><sub><b>Image 6</b>. Study mode with the switch "Estoy estudiando ahora", the durations, the gaps of the week with "Ocultar" and the study periods (emulator)</sub></td></tr></table>

### 1.3 Changes after the Sprint 3 oral exam

After the Sprint 3 oral exam the Flutter team made small changes to functionalities of Sprints 2 and 3. They are all in one pull request (GapFinderFrontEnd-Dart PR #90), merged before the work on the Sprint 4 features started.

| Change | Functionalities | What changed |
|---|---|---|
| Sign up form | 1 | Each field is validated with its own error under it, with character limits and blocked symbols. The phone must have 10 digits and start with 3, and the email must be @gmail.com or @outlook.com. |
| Open Tables without a connection | 13, 18 | Creating, joining and leaving a table without internet goes through the queue in SQLite. It is sent by itself when the connection returns, the student is told, and the same table is never created twice. The Join button of the list now works without a connection (queued) instead of saying that it needs one. |
| Warning on logout | 1, 18 | Before logging out, the app lists the actions that were not sent yet and the data that will be removed from the phone. |
| Offline banners | 18 | The banners show the whole message and can be read on the dark welcome screen. The repeated global offline banner was removed, so each screen shows only its own. |
| Location banner | 10 | Without a connection it shows the last location that was calculated instead of the live building. |
| Building names | 10, 11 | Buildings split in parts ("Bobo 1/2") are shown as one ("Bobo"). |
| Strategy tags in the code | 18 | The code of Joel and Miguel has the comments STORAGE, MULTITHREADING, EVENTUAL CONNECTIVITY and CACHING, like the rest of the app, so each strategy is easy to find. |
| Tests | 10, 13 | New tests for Open Tables without a connection, the building names and the location without a connection. |

---

## 2. Business Questions

| Dashboard # | Business Question | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 13 | Out of all the match ratings, what percentage received 1, 2, 3, 4 and 5 stars? | Type 3 | Sofía Morato | GET /analytics/matches/ratings-by-stars | Ratings are the first data we have about how a match went after it happened. If many ratings have 1 or 2 stars, the matches that the algorithm suggests are not working for the students. The team uses this answer to decide if the matching has to change, and if 1 and 2 stars together pass 30 %, the algorithm is updated. It changes a feature and is not shown to the student, so it is Type 3. | Five columns (1 to 5 stars) with the percentage of each one and the most common one highlighted. On top it shows the share of ratings with 1 or 2 stars. It uses the whole history, so the period filter does not change it. |
| 14 | What percentage of open tables with and without a photo ended with no participants? | Type 3 | Joel Niño | GET /analytics/open-tables/empty-by-photo | The photo of an Open Table is optional, and every optional step makes the wizard longer. If the tables without a photo end empty more often, the photo helps people join and should be promoted or made required. If there is no difference, the step can be removed. It decides about a feature, so it is Type 3. Only tables that already ended count, because someone can still join a future one. | Two columns (with photo and without photo) with the percentage of finished tables that nobody joined, and the higher one highlighted. It uses the whole history. |
| 15 | For each gap duration range (less than 1 h, 1–2 h, 2–3 h, more than 3 h), what percentage of gaps have study mode activated? | Type 3 | Miguel Cabrera | GET /analytics/gaps/study-mode-by-duration | It tells if study mode is used and in which gaps. The mode is suggested only for the gap lengths where at least 20 % of the gaps use it, and if no range reaches 10 % the feature is removed. It decides about a feature, so it is Type 3. Only finished gaps count, and a gap counts when a study period of the same student crosses it in time, never by the id of the gap, because the gaps are created again every week. | Four columns (one per range) with the percentage of gaps with study mode, and the highest one highlighted. |
| 16 | Do matches with a higher compatibility score receive better ratings? | Type 3 | Sofía Arias | GET /analytics/matches/rating-by-score?since={dateTime} | | |
| 17 | How long does a chat message take from the tap on Send until the server saves it, when it goes out at once and when it waits in the offline queue? | Type 1 | Daniela Martínez | GET /analytics/chat/delivery-time?since={dateTime} | | |

All of them are in the web dashboard (`/dashboard.html`) and come from `GET /analytics/dashboard`, which runs every query on demand over the same database. BQ 13, 14 and 15 follow the structure of the earlier BQs. Each one has a native query in a repository that the analytics service already had, a projection, a DTO, a method in `AnalyticsService`, an endpoint in `AnalyticsController`, a field in the dashboard response and a card in the Type 3 section. Each one also has its unit tests (`AnalyticsServiceRatingsByStarsTest`, `AnalyticsServiceEmptyTablesByPhotoTest` and `AnalyticsServiceStudyModeByGapDurationTest`).

### 2.1 Numbering of the BQs

Before adding the Sprint 4 questions we numbered the BQs that were already in the backend and in the dashboard from 1 onwards (GapFinderBackend PR #110). Only the numbers changed, and no query, endpoint or question was touched. This table relates the new numbers to the Sprint 1 list.

| Dashboard # | Sprint 1 # | Business Question | Type | Implemented by | Sprint |
|---|---|---|---|---|---|
| 1 | 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | Sofía Arias | 3 |
| 2 | 3 | At which step do students most often leave the Open Table creation process? | Type 2 | Group | 2 |
| 3 | 4 | How long after a gap starts do students open the app? | Type 2 | Sofía Morato | 2 (oral exam retake, built in Sprint 3) |
| 4 | 5 | Which gap durations have the lowest match coverage? | Type 2 | Miguel Cabrera | 2 |
| 5 | 6 | Which activity does the student choose most often when creating Open Tables? | Type 2 | Joel Niño | 3 |
| 6 | 7 | Which connection method leads to more accepted meetups, open tables or matches? | Type 3 | Sofía Arias | 2 |
| 7 | 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | 3 |
| 8 | 10 | What share of the match requests is rejected in each score range? | Type 3 | Miguel Cabrera | 3 |
| 9 | 11 | Where do the most students have free time on campus? | Type 4 | Joel Niño | 2 |
| 10 | 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | 2 |
| 11 | 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type * | Daniela Martínez | 2 |
| 12 | 14 | Which interests have the most students but the fewest Open Tables created for their activities? | Type * | Daniela Martínez | 3 |
| 13 to 17 | New | The questions of this sprint (table above) | | | 4 |

### 2.2 Why the Sprint 4 questions are new

Sprint 1 questions 1 (about calendar providers) and 9 (about visibility options) were never implemented as written, because our data cannot answer them. We only import from Google Calendar, and the app has no visibility options. The Sprint 4 features save new data (ratings, chat messages and study periods), so we wrote new questions on that data, in the same way we did in Sprint 3 with the questions we could not answer.

| Dashboard # | Sprint 4 question | Data it uses | Why we chose it |
|---|---|---|---|
| 13 | Percentage of ratings per number of stars | `match_ratings.stars` | The ratings of My matches are the only direct opinion of the students about a match. |
| 14 | Percentage of tables with and without photo that ended empty | `open_tables.photo_url`, `open_tables.end_time` and `participants_open_tables` | The photo has been optional since Sprint 3 and we had no data on whether it helps. |
| 15 | Percentage of gaps with study mode per duration range | `gaps` and `study_periods` | Study mode is new, and the team needs to know if it is used before keeping it. |
| 16 | | | |
| 17 | | | |

**Evidence**

**BQ 13 (Sofía Morato)**

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-BQ13.png"><img src="images/s4-sofia-BQ13.png" width="600"></a><br><sub><b>Image 7</b>. Dashboard, BQ 13 (Type 3). Share of the ratings per number of stars, with 10 ratings, 4 stars as the most common and 20 % with 1 or 2 stars</sub></td></tr></table>

**BQ 14 (Joel Niño)**

<table><tr><td align="center" valign="top"><a href="images/s4-joel-BQ14.png"><img src="images/s4-joel-BQ14.png" width="600"></a><br><sub><b>Image 8</b>. Dashboard, BQ 14 (Type 3). Finished tables that nobody joined, 88.9 % with photo and 20.3 % without photo</sub></td></tr></table>

**BQ 15 (Miguel Cabrera)**

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-BQ15.png"><img src="images/s4-miguel-BQ15.png" width="600"></a><br><sub><b>Image 9</b>. Dashboard, BQ 15 (Type 3). Gaps with study mode per duration range</sub></td></tr></table>

The captures are from the demo server, whose data comes from the seed students. The database of the server was created before the study periods existed, and the seed only runs on a new database, so BQ 15 shows 0 % in every range there. On a new database the seed adds study periods in every range.

**BQ 16 (Sofía Arias)**

**BQ 17 (Daniela Martínez)**

---

## 3. Value Proposition

### 3.1 What we promised

In Sprint 1 we wrote that the obstacle for a student who spends a gap alone is not that there is nobody nearby. The obstacle is that **nobody knows who else is free**, and that reaching out first carries the risk of being ignored. Gap promised to make availability visible without anyone asking, to let the student join a plan instead of approaching a person, to give every meeting a built in ending, and to make sure that a gap with no match still ends with something worth doing. The revenue model was an institutional license paid by the university (with aggregated evidence of when and where students are free), promoted activities for student organizations inside the suggestions, and an optional premium tier that never blocks a match.

### 3.2 How the implemented app delivers it

| Promise (Sprint 1) | What the app does now | Functionalities | BQs that measure it |
|---|---|---|---|
| Make availability visible without asking | The gaps are created from the schedule (manual or Google Calendar), and the match search finds who is free at the same time. Nobody has to share a capture of their schedule or ask in a group chat. | 3, 4, 5, 6, 7 | 4, 8 |
| Join a plan instead of approaching a person | Open Tables let a student mark that they are open to company, and others join the activity. The wizard preselects the favorite activity and asks for a photo. | 13, 15, 17, 19 | 2, 5, 7, 14 |
| A meeting with a built in ending | Matches and Open Tables end with the gap and are completed automatically. In Sprint 4 the student rates the finished match, so the meeting has a clear close. | 7, 13, 22 | 13 |
| A gap without a match still has something to do | The app recommends Open Tables in the favorite building, shows nearby friends when the student enters a building, and sends reminders at the time the student usually opens the app. | 12, 15, 20 | 3, 9, 11, 12 |
| Coordinate without chaotic group chats | In Sprint 4 the student talks with a friend inside the app, next to their gap, instead of moving to WhatsApp. | 23 | 17 |
| The student controls when they are visible | In Sprint 4, study mode hides the student from matches and from nearby friends for the time they choose. | 24 | 15 |
| The app works on campus, where the signal comes and goes | Every screen shows what was saved, and every action waits in a queue until the connection returns. | 18 | 17 |

**Revenue model and collected data.** The app now collects the data that each revenue source needs, and the BQs already turn it into answers.

| Revenue source (Sprint 1) | Data the app collects | BQs that produce the answer |
|---|---|---|
| Institutional license (university, Bienestar) | Schedules and gaps, buildings where students spend their gaps, matches with and without success, careers and semesters | 9 (where students are free), 10 (careers and semesters with unmatched free time), 4 (gap durations without a match) |
| Promoted activities for student organizations | Interests, Open Tables with their activity, photo and participants | 11 and 12 (interests with large free groups and few tables), 7 (activities nobody chooses), 14 (tables that end empty) |
| Optional premium tier | Match history and ratings | 13 and 16 (how good the matches are) |

The BQs use the data in aggregate. A student sees the rating of the other student only after rating, and study mode lets a student stop being visible. This keeps the trust that the Sprint 1 model depends on.

### 3.3 First value proposition compared with the final app

| Sprint 1 idea | Final implementation | What changed and why |
|---|---|---|
| Accounts verified with the institutional email | Accounts with email and password, with a session kept by a refresh token | We did not build the institutional email verification. For that reason Sprint 1 BQ 2 was replaced in Sprint 3. |
| Availability published only to the audience the student chooses | Study mode hides the student for a time or for a whole gap | There is no audience selection (friends, career, everyone). Study mode covers the main need, which is to stop being visible when the student does not want company. |
| Personalized icebreakers | Matching by career, interests or effort | The search can prioritize what the two students have in common, but the app does not write an icebreaker. |
| Notifications adapted to the sound around the student | Dark and light mode with the light sensor | The context aware feature we built reads the ambient light instead of the sound. |
| Coordination outside the app (WhatsApp) | Chat with friends inside the app | The chat closes the last step that still made the student leave the app. |
| Activities learned over time | Favorite building, favorite activity and reminders at the usual time | These are the learned parts that our data allows. |

The core promise is delivered. A student sees who is free now, can join a plan without a personal request, and has something to do when there is no match. The Sprint 4 features close the loop of a meeting, because the student can talk before it, rate it after it and decide when to be visible.

---

## 4. Micro-optimizations

### 4.1 How we measured

Each person of the Flutter team designed and implemented one micro-optimization on code that already existed from Sprints 2 and 3. All three are based on topics of the course, and none of them changes how the app looks or behaves.

| Topic | How we did it |
|---|---|
| Device and mode | Every number of this section was measured on a real Android phone (screen density ×1.875) in profile mode (`flutter run --profile`), never in debug or on an emulator. Only the app captures marked with (emulator) were taken on an Android emulator (Pixel 7) with the app of `main`, and the dashboard captures of section 2 in the browser. |
| Account and data | We used the seed student `mateo.garcia@uniandes.edu.co`, with 29 friends and 4 pending requests. The database had 325 Open Tables (270 open). With three items no optimization shows, so we measured the worst realistic case. |
| Logs | Before the micro-optimizations we added measurement logs (`lib/core/perf/perf_log.dart`, GapFinderFrontEnd-Dart PR #94). They only print with `--dart-define=PERF_LOGS=true`, so the normal APK stays clean. Every line has the format `[PERF][<tag>] t=<ms since main()> <message>`. Nobody changed these logs in their branch, so the same logs measured the before and the after. |
| Profiling tool | We used Flutter DevTools (CPU Profiler, Network, Logging, Memory and App Size). The logs give the exact number and DevTools confirms it from outside. |
| Runs | We did the same steps 3 times before (c1, c2, c3) on `main` with the logs and without the change, and 3 times after with the change. We report the average. **Improvement (%) = (before − after) / before × 100.** |

### 4.2 Summary

| # | Micro-optimization | Member | Main metric | Before | After | Improvement |
|---|---|---|---|---|---|---|
| 1 | Build each tab only when it is opened | Miguel Cabrera | HTTP requests in the first 10 s | 43 | 5 | **88.4 %** |
| 1 | | | Data downloaded in the first 10 s | 203.4 KB | 3.4 KB | **98.3 %** |
| 1 | | | CPU time at start (CPU Profiler) | ≈ 6.3 s | ≈ 222 ms | **≈ 96 %** |
| 2 | Pause the background work when the app is hidden | Joel Niño | Requests with the app hidden (≈ 5 min) | 60.7 | 0 | **100 %** |
| 2 | | | Chat polls with the app hidden (≈ 5 min) | 60.3 | 0 | **100 %** |
| 3 | Logos at the size they are drawn | Sofía Morato | Image cache after opening Match | 14.0 MB | 0.2 MB | **98.6 %** |
| 3 | | | Logos inside the APK | 1.1 MB | 88.1 KB | **92.3 %** |

### 4.3 Miguel Cabrera, build each tab only when it is opened

**From the course.** One of the common performance bug patterns is *wasted work on UI that is not visible*. It also touches HTTP requests, which the course lists as a point of performance failure.

**The problem.** In `lib/views/main/main_view.dart`, the `IndexedStack` of the home screen built the 5 tabs when the app opened, and each tab created its ViewModel, which loaded data from the network. The student only sees Schedule, but the app also asked for all the friendships and the gap of each friend (Friends), the 325 Open Tables with a participants request per open table and two location requests (Open Tables), and the data of Match and Recommendations.

**The change.** Each tab and its ViewModel are created the first time the student opens that tab, and after that the tab stays alive as before. The first opening does not call `refresh()`, because `init()` of the new ViewModel already loads the data, so there is no double load. (GapFinderFrontEnd-Dart PR #97)

```dart
// Micro-optimización (lazy tabs): a tab and its ViewModel are built only the first time it is opened
final Set<int> _visited = {};

Widget build(BuildContext context) {
  final vm = context.watch<MainViewModel>();
  // Covers the first tab, the one restored from the last session and the ones opened from a reminder
  _visited.add(vm.selectedIndex);

  return Scaffold(
    body: IndexedStack(
      index: vm.selectedIndex,
      children: [
        for (var i = 0; i < widget.tabs.length; i++)
          // A tab that was never opened is an empty box that reads no ViewModel
          _visited.contains(i) ? widget.tabs[i] : const SizedBox.shrink(),
      ],
    ),
    bottomNavigationBar: BottomNav(activeTab: vm.activeTabId, onTab: _onTabChanged),
  );
}
```

**How we measured.** With the session of Mateo already open, we closed the app completely, opened it with `flutter run --profile` and left it on Schedule for 10 seconds without touching it. Ten seconds after the first frame the app prints `[PERF][startup] summary 10s` with the requests that went out, the ones that finished, the bytes and the tabs created. Then, in DevTools, we loaded all the CPU samples of the start (sampling rate low, **Load all CPU samples**) and opened Network.

**Results**

| Metric | c1 | c2 | c3 | Average |
|---|---|---|---|---|
| Requests in the first 10 s, before | 43 | 43 | 43 | **43** |
| Requests in the first 10 s, after | 5 | 5 | 5 | **5** |
| Data downloaded, before | 203.4 KB | 203.4 KB | 203.4 KB | **203.4 KB** |
| Data downloaded, after | 3.4 KB | 3.4 KB | 3.4 KB | **3.4 KB** |
| Tabs created at start, before | 5 | 5 | 5 | **5** |
| Tabs created at start, after | 1 | 1 | 1 | **1** |
| CPU Profiler duration of the start, before | 4.1 s (3303 samples) | Bar cut in the capture | 8.5 s (6908 samples) | **≈ 6.3 s** |
| CPU Profiler duration of the start, after | 45.6 ms (137 samples) | 398.7 ms (351 samples) | 223.0 ms (197 samples) | **≈ 222 ms** |

The requests, the data and the tabs were the same in the 3 runs of each side, so the result is stable. In the capture of the second run before the change the samples are loaded, but the bottom bar with the duration was cut, so the average of the CPU uses c1 and c3. These are the log lines that support the table.

| | Before | After |
|---|---|---|
| `summary 10s` | `requests=43 (completed=43 pending=0) bytes=203.4KB tabs=5 (Schedule,Friends,Match,OpenTables,Recommendations)` | `requests=5 (completed=5 pending=0) bytes=3.4KB tabs=1 (Schedule)` |
| `[PERF][tab] ... created` | Schedule, Friends, Match, OpenTables, Recommendations and LocationBanner (6 lines) | Only Schedule (1 line) |

The full lines of the 3 runs are in [before](images/s4-miguel-m1-before-logs.txt) and [after](images/s4-miguel-m1-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-m1-before-cpu.png"><img src="images/s4-miguel-m1-before-cpu.png" width="450"></a><br><sub><b>Image 10</b>. Before, CPU Profiler of the start with 4.1 s and 3303 samples, spent on building and drawing 5 tabs</sub></td><td align="center" valign="top"><a href="images/s4-miguel-m1-after-cpu.png"><img src="images/s4-miguel-m1-after-cpu.png" width="450"></a><br><sub><b>Image 11</b>. After, CPU Profiler of the start with 45.6 ms and 137 samples, only the start of Schedule and a few socket calls</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-m1-before-network.png"><img src="images/s4-miguel-m1-before-network.png" width="450"></a><br><sub><b>Image 12</b>. Before, Network with the requests after the start (DevTools was opened after the first 10 s, see the note below)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-m1-after-network.png"><img src="images/s4-miguel-m1-after-network.png" width="450"></a><br><sub><b>Image 13</b>. After, Network with only the check of notifications every 10 s and no request to /friendships or /open-tables</sub></td></tr></table>

DevTools only records the network from the moment it is opened, and it was opened after the first 10 seconds. That is why the Network captures show the requests that come after the start, and the `summary 10s` line is the count of the first 10 seconds.

**Conclusion.** When the app opens it no longer makes 38 requests and downloads about 200 KB that the student never sees, and the start uses much less CPU. A tab that is not opened spends no network, CPU or memory.

### 4.4 Joel Niño, pause the background work when the app is hidden

**From the course.** Topic 12 asks to *use the lifecycle methods well to avoid memory and energy leaks*. It is the example of the class, a location listener that is not released when the app goes to the background and keeps spending battery.

**The problem.** Three things kept working with the app hidden.

| File | What kept running |
|---|---|
| `current_location_view_model.dart` | A timer every 2 minutes that reads the GPS with high accuracy and sends 2 requests |
| `chat_view_model.dart` | The chat asks the server for new messages every 5 seconds |
| `theme_controller.dart` | The light sensor stays on all the time |

**The change.** The three classes listen to the lifecycle of the app (`AppLifecycleListener`). When the app goes to `paused` or `hidden`, they stop the timer, the polling and the sensor. When it comes back (`resumed`), they start again and update at once, so the student sees the same as before. The chat also does not restart the polling if the network comes back while the app is hidden. (GapFinderFrontEnd-Dart PR #95)

```dart
// current_location_view_model.dart
// Micro-optimización (lifecycle): the 2 min timer and the GPS listener stop while the app is in the background
void handleAppLifecycle(AppLifecycleState state) {
  if (state == AppLifecycleState.paused || state == AppLifecycleState.hidden) {
    if (_inBackground) return;
    _inBackground = true;
    _timer?.cancel();
    _timer = null;
    // Cancelled, not paused: a paused broadcast stream would replay the buffered events on resume
    _serviceStatusSubscription?.cancel();
    _serviceStatusSubscription = null;
  } else if (state == AppLifecycleState.resumed && _inBackground) {
    _inBackground = false;
    _listenToLocationChanges();
    _startTimer();
    updateLocation(); // the banner is up to date at once
  }
}
```

```dart
// chat_view_model.dart
// Micro-optimización (lifecycle): the 5 s polling stops while the app is in the background
void handleAppLifecycle(AppLifecycleState state) {
  if (state == AppLifecycleState.paused || state == AppLifecycleState.hidden) {
    _inBackground = true;
    _stopPolling();
  } else if (state == AppLifecycleState.resumed && _inBackground) {
    _inBackground = false;
    if (!_isOffline) {
      fetchNew(); // new messages at once
      _startPolling();
    }
  }
}
```

The light sensor follows the same idea in `theme_controller.dart`. The subscription is cancelled in the background and created again on resume, and the current mode does not change.

**How we measured.** With the session of Mateo we opened Open Tables (so the location runs) and the chat with a friend (so the polling runs). In DevTools we cleared Network and filtered Logging by `PERF`, pressed **Home** and waited 5 minutes without touching the phone. When the app comes back, it prints `[PERF][background]` with what it did while it was hidden, which is the requests that went out (`http`), the GPS reads, the chat polls and the light sensor events.

**Results**

| Metric (≈ 5 min hidden) | c1 | c2 | c3 | Average |
|---|---|---|---|---|
| Time in the background, before | 309 s | 304 s | 300 s | 304 s |
| Time in the background, after | 303 s | 302 s | 307 s | 304 s |
| `http`, before | 61 | 60 | 61 | **60.7** |
| `http`, after | 0 | 0 | 0 | **0** |
| `chatPolls`, before | 61 | 60 | 60 | **60.3** |
| `chatPolls`, after | 0 | 0 | 0 | **0** |
| `gpsReads`, before and after | 0 and 0 | 0 and 0 | 0 and 0 | 0 and 0 |
| `luxEvents`, before and after | 0 and 0 | 0 and 0 | 0 and 0 | 0 and 0 |

`gpsReads` and `luxEvents` were 0 also before the change. In those 5 minutes Android delayed the 2 minute location timer and the light did not change, so the sensor sent no events. The difference shows in `http` and `chatPolls`. Before the change the console had 61, 61 and 60 `[PERF][http]` lines and 61, 60 and 60 `[PERF][chat] poll` lines with `state=paused`, and after the change it had 0 in every run. When the app comes back after the change, it makes 1 chat poll and 1 location update and then the normal polling starts again.

The full lines of the 3 runs are in [before](images/s4-joel-m2-before-logs.txt) and [after](images/s4-joel-m2-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-joel-m2-before-logging.png"><img src="images/s4-joel-m2-before-logging.png" width="450"></a><br><sub><b>Image 14</b>. Before, Logging with 309 s in the background, http=61 and chatPolls=61</sub></td><td align="center" valign="top"><a href="images/s4-joel-m2-after-logging.png"><img src="images/s4-joel-m2-after-logging.png" width="450"></a><br><sub><b>Image 15</b>. After, Logging with 303 s in the background, http=0 and chatPolls=0</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-joel-m2-before-network.png"><img src="images/s4-joel-m2-before-network.png" width="450"></a><br><sub><b>Image 16</b>. Before, Network with the chat asked every 5 s and the notifications every 10 s while the app is hidden</sub></td><td align="center" valign="top"><a href="images/s4-joel-m2-after-network.png"><img src="images/s4-joel-m2-after-network.png" width="450"></a><br><sub><b>Image 17</b>. After, Network with no request between 14:30:55 and 14:36:01 (the app was hidden), and everything starts again when it comes back</sub></td></tr></table>

In the third run after the change some rows answered 403 right when the app came back, followed by `POST /auth/refresh` (200). The session token expired after more than 5 minutes in the background and the app renewed it by itself. It does not change the background count, which is 0.

**Conclusion.** With the app hidden there are no more requests or chat polls. That is about 61 requests and 60 polls fewer every 5 minutes, which saves data, battery and work of the server. When the student comes back, the screens are updated at once.

### 4.5 Sofía Morato, logos at the size they are drawn

**From the course.** Topic 10 asks to *reduce the size of the APK*, and topic 11 to *remove resources that are not used or weigh too much (bitmaps)*. It is also a case of memory bloat, because one part of the app uses much more memory than it needs.

**The problem.** `assets/images/logo_gap_finder.png` and `assets/images/logo_sin_fondo.png` measured **1254 × 1254 px**. Decoded, each one takes 1254 × 1254 × 4 bytes, about **6.29 MB**, but they are drawn at 110 px (Welcome), 80 px (Match button) and 40 px (the bottom bar, which is always on screen). Together the two files weighed 1.17 MB inside the APK.

**The change.** (GapFinderFrontEnd-Dart PR #96) First, the files were resized to 3 times the biggest size they are drawn at, because ×3 is the density of the sharpest common phones. The transparency was kept, `logo_gap_finder.png` went to 330 × 330 px and `logo_sin_fondo.png` to 240 × 240 px, and the names and paths did not change. Second, in the three places the logo is decoded at the size it is drawn on that screen with `ResizeImage` (the same as `cacheWidth`). The same provider goes to the `Image` and to the measurement log, so the log measures what is painted.

```dart
// bottom_nav.dart (the same in welcome_view.dart with 110 and in animated_match_button.dart with 80)
// Micro-optimización (image size): decode the logo at the size it is drawn
final logo = ResizeImage.resizeIfNeeded(
  (40 * MediaQuery.devicePixelRatioOf(context)).round(),
  null,
  const AssetImage('assets/images/logo_sin_fondo.png'),
);
PerfImages.watch(context, logo, 'logo_sin_fondo.png (bottom bar)', const Size(40, 40));
return Image(image: logo, fit: BoxFit.contain);
```

A test (`logo_assets_size_test.dart`) fails if someone adds a logo bigger than these sizes again.

**How we measured.** Without a session, we went from Welcome to Log In (Mateo), then to the home screen and then to the Match tab. Each logo prints `[PERF][images] <logo> decoded WxH = X.XXMB` once, and the image cache is printed after Welcome, after Main and after Match. In each step we took a capture of DevTools Memory and of the phone, to check that the logos look the same. The APK was built with `flutter build apk --release --analyze-size --target-platform android-arm64` and the result was opened in DevTools App Size.

**Results.** The phone of the tests has a density of ×1.875, so the after sizes are 206, 150 and 75 px. On a ×3 phone they would be 330, 240 and 120 px.

| Logo (where it is drawn) | Before (c1, c2, c3) | After (c1, c2, c3) | Improvement |
|---|---|---|---|
| `logo_gap_finder.png` (Welcome, 110 px) | 1254 × 1254 = 6.29 MB | 206 × 206 = 0.17 MB | 97.3 % |
| `logo_sin_fondo.png` (Match button, 80 px) | 1254 × 1254 = 6.29 MB | 150 × 150 = 0.09 MB | 98.6 % |
| `logo_sin_fondo.png` (bottom bar, 40 px) | 1254 × 1254 = 6.29 MB | 75 × 75 = 0.02 MB | 99.7 % |

| Image cache (`imageCache`) | Before (c1, c2, c3) | After (c1, c2, c3) | Improvement |
|---|---|---|---|
| After Welcome | 0.0, 0.0, 0.0 MB | 0.0, 0.0, 0.0 MB | No change |
| After Main | 6.3, 6.3, 6.3 MB | 0.2, 0.2, 0.2 MB | 96.8 % |
| After Match | **14.0, 14.0, 14.0 MB** | **0.2, 0.2, 0.2 MB** | **98.6 %** |

| APK (`--analyze-size`) | Before | After | Improvement |
|---|---|---|---|
| `logo_gap_finder.png` | 769.9 KB | 64.5 KB | 91.6 % |
| `logo_sin_fondo.png` | 372.4 KB | 23.6 KB | 93.7 % |
| `assets/images` (total) | **1.1 MB** | **88.1 KB** | **92.3 %** |

The decoded sizes and the image cache were the same in the 3 runs of each side, so the result is stable. In DevTools Memory the total memory of the process (RSS) of c1 is around 350 MB before and around 300 MB after, read from the chart (Images 20 and 21). It is not a clean measure of this change, because the RSS includes the Flutter engine and the whole app, not only the images. The effect of this micro-optimization is measured where it can be seen clearly, in the decoded size of each logo and in the image cache.

The full lines of the 3 runs are in [before](images/s4-sofia-m3-before-logs.txt) and [after](images/s4-sofia-m3-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-m3-before-appsize.png"><img src="images/s4-sofia-m3-before-appsize.png" width="450"></a><br><sub><b>Image 18</b>. Before, App Size with assets/images at 1.1 MB (769.9 KB and 372.4 KB)</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_appsize_assets.png"><img src="images/s4-ev-sofia_m3_despues_appsize_assets.png" width="450"></a><br><sub><b>Image 19</b>. After, App Size with assets/images at 88.1 KB (64.5 KB and 23.6 KB)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_antes_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_match.png" width="450"></a><br><sub><b>Image 20</b>. Before, Memory with Match open (RSS around 350 MB, read from the chart)</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_match.png" width="450"></a><br><sub><b>Image 21</b>. After, Memory with Match open (RSS around 300 MB, read from the chart)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-match-header-entries.png"><img src="images/s4-match-header-entries.png" width="300"></a><br><sub><b>Image 22</b>. Before, the Match tab on the test phone with the 1254 × 1254 logos</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_match.png" width="300"></a><br><sub><b>Image 23</b>. After, the Match tab on the same phone with the logos decoded at the size they are drawn. The button and the bottom bar look the same</sub></td></tr></table>

The APK numbers of both sides are also in [APK size before and after](images/s4-sofia-m3-apk-size.txt).

**Conclusion.** The logos no longer take about 6 MB each in memory. The bottom bar, which is always on screen, went from keeping an image of 6.29 MB to one of 0.02 MB, the APK is about 1 MB lighter and the app looks the same.

### 4.6 All the evidence of the measurements

These are all the files of the before and the after of the three micro-optimizations, run by run (c1, c2 and c3). The tables above use the average of these runs. Each run has its console with every `[PERF]` line and its DevTools captures. Click a title to open it.

<details>
<summary><b>Micro-optimization 1 (Miguel Cabrera), build each tab only when it is opened</b></summary>


**Before**

| Run | CPU Profiler of the start | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-miguel_m1_antes_c1_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c1_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c1_network.png"><img src="images/s4-ev-miguel_m1_antes_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-miguel_m1_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-miguel_m1_antes_c2_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c2_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c2_network.png"><img src="images/s4-ev-miguel_m1_antes_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-miguel_m1_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-miguel_m1_antes_c3_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c3_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c3_network.png"><img src="images/s4-ev-miguel_m1_antes_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-miguel_m1_antes_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-miguel_m1_antes_resumen_logs.txt).


**After**

| Run | CPU Profiler of the start | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-miguel_m1_despues_c1_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c1_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c1_network.png"><img src="images/s4-ev-miguel_m1_despues_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-miguel_m1_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-miguel_m1_despues_c2_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c2_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c2_network.png"><img src="images/s4-ev-miguel_m1_despues_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-miguel_m1_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-miguel_m1_despues_c3_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c3_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c3_network.png"><img src="images/s4-ev-miguel_m1_despues_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-miguel_m1_despues_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-miguel_m1_despues_resumen_logs.txt).

</details>

<details>
<summary><b>Micro-optimization 2 (Joel Niño), pause the background work when the app is hidden</b></summary>


**Before**

| Run | Logging | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-joel_m2_antes_c1_logging.png"><img src="images/s4-ev-joel_m2_antes_c1_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c1_network.png"><img src="images/s4-ev-joel_m2_antes_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-joel_m2_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-joel_m2_antes_c2_logging.png"><img src="images/s4-ev-joel_m2_antes_c2_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c2_network.png"><img src="images/s4-ev-joel_m2_antes_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-joel_m2_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-joel_m2_antes_c3_logging.png"><img src="images/s4-ev-joel_m2_antes_c3_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c3_network.png"><img src="images/s4-ev-joel_m2_antes_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-joel_m2_antes_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-joel_m2_antes_resumen_logs.txt).


**After**

| Run | Logging | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-joel_m2_despues_c1_logging.png"><img src="images/s4-ev-joel_m2_despues_c1_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c1_network.png"><img src="images/s4-ev-joel_m2_despues_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-joel_m2_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-joel_m2_despues_c2_logging.png"><img src="images/s4-ev-joel_m2_despues_c2_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c2_network.png"><img src="images/s4-ev-joel_m2_despues_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-joel_m2_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-joel_m2_despues_c3_logging.png"><img src="images/s4-ev-joel_m2_despues_c3_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c3_network.png"><img src="images/s4-ev-joel_m2_despues_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-joel_m2_despues_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-joel_m2_despues_resumen_logs.txt).

</details>

<details>
<summary><b>Micro-optimization 3 (Sofía Morato), logos at the size they are drawn</b></summary>


**Before**

| Run | Phone, Welcome | Phone, Main | Phone, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_antes_c1_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_antes_c2_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_antes_c3_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_antes_c3_consola.txt) |

| Run | Memory, Welcome | Memory, Main | Memory, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_antes_c1_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_antes_c2_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_antes_c3_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_antes_c3_consola.txt) |

App Size of the APK in [the App Size capture](images/s4-ev-sofia_m3_antes_appsize_assets.png), the weight of the files in [the weight of the logos](images/s4-ev-sofia_m3_antes_peso_logos.txt) and the summary of the 3 runs in [the log summary](images/s4-ev-sofia_m3_antes_resumen_logs.txt). The APK analysis file and the build console of the before were damaged in the evidence folder (the files only have empty bytes), so the before of the APK comes from the App Size capture.


**After**

| Run | Phone, Welcome | Phone, Main | Phone, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_despues_c1_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_despues_c2_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_despues_c3_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_despues_c3_consola.txt) |

| Run | Memory, Welcome | Memory, Main | Memory, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_despues_c1_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_despues_c2_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_despues_c3_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_despues_c3_consola.txt) |

App Size of the APK in [the App Size capture](images/s4-ev-sofia_m3_despues_appsize_assets.png), the weight of the files in [the weight of the logos](images/s4-ev-sofia_m3_despues_peso_logos.txt), [the APK analysis file](images/s4-ev-sofia_m3_despues_apk_analisis.json) (it opens in DevTools App Size), [the build console](images/s4-ev-sofia_m3_despues_apk_consola.txt) and the summary of the 3 runs in [the log summary](images/s4-ev-sofia_m3_despues_resumen_logs.txt).

</details>

### 4.7 Kotlin

#### 4.7.1 Sofía Arias

#### 4.7.2 Daniela Martínez

---

## 5. Eventual Connectivity

### 5.1 Flutter

#### 5.1.1 Strategies by person

We used the same names as in Sprint 3, which are the strategies of the Eventual Connectivity class and the ones marked **(ours)** that we added for the actions of the student. The shared base from Sprint 3 (connection check, banner of each screen and the pending actions queue in SQLite) is used by the three new features, so a new screen only had to decide its strategy and register its action in the queue.

| Strategy | Sofía Morato (My matches) | Joel Niño (Chat) | Miguel Cabrera (Study mode) |
|---|---|---|---|
| **Network falling back to cache** | History of matches | Messages of a chat | Gaps of the week and study periods |
| **Cached on network response** | Every history the back sends is saved | Every message the back sends is saved | Every list of periods the back sends is saved |
| **Generic fallback** | Initials in the avatar, own message when nothing is saved | Own message when the chat has nothing saved | Own message when nothing is saved |
| **Pending actions queue** (ours) | Rate a match | Send a message | Turn on or remove a study period |
| **Paused check** (ours) | None | The 5 s polling stops without connection | None |
| **Optimistic action** (ours) | The rating shows at once as "Pendiente de enviar" | The bubble shows at once with a clock | The banner shows at once in the Match tab |

#### 5.1.2 Why we chose each strategy

| Who | Strategy | Where | Why |
|---|---|---|---|
| Sofía | **Network falling back to cache** | History of matches | The history changes little, so the last saved copy is still useful with a bad signal. |
| Sofía | **Pending actions queue** | Rate a match | A rating is done once and cannot be undone. The student should not wait for the network, and the rating must not be lost if the app closes. |
| Joel | **Network falling back to cache** | Messages of a chat | The student needs to read the conversation even without a connection. |
| Joel | **Pending actions queue** | Send a message | A message written without a connection is sent by itself when it returns. The `clientId` of each message makes a retry safe, because the back answers 409 to a repeated one. |
| Joel | **Paused check** | Polling of the chat | Asking every 5 seconds without a connection would only fail and waste battery. |
| Miguel | **Network falling back to cache** | Gaps and study periods | The periods are needed to know if the student is hidden, also without a connection. |
| Miguel | **Pending actions queue** | Turn on or remove a period | The student usually turns study mode on in places without a good signal, like the library or a classroom. The period must work at once and reach the back later. |

#### 5.1.3 Sofía Morato, My matches

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open My matches with a saved history | My matches | **Network falling back to cache** | The history comes from memory, then SQLite, with the banner "Sin conexión · mostrando tus matches guardados" and the time of the last update. | Image 24, Image 27 |
| Open My matches with nothing saved | My matches | **Generic fallback** | The screen says "Sin conexión y aún no tenemos tus matches guardados" with Reintentar. | |
| Rate a finished match | Rating sheet | **Pending actions queue** | The rating goes to the queue with the key `match_rating:<userId>:<matchId>` and a message says "Sin conexión: tu calificación se enviará cuando vuelva el internet". The card shows the stars with "Pendiente de enviar" and the Calificar button is hidden, so it cannot be rated twice. | Image 25, Image 26, Image 28, Image 29 |
| The connection returns | My matches | **Pending actions queue** | The queue sends the rating, the message "Tu calificación se envió" appears and the screen reloads with the rating of the other student if they already rated. | Image 30 |
| The back answers 409 (already rated) | None | **Pending actions queue** | It counts as sent, because the rating already exists on the back. | |
| The back refuses the rating | My matches | **Pending actions queue** | The screen says "No se pudo enviar tu calificación" with the reason, and the match goes back to Por calificar. | |
| The student closes the sheet while writing | Rating sheet | Local draft | The stars and the comment are kept as a draft in Hive and come back when the sheet is opened again. The draft is deleted when the rating is sent. | |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_2_local_storage_eventual.png"><img src="images/s4-fn-matches_2_local_storage_eventual.png" width="300"></a><br><sub><b>Image 24</b>. My matches opened again in airplane mode. The history comes from SQLite with "Sin conexión · mostrando tus matches guardados · actualizado a las 12:08" and 42 matches to rate</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_4_calificar_sin_conexion.png"><img src="images/s4-fn-matches_4_calificar_sin_conexion.png" width="300"></a><br><sub><b>Image 25</b>. Rating sheet in airplane mode with 5 stars, the comment "excelente" and the warning that the rating will be sent when the internet comes back</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_5_calificacion_pendiente_aviso.png"><img src="images/s4-fn-matches_5_calificacion_pendiente_aviso.png" width="300"></a><br><sub><b>Image 26</b>. The rating was saved in the queue. The same warning shows at the bottom, Por calificar went from 42 to 41 and the match left the list</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-EC1.png"><img src="images/s4-sofia-EC1.png" width="300"></a><br><sub><b>Image 27</b>. My matches without connection, with the saved history and "Sin conexión · mostrando tus matches guardados · actualizado a las 19:57" (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-EC2.png"><img src="images/s4-sofia-EC2.png" width="300"></a><br><sub><b>Image 28</b>. Rating sheet without connection, with the warning that the rating will be sent when the internet comes back (emulator)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-EC3.png"><img src="images/s4-sofia-EC3.png" width="300"></a><br><sub><b>Image 29</b>. The rating made without connection, with 5 stars and "Pendiente de enviar" (the Calificar button is gone) (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-EC4.png"><img src="images/s4-sofia-EC4.png" width="300"></a><br><sub><b>Image 30</b>. The connection came back and the same rating was sent by itself, so "Pendiente de enviar" is gone (emulator)</sub></td></tr></table>

**Rationale.** The history is read many times and changes only when a match ends or someone rates, so a saved copy is enough without a connection. A rating is something the student decides once, so it goes to the queue that already existed from Sprint 3, it is shown at once as pending and it cannot be repeated. A 409 is treated as sent because it only means that the first try arrived and the answer was lost.

#### 5.1.4 Joel Niño, Chat

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open a chat | Chat | **Network falling back to cache** | The messages saved in SQLite are shown with the banner "No connection · showing saved messages. New ones go out when you're back online". | Image 31, Image 34 |
| Open a chat with nothing saved | Chat | **Generic fallback** | The screen says "No connection and no saved messages with <name> yet." | |
| Send a message | Chat | **Pending actions queue** | The message gets a `clientId`, is saved in SQLite as pending, the bubble shows a clock and the action goes to the queue with the key `chat_message:<userId>:<clientId>`. A message says "No connection: your message will be sent when you're back online". | Image 32, Image 34 |
| The connection returns | Chat | **Pending actions queue** | The queue sends the message and the bubble changes to sent (✓). | Image 33, Image 35 |
| The back refuses a message | Chat | **Pending actions queue** | The bubble changes to failed (⚠) and shows the reason with a Retry button. | |
| The same message arrives twice | None | **Pending actions queue** | The back answers 409 for a repeated `clientId`, which counts as sent, so the message is never stored twice. | |
| New messages while the chat is open | Chat | **Paused check** | The app asks for the messages after the last one it has every 5 seconds, only while the chat is open and online. Without a connection it stops, and it starts again when the connection returns. | |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_3_local_storage.png"><img src="images/s4-fn-chat_3_local_storage.png" width="300"></a><br><sub><b>Image 31</b>. The chat opened again in airplane mode. The banner says there is no connection and the three saved messages are still there with ✓</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_4_eventual_pendiente.png"><img src="images/s4-fn-chat_4_eventual_pendiente.png" width="300"></a><br><sub><b>Image 32</b>. Two messages sent in airplane mode ("Prueba" and "Jajajajaja") with the clock (pending) and "No connection: your message will be sent when you’re back online"</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_5_eventual_enviado.png"><img src="images/s4-fn-chat_5_eventual_enviado.png" width="300"></a><br><sub><b>Image 33</b>. The Wi Fi came back and the same two messages were sent by themselves, so the clock changed to ✓</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-joel-EC1.png"><img src="images/s4-joel-EC1.png" width="300"></a><br><sub><b>Image 34</b>. Chat without connection, with the banner, the two saved messages and the new one with the clock (pending) (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-joel-EC2.png"><img src="images/s4-joel-EC2.png" width="300"></a><br><sub><b>Image 35</b>. The connection came back and "Te escribo sin internet" was sent by itself, so it shows ✓ (emulator)</sub></td></tr></table>

**Rationale.** A chat must be readable without a connection, and a message that the student wrote must not be lost. Each message has its own key in the queue, so many messages wait in order and each one is sent once. The polling is a feature of the chat and not a multi-threading strategy, and it stops when there is no connection because every request would fail.

#### 5.1.5 Miguel Cabrera, Study mode

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open study mode | Study mode | **Network falling back to cache** | The gaps and periods saved in SQLite are shown with the banner "Sin conexión · tus cambios se enviarán cuando vuelva". | Image 36, Image 38 |
| Turn on study mode | Study mode | **Pending actions queue** | The period is saved with `synced = 0`, applied at once and queued with the key `study_mode:<userId>:<clientId>`. The message says "Se sincronizará al volver la conexión" and the period shows "Pendiente de enviar". | Image 36, Image 38 |
| Remove a period that never reached the back | Study mode | **Pending actions queue** | The pending POST is cancelled and the period is deleted from the phone, so nothing is sent. | |
| Remove a period that is already on the back | Study mode | **Pending actions queue** | A DELETE is queued and sent when the connection returns. | |
| See the Match tab while studying | Match | **Network falling back to cache** | The banner "Modo estudio activo hasta HH:mm — no apareces en matches" comes from the saved periods. The Match tab also shows "Quita el modo estudio para buscar un match", and without a connection "Buscar un match necesita conexión". | Image 39 |
| The connection returns | Study mode | **Pending actions queue** | The queue sends the periods and the screen reloads from the back. | Image 37, Image 40 |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png"><img src="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png" width="300"></a><br><sub><b>Image 36</b>. Study mode turned on in airplane mode. The banner says the changes will be sent when the connection returns and the period 12:28 to 13:28 shows "Pendiente de enviar"</sub></td><td align="center" valign="top"><a href="images/s4-fn-estudio_3_eventual_enviado.png"><img src="images/s4-fn-estudio_3_eventual_enviado.png" width="300"></a><br><sub><b>Image 37</b>. The Wi Fi came back. It is the same period 12:28 to 13:28, now without "Pendiente de enviar" and with the countdown "Termina en 58:59"</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-EC1.png"><img src="images/s4-miguel-EC1.png" width="300"></a><br><sub><b>Image 38</b>. Study mode turned on without connection (30 min), with the countdown, the period in "Pendiente de enviar" and "Se sincronizará al volver la conexión" (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-EC2.png"><img src="images/s4-miguel-EC2.png" width="300"></a><br><sub><b>Image 39</b>. Match tab without connection, with the study mode banner and the search turned off (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-EC3.png"><img src="images/s4-miguel-EC3.png" width="300"></a><br><sub><b>Image 40</b>. The connection came back and the period was sent, so "Pendiente de enviar" is gone (emulator)</sub></td></tr></table>

**Rationale.** Study mode has to work at the moment the student turns it on, even with a bad signal. For that reason it is applied on the phone first and sent later. Removing a period that never left the phone cancels both actions, so the back does not receive a period that was already removed.

### 5.2 Kotlin

#### 5.2.1 Sofía Arias

#### 5.2.2 Daniela Martínez

---

## 6. Local Storage

### 6.1 Flutter

#### 6.1.1 Storage by person

| Member | What is saved | Storage | File |
|---|---|---|---|
| Sofía Morato | History of matches of each student | SQLite, table `match_history (id, user_id, json, saved_at)` | `lib/data/local/sofia/match_history_dao.dart`, `sofia_database_module.dart` |
| Sofía Morato | Draft of the rating of each match (stars and comment) | Hive, box `sofia_rating_drafts` | `lib/data/local/sofia/rating_drafts_hive_store.dart` |
| Joel Niño | Messages of each chat with their state (sent, pending, failed) | SQLite, table `chat_messages (client_id, server_id, user_id, friend_id, sender_id, content, created_at, status)` | `lib/data/local/joel/chat_message_dao.dart`, `joel_database_module.dart` |
| Miguel Cabrera | Study periods of the student, with `synced` | SQLite, table `study_periods` | `lib/data/local/miguel/study_period_dao.dart`, `miguel_database_module.dart` |
| Miguel Cabrera | Preferred duration of the study mode | SharedPreferences, key `study_default_minutes:<userId>` | `lib/data/local/miguel/study_mode_prefs.dart` |
| All | Actions waiting for the connection (rating, message, study period) | SQLite, the pending actions queue from Sprint 3 | `lib/core/storage/outbox_service.dart` |

#### 6.1.2 Why we chose each storage

| Storage | Where | Why |
|---|---|---|
| **SQLite** | History of matches, messages, study periods | They are lists of rows per student that are read in order, replaced or updated one by one and must survive when the app closes. A table with `user_id` keeps two accounts on the same phone apart. |
| **Hive** | Draft of a rating | It is a small value per match that is written on every change of the sheet. A key value box is simpler and faster than a table for that. |
| **SharedPreferences** | Preferred duration | It is one number per student. |

#### 6.1.3 General design

Each person created their tables in their own module with `CREATE TABLE IF NOT EXISTS`, so no table of an earlier sprint was changed. Sofía's DAO is built on the shared `JsonRowDao` (one row with the JSON as the back sent it), and Joel saves the messages in batches inside one transaction. On logout, `SessionCleanup` has a new step for each feature that deletes the rows, the draft box, the preferences and the cache of that student.

#### 6.1.4 Evidence by person

**Sofía Morato, My matches.** The last history that the back answered for each student is saved in the table `match_history`, with each match as JSON and the time it was saved. That is why My matches opens without internet and says "actualizado a las HH:mm". With the app closed the memory is empty, so the list of the capture comes from SQLite.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_3_local_storage_codigo.png"><img src="images/s4-fn-matches_3_local_storage_codigo.png" width="450"></a><br><sub><b>Image 41</b>. MatchHistoryDao on top of JsonRowDao, with the table match_history (id, user_id, json, saved_at)</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_2_local_storage_eventual.png"><img src="images/s4-fn-matches_2_local_storage_eventual.png" width="300"></a><br><sub><b>Image 42</b>. My matches opened in airplane mode with the history saved in SQLite</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 43</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

**Joel Niño, Chat.** The messages of each chat (student and friend) are saved in the table `chat_messages`, in batches inside one transaction. The capture of the chat was taken with the app opened again without internet, and the saved messages are still there.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_6_local_storage_codigo.png"><img src="images/s4-fn-chat_6_local_storage_codigo.png" width="450"></a><br><sub><b>Image 44</b>. ChatMessageDao with the table chat_messages, saved with db.transaction and batch.insert (ConflictAlgorithm.replace)</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_3_local_storage.png"><img src="images/s4-fn-chat_3_local_storage.png" width="300"></a><br><sub><b>Image 45</b>. The chat opened again in airplane mode with the messages saved in SQLite</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 46</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

**Miguel Cabrera, Study mode.** The study periods of each student are saved in the table `study_periods`. A period created without internet stays there with `synced = 0` until it is sent, so study mode works without internet and the period shows at once.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_4_local_storage_codigo.png"><img src="images/s4-fn-estudio_4_local_storage_codigo.png" width="450"></a><br><sub><b>Image 47</b>. StudyPeriodDao with the table study_periods and the column synced, saved with db.insert (ConflictAlgorithm.replace)</sub></td><td align="center" valign="top"><a href="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png"><img src="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png" width="300"></a><br><sub><b>Image 48</b>. The period created in airplane mode, saved with synced = 0 and shown as "Pendiente de enviar"</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 49</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

### 6.2 Kotlin

#### 6.2.1 Sofía Arias

#### 6.2.2 Daniela Martínez

---

## 7. Multi-threading

### 7.1 Flutter

#### 7.1.1 Tools by person

| Member | Tool | Where | What it does |
|---|---|---|---|
| Sofía Morato | **Isolate** (`Isolate.run`) | `processMatchHistory` in `lib/viewmodels/match/match_history_processing.dart` | It parses the JSON of the history, sorts the matches from the newest, groups them in to rate and rated, and calculates the average rating received and how many are left to rate, out of the UI thread. |
| Sofía Morato | **Future.wait** and the guard `_loadSeq` | `MyMatchesViewModel` | It loads the history and the ratings waiting in the queue at the same time. The guard ignores an old answer if a newer load already started. |
| Joel Niño | **Isolate** (`compute`) | `mergeChatMessages` in `lib/viewmodels/friends/chat_processing.dart` | It parses the JSON of the new messages, joins them with the saved ones, removes the repeated ones by `clientId` and sorts them, out of the UI thread. |
| Joel Niño | **Future with handlers** (`then`, `catchError` and `whenComplete`) | Sending a message in `ChatViewModel` | The message is sent without blocking the screen, and each handler sets the state of the bubble (sent, pending in the queue or failed). |
| Miguel Cabrera | **Isolate** (`Isolate.run`) | `buildStudyPlan` in `lib/viewmodels/match/study_plan_processing.dart` | It sorts the periods, joins the ones that overlap (sweep) and crosses them with the gaps of the week to know which gaps are hidden and until when. |
| Miguel Cabrera | **Future.wait** with handlers | `StudyModeViewModel` | It asks the back for the gaps of the week and the study periods at the same time and handles the answer with `then`, `catchError` and `whenComplete`. |

The timers of the app (the 5 s polling of the chat and the countdown of study mode) run on the same thread as the UI, so we do not present them as multi-threading.

#### 7.1.2 Why we chose each tool

| Tool | Why |
|---|---|
| **Isolate** | Parsing, sorting and grouping a list that grows with the use of the app (all the matches, all the messages of a chat, the periods of a week) is CPU work that does not wait for anything. Done on the UI thread, it would take time from drawing the screen. |
| **Future.wait** | The two requests do not depend on each other, so waiting for one and then the other would add their times. |
| **Future with handlers** | Sending a message must not freeze the text field. Each result (sent, no connection, refused) has its own handler, which keeps the code of each case apart. |

#### 7.1.3 Evidence by person

**Sofía Morato, My matches.** The line `processMatchHistory runs in isolate` with `_RemoteRunner._remoteExecute` shows that the history is parsed and grouped in a worker isolate (`Isolate.run`) and not in the main one. The history and the pending ratings are read at the same time with `Future.wait` before that step.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_1_caching_multithreading.png"><img src="images/s4-fn-matches_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 50</b>. Console of My matches. Each processMatchHistory line runs in _RemoteRunner._remoteExecute, the worker isolate</sub></td></tr></table>

**Joel Niño, Chat.** The merge of the messages runs in another isolate with `compute(mergeChatMessages, payload)`. `mergeChatMessages` is a top level function that only receives simple data (maps and JSON text), because an isolate does not share memory with the app.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_2_multithreading.png"><img src="images/s4-fn-chat_2_multithreading.png" width="450"></a><br><sub><b>Image 51</b>. ChatViewModel with the comment MULTITHREADING JOEL and compute(mergeChatMessages, payload)</sub></td></tr></table>

**Miguel Cabrera, Study mode.** Each `buildStudyPlan runs in isolate` line with `_RemoteRunner._remoteExecute` shows that the plan (the gaps of the week crossed with the periods) is calculated in a worker isolate every time the screen changes, without blocking the interface.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_1_caching_multithreading.png"><img src="images/s4-fn-estudio_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 52</b>. Console of study mode. Every buildStudyPlan line runs in _RemoteRunner._remoteExecute, the worker isolate</sub></td></tr></table>

### 7.2 Kotlin

#### 7.2.1 Sofía Arias

#### 7.2.2 Daniela Martínez

---

## 8. Caching

### 8.1 Flutter

#### 8.1.1 Caches by person

All three use the LRU cache with an expiry policy from Sprint 3 (`lib/core/cache/lru_cache.dart`).

| Member | What is cached | Key | Maximum entries | Expiry policy | Cleared when |
|---|---|---|---|---|---|
| Sofía Morato | History of matches | user id | 4 | `ValueBasedExpiry`, 1 minute if there is an ACCEPTED match and 10 minutes if not | Logout (`clearHistoryCache`) |
| Joel Niño | Messages of a chat | friend id | 10 | `SlidingExpiry` of 5 minutes (every read starts the time again) | Logout |
| Miguel Cabrera | Study periods, shared by the study screen and the Match tab | user id | 4 | `ValueBasedExpiry`, it expires at the nearest end time of the periods, or after 5 minutes if there are none | Logout |

The order to find the data is memory, then SQLite, then the network. Sofía also uses `CachedAvatar` (disk cache of images from Sprint 3) for the photos of the other students in My matches.

#### 8.1.2 Why these capacities and times

| Cache | Why |
|---|---|
| History of matches | An ACCEPTED match is about to become COMPLETED and ratable, so the history is trusted for only 1 minute. If no match is in progress, the history changes only when the student rates, so 10 minutes avoids repeated requests while the student moves between tabs. |
| Messages of a chat | A student talks with a few friends at a time, so 10 chats are enough. The sliding time keeps the open chat in memory and drops one that was not read for 5 minutes. Opening a chat again is instant. |
| Study periods | The data is valid exactly until a period ends, so the entry expires at that moment. The next read asks again and both screens (study mode and the Match banner) update by themselves. |

#### 8.1.3 Evidence by person

**Sofía Morato, My matches.** The first time the history is not in memory (`FALLO`, hits=0, size=0/4) and the second time it is (`ACIERTO`, hits=1, size=1/4). It is an LRU cache of up to 4 entries, one per student, that lives 1 minute if there is an accepted match and 10 minutes if not.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_1_caching_multithreading.png"><img src="images/s4-fn-matches_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 53</b>. Console of My matches with FALLO and then ACIERTO of the LRU cache</sub></td></tr></table>

**Joel Niño, Chat.** The first time the chat is opened it is not in memory (`MISS`) and it is loaded from SQLite and the server. The second time it is in the cache (`HIT`, hits=1, size=1/10) and it shows without loading again. The cache keeps up to 10 chats with a sliding expiry of 5 minutes, and it only fills when the chat has messages.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_1_caching.png"><img src="images/s4-fn-chat_1_caching.png" width="700"></a><br><sub><b>Image 54</b>. Console of the chat with MISS and then HIT for the chat 58 (size 1/10)</sub></td></tr></table>

**Miguel Cabrera, Study mode.** After the first read (`FALLO`) the periods come from memory in every next read (`ACIERTO`, hits up to 6, size=1/4). The cache is shared by the study mode screen and the Match tab, and it expires at the end of the nearest period, which is why the console shows expired=1.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_1_caching_multithreading.png"><img src="images/s4-fn-estudio_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 55</b>. Console of study mode with one FALLO and then ACIERTO six times</sub></td></tr></table>

### 8.2 Kotlin

#### 8.2.1 Sofía Arias

#### 8.2.2 Daniela Martínez

---

## 9. Ethics Video

**Video link**

---

## 10. Repository Evidence and Collaboration

**Sofía Morato, Joel Niño and Miguel Cabrera.** In Sprint 4 we kept one branch per topic, named `Sprint4-{Member}-{Topic}-{FRONT or BACK}`. Each person first did the backend of their feature, then the front, then the BQ and at the end the micro-optimization. Before the micro-optimizations, the measurement logs went to `main` in their own branch (`Sprint4-Grupal-Logs-BEFORE-MicroOptimization`), so the three of us measured the before on the same code. Every branch reached `main` through a pull request that a teammate other than the author merged.

| Member | Backend pull requests | Flutter pull requests | Merged by |
|---|---|---|---|
| Sofía Morato | #109 My matches, #112 BQ 13 | #92 My matches, #96 micro-optimization | Miguel Cabrera |
| Joel Niño | #107 login fix, #108 chat, #110 numbering of the BQs, #111 BQ 14 | #90 bug fixes, #91 chat, #94 measurement logs, #95 micro-optimization, #98 chat design like the Kotlin app | Sofía Morato |
| Miguel Cabrera | #113 study mode, #114 BQ 15 | #93 study mode, #97 micro-optimization | Joel Niño |

In total there are 9 pull requests in the Flutter repository (#90 to #98) and 8 in the backend (#107 to #114) for our part of the sprint. Each pull request describes what it adds and its main files, and the pull requests of the features, the BQs and the micro-optimizations come with their unit tests. For example, the backend has `AnalyticsServiceRatingsByStarsTest` (6 tests), `AnalyticsServiceEmptyTablesByPhotoTest` (8), `AnalyticsServiceStudyModeByGapDurationTest` (11), `ChatServiceTest` (10) and `ChatControllerTest` (4), and the Flutter app has `my_matches_view_model_test` (12), `chat_view_model_test` (10), `study_mode_view_model_test` (26), `main_lazy_tabs_test` (6), `background_lifecycle_test` (7) and `logo_assets_size_test` (3), together with the tests of the DAOs and the isolates of each feature.

**Sofía Arias**

**Daniela Martínez**
