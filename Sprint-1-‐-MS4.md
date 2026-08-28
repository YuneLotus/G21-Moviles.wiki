# MS4 - Integrating Analytics

## 1. Problem and Solution Description

### 1.1 Problem Description

University students often have long, unstructured gaps between classes. These gaps are created by irregular schedules, lab sessions, or timetables that no longer match between friends. Students often spend these gaps alone. There is currently no reliable way to know who else is free at the same time. The usual way students try to coordinate nowadays is by sending WhatsApp messages and trying to remember everyone's schedule (That's what we learned from the Interviews), this process is slow, uncertain, and uncomfortable to start.

This problem, Problem A: Recurring Social Disconnection in Free Time Gaps, as defined in MS2/MS3, was the only one of four candidate problems confirmed independently in three separate interviews. Juan Miguel, a second year Industrial Engineering student who coordinates around 3 friend groups whose plans usually take days to confirm. Jose Cuartas, a second semester Systems Engineering student who is alone during 2 to 3 gaps each week. And Emilia, a fifth semester Biology student, whose irregular lab schedule leaves little overlap with friends she already has. During MS3's convergence process, the team confirmed this through dot voting. Problem A received 5 of the team's votes, compared to 2, 1, and 1 votes for the candidates about misaligned eating, mental health, and meal planning. It was the only problem supported by more than one interview. If this problem is not solved, it keeps causing loneliness and weakens the overall university experience, especially for students without an established group, such as first semester or transfer students, and for students whose existing groups have trouble coordinating schedules.

### 1.2 Proposed Solution Description

Our proposed solution: Gap, is a mobile app that reduces this disconnection. It makes free time visible, lowers the social risk of reaching out, and gives students something meaningful to do during a gap, whether or not a social match happens. It directly targets the three moments every student goes through during a gap, based on the pain points identified in the MS2/MS3 interviews and empathy maps.

First, Gap makes availability visible instead of assumed. Students register their free time so the app, not the student, shows who else is nearby. This replaces the current pattern of messaging one or two close friends and defaulting to being alone the moment they are not available. Second, it lowers the effort and risk of acting on that visibility through low pressure features like Open Table, which lets a student mark themselves as open to company without sending a request, and activity based plans that students can simply join, so the activity itself becomes the invitation instead of a specific person. Third, when no match happens, Gap suggests individual activities, one time events, or clubs matched to the student's interests and the length of their gap. This treats a gap spent alone by choice as a valid outcome, not a failure, reflecting what Emilia pointed out: being alone is not the problem, an empty gap is.

These base features are paired with smart, data driven features from the same brainstorming session. This includes personalized icebreakers, learned activity recommendations, and automatic alerts about nearby availability, so Gap adapts to how it is used instead of staying static.

## 2. Analytics Persona

_Submit one extra persona for the problem. This must be an **analytics persona**, different from a prospective user persona. Use the template provided by the course (Chapter 3 of the book)._
<img width="1522" alt="Persona4 drawio" src="https://github.com/user-attachments/assets/be650634-5de9-4050-a182-1e384b42ef3f" />



## 3. PAS (Problem - Alternative - Solution) Hypotheses

