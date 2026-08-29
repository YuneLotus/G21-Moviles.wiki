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
| 9 | When two students already know they will share the same gap later in the day (a 3-hour free block after their last class), Gap only shows real-time availability, so there is no way to plan that meetup ahead of time.|Students try to lock in the plan over WhatsApp hours in advance, but replies trickle in slowly and unevenly; by the time everyone finally confirms, the gap is nearly over or the group has already scattered across campus. | Let students publish a future gap as soon as it appears on their imported schedule, so friends and matched peers can see it and commit hours ahead of time, turning reactive matching into planned meetups without losing the low-effort nature of a normal gap post.|
| 10 |When a match or activity suggestion does not fit (wrong location, mismatched interest), the student has no way to flag it; after a couple of bad suggestions they stop trusting and opening the app, even though the underlying availability signal is still accurate. |Right now the student simply ignores the suggestion and quietly stops using that feature, with the team never finding out what went wrong or getting a chance to fix it. |Add a quick post-gap rating (helpful / not helpful) on the suggested match or activity, and use that feedback to recalibrate the recommendation algorithm for that student and similar profiles, closing the gap between what was suggested and what was actually needed. |
| 11 | | | |
| 12 | | | |

## 4. Context Canvas

_Provide the Context Canvas for the proposed solution, following the MS3-O1 template. Include all required sections (actors, environment, technology, constraints, etc.)._

<img width="4100" height="1221" alt="contextcanvas_final" src="https://github.com/user-attachments/assets/b709eddc-4304-435b-a114-d0878ed9aef6" />

[contextcanvas_final.drawio](https://github.com/user-attachments/files/31581208/contextcanvas_final.drawio)


## 5. Business Questions

| # | Business Question | Type | Required data | Why this type |
|---|---|---|---|---|
| 1 | Which calendar provider fails to synchronize most often? | Type 1 | Sync service logs: provider, error code, timestamp | The subject is the system reporting on itself. Developers consume the answer to fix a connector, not to redesign anything users see. |
| 2 | At which step do students most often leave the gap-publishing process? | Type 2 | Screen and event tracking across the publishing flow | Points to friction inside a flow that already exists. The decision is how to simplify that flow. |
| 3 | How long after a gap starts do students open the app? | Type 2 | Imported schedules + session start events | Shows whether the app reaches students while the gap is still usable. The decision is when to prompt within the current experience. |
| 4 | Which gap durations most often end without a match? | Type 2 | Published gaps (duration) + match outcomes | Tunes how the existing matching experience behaves for short and long gaps. No new functionality is implied. |
| 5 | Which parts of the app do students spend the most time in during a gap? | Type 2 | Screen-level time and navigation events | Reveals where attention actually goes inside the current interface, guiding what to prioritize on screen. |
| 6 | Which connection method leads to more accepted meetups: open plans or direct invitations? | Type 3 | Match events labeled by connection mechanism + acceptance outcome | Two competing mechanisms; the answer decides which one is reinforced and which may be deprecated. |
| 7 | Which GAPS features do students stop using after their first week? | Type 3 | Feature usage events per user cohort over time | The answer decides whether a feature is kept, reworked, or removed. |
| 8 | Which visibility option leads to the most accepted connections? | Type 3 | Visibility configuration per published gap + accepted connections | Determines whether visibility options are kept, changed, or reduced. |
| 9 | When and where do the most students have free time on campus? | Type 4 | Aggregated imported schedules + location of published gaps | The consumer is campus administration and student organizations. The decision — where to open spaces, when to program activities — happens entirely outside the app. |
| 10 | Which interests are shared by the largest groups of students who are free at the same time? | Type * | User interest profiles + overlapping gap windows | Combines Type 2 and Type 4: it improves recommendations and group suggestions inside the app, and the aggregated interest clusters are valuable to clubs planning their offering. |
## 6. VD Map (Visualization - Data Map)
<img width="1408" height="520" alt="VDMAP COLOR" src="https://github.com/user-attachments/assets/a59cc2b7-3bc6-4471-86fd-0565b90283f3" />

<img width="1600" height="1215" alt="VDMAP" src="https://github.com/user-attachments/assets/ee401e96-7eaa-4cd6-8099-a94fab1af45b" />

| BQ # | Data source(s) | Visualization type |
| --- | --- | --- |
| 1 | Calendar-sync service logs (provider, error code, timestamp) — generated by the app itself. | Internal ranking/table (bar chart) for the development team. |
| 2 | Screen and flow events during gap-publishing — generated by the app itself. | Funnel chart for internal use. |
| 3 | Imported schedule (gap start) + session-open events — generated by the app itself. | Time-delta histogram + smart in-app reminder trigger. |
| 4 | Published gaps (duration) + match outcomes — generated by the app itself. | Stacked bar chart by duration range. |
| 5 | Screen-level time and navigation events — generated by the app itself. | Heat map / ranked bar chart by screen. |
| 6 | Match events tagged by mechanism (Open Table vs. direct invite) + acceptance outcome — generated by the app itself. | Comparative bar chart for product decisions. |
| 7 | Feature usage events per weekly user cohort — generated by the app itself. | Cohort retention line chart. |
| 8 | Visibility configuration per published gap + accepted connections — generated by the app itself. | Ranked bar chart by visibility option. |
| 9 | Aggregated schedules + location of published gaps (generated by the app) combined with the public campus zone map. | Campus heat map by hour block (exportable report for administration/student organizations). |
| 10 | Interest profiles + overlapping gap windows — generated by the app itself. | In-app suggestion card (groups/activities) + external interest-cluster report for clubs. |