| # | Problem | Alternative(s) | Solution |
|---|---|---|---|
| 1 | University students frequently lose touch with their core friend groups due to conflicting class timetables, commute times, and study blocks | Trying to coordinate meetups manually in large chat groups is tedious. Messages get buried, asking "who is free?" is frequently met with silence, and students feel ignored or discouraged from initiating social plans. | Create automated private social circles that overlay friends' recurring schedules. The platform identifies overlapping free time instantly, showing exactly when the group is available without requiring back-and-forth messaging. |
| 2 | University events, lectures, study groups, and faculty office hours are distributed across incompatible calendar ecosystems (e.g., Microsoft Outlook for institutional email, Google Calendar for personal use). | Students end up with fragmented schedules split across multiple apps. Juggling disconnected platforms causes missed commitments, double bookings, and the manual friction of exporting .ics files or copying event details between accounts. | A unified synchronization layer that aggregates institutional Outlook invites, personal Google calendars, and local campus events into a single, consolidated timeline. Students manage their entire academic and personal life from one centralized schedule. |
| 3 | University students who know several people are simultaneously free nearby often don't act on it, because reaching out first feels socially risky. No one wants to be the one who proposes contact and gets ignored or turned down. | Students limit themselves to messaging only their one or two closest friends and stop searching the moment those friends are unavailable, silently giving up the gap rather than approaching anyone else. | Let students mark themselves as openly available (time, location, optional activity) so peers with an overlapping gap can see and approach them directly, removing the need for either side to send the first message. |
| 4 | When no friend is available and no match is found during a free time gap, students default to unstructured, unsatisfying ways of passing time (scrolling their phone, sitting alone) instead of doing something that actually fits the time they have. | Students manually decide what to do in the moment, with no guidance on what's feasible given the length of the gap and their own interests, so they default to the same repetitive activities. | Automatically suggest individual activities, nearby clubs, or one time events filtered by the exact duration of the student's gap and their registered interests, so an unmatched gap still has something meaningful attached to it. |
| 5 | Students without an established friend group (transfer students, first semester students, or those whose social circle changed in later semesters) struggle to break into groups that already formed earlier, leaving them isolated even though they're regularly on campus. | They rely on incidental small talk before or after class and hope it eventually develops into an invitation, a process that rarely produces a real connection and can take an entire semester. | Let students join an open, activity based plan instead of being matched with a specific stranger, so the shared activity, not an existing personal connection, is what lowers the barrier to entry into a group. |
| 6 | Even after two students agree to spend a gap together, neither one knows how or when to end the interaction gracefully, which adds a layer of social anxiety that discourages students from starting the meetup in the first place. | The ending is left to whoever is willing to invent an excuse to leave, or the interaction drags on past the point either person is comfortable with. | Give every matched meetup a built in, natural ending, a fixed short time window or a shared walk to the next class, so neither student is responsible for deciding when it's over. |
| 7 | Even when a nearby student is visibly free, others hesitate to approach because they have no way of knowing whether the person is actually a student, whether they share any real context, or whether the interaction will be awkward with a complete stranger. | Students fall back on approaching only people they already recognize from a class or a shared friend, which reduces the pool to almost the same closed circle the app was meant to open up. | Verify accounts through the institutional email and surface shared context on every profile (same faculty, overlapping courses, common clubs or mutual connections), so an approach is never toward a total stranger but toward someone with a visible point in common. |
| 8 | Broadcasting your free time and current location to the whole university feels exposing, so students keep their availability turned off and the network stays empty precisely during the gaps it was designed for. | Students only share their availability in closed chats with people they already trust, which reproduces the original problem: the signal never reaches anyone outside the existing circle. | Give granular, temporary visibility control: availability is published only for the duration of that specific gap and only to the audience the student chooses (friends, same faculty, shared interests, or open campus), so exposure is always bounded in time and scope. |
| 9 | | | |
| 10 | | | |
| 11 | | | |
| 12 | | | |

## 4. Context Canvas

_Provide the Context Canvas for the proposed solution, following the MS3-O1 template. Include all required sections (actors, environment, technology, constraints, etc.)._

`[Context Canvas image/diagram placeholder]`

## 5. Business Questions

The following are the 10 business questions defined for Gap, classified by type.
Each question indicates the data source required to answer it.

### Type 1 — App's telemetry

| # | Question | Required data |
|---|----------|---------------|
| 1 | What is the average matching processing time, measured in milliseconds, when a student requests a connection?| Timestamp of match request sent, timestamp of match result returned (both in milliseconds), per request, aggregated to compute the average. |

### Type 2 — Direct user experience improvement

| # | Question | Required data |
|---|----------|---------------|
| 2 | What percentage of match requests result in a completed match? | Match request sent per student, match result (successful/no match found) per request, aggregated per day. |
| 3 | For a student who just requested a match, how long will they have to wait to get a result? |Timestamp of match request sent, timestamp of match result delivered, per request. |
| 4 | Do users who receive the first signal from the other side participate more than those who must initiate contact? | Match initiator, subsequent participation rate |
| 5 | Does physical distance within campus explain match acceptance? | Location of both users, match acceptance |

### Type 3 — New or deprecated/updated features

| # | Question | Required data |
|---|----------|---------------|
| 6 | Given a gap with a defined time, location and activity, what is the probability that it results in a meetup? | Historical gaps with outcome, gap context |
| 7 | Which users are at highest risk of abandoning the app after a streak of attempts without a meetup? | Attempt sequence per user, last active session |
| 8 | Which time slots are expected to reach sufficient critical mass of available users next week? | Uploaded schedules, historical availability per slot |

### Type 4 — Benefits from data

| # | Question | Required data |
|---|----------|---------------|
| 9 | Of the students with a gap during lunch time, how many end up going to a restaurant proposed by Gap? |Registered gap start and end time per student, lunch time window (e.g. 12-2pm), proposed activity type (restaurant/food), attend confirmation per match, aggregated per day. |

### Type * — Combination of two or more types

| # | Question | Reason |
|---|----------|--------|
| 10 | Do the meetups generated by Gap translate into sustained friendships and a greater sense of belonging outside the app? | Gap only observes what happens inside the platform; it has no visibility into the relationship afterwards, nor a validated well-being instrument |

## 6. VD Map (Visualization - Data Map)

_The VD Map must display all business questions above. Data sources must be obtainable through the designed solution or be publicly available._

`[VD Map image/diagram placeholder]`

| Business Question # | Data Source(s) | Visualization Type |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
