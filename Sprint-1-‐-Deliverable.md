# Sprint 1 - Solution Context and Design

## 1. Problem, Solution, Revenue Model and Value Proposition

### 1.1 Selected Problem

University students often have long, unstructured gaps between classes. These gaps are created by irregular schedules, lab sessions, or timetables that no longer match between friends. Students often spend these gaps alone. There is currently no reliable way to know who else is free at the same time. The usual way students try to coordinate nowadays is by sending WhatsApp messages and trying to remember everyone's schedule (That's what we learned from the Interviews), this process is slow, uncertain, and uncomfortable to start.

This problem, Problem A: Recurring Social Disconnection in Free Time Gaps, as defined in MS2/MS3, was the only one of four candidate problems confirmed independently in three separate interviews. Juan Miguel, a second year Industrial Engineering student who coordinates around 3 friend groups whose plans usually take days to confirm. Jose Cuartas, a second semester Systems Engineering student who is alone during 2 to 3 gaps each week. And Emilia, a fifth semester Biology student, whose irregular lab schedule leaves little overlap with friends she already has. During MS3's convergence process, the team confirmed this through dot voting. Problem A received 5 of the team's votes, compared to 2, 1, and 1 votes for the candidates about misaligned eating, mental health, and meal planning. It was the only problem supported by more than one interview. If this problem is not solved, it keeps causing loneliness and weakens the overall university experience, especially for students without an established group, such as first semester or transfer students, and for students whose existing groups have trouble coordinating schedules.

### 1.2 Proposed Solution

Our proposed solution: Gap, is a mobile app that reduces this disconnection. It makes free time visible, lowers the social risk of reaching out, and gives students something meaningful to do during a gap, whether or not a social match happens. It directly targets the three moments every student goes through during a gap, based on the pain points identified in the MS2/MS3 interviews and empathy maps.

First, Gap makes availability visible instead of assumed. Students register their free time so the app, not the student, shows who else is nearby. This replaces the current pattern of messaging one or two close friends and defaulting to being alone the moment they are not available. Second, it lowers the effort and risk of acting on that visibility through low pressure features like Open Table, which lets a student mark themselves as open to company without sending a request, and activity based plans that students can simply join, so the activity itself becomes the invitation instead of a specific person. Third, when no match happens, Gap suggests individual activities, one time events, or clubs matched to the student's interests and the length of their gap. This treats a gap spent alone by choice as a valid outcome, not a failure, reflecting what Emilia pointed out: being alone is not the problem, an empty gap is.

These base features are paired with smart, data driven features from the same brainstorming session. This includes personalized icebreakers, learned activity recommendations, and automatic alerts about nearby availability, so Gap adapts to how it is used instead of staying static.


### 1.3 Revenue Model

Gap depends on network effects: the app only works if enough students in the
same place publish their availability at the same time. Charging students for
access would break exactly that, since every student who does not pay is a
student someone else cannot match with. For that reason the individual user is
never the primary payer. Revenue comes from the actors who benefit from the
connections Gap produces.

**Institutional licensing (primary).** The university pays an annual license per
active student to deploy Gap under its own institutional email domain. The
incentive is direct: social isolation during the first semesters is a known
driver of dropout, and Bienestar Universitario currently has no instrument to
detect or act on it. Gap gives the institution both an intervention and, through
BQ 11, aggregated evidence of when and where students are free on campus, which
informs decisions about opening spaces and scheduling activities.

**Promoted activities for student organizations (secondary).** When no social
match is found, Gap already suggests clubs, one-time events, and individual
activities filtered by gap duration and interests. Student organizations and
campus services can pay to have their events prioritized within that suggestion
feed, reaching students precisely during the window when they are free, nearby,
and looking for something to do. Promoted entries are always labeled as such and
are still filtered by relevance, so a paid placement never overrides the
duration and interest match.

**Optional premium tier (tertiary).** Non-essential conveniences (extended gap
history, additional visibility audiences, richer profile customization) are sold
as an individual subscription. Every feature that affects whether a match can
happen at all stays free, so the paid tier never fragments the availability
network.

The team explicitly rejects two models that are common in this space. Selling
individual behavioral or location data is incompatible with the granular,
time-bounded visibility control described in PAS 8, which is the reason students
would trust the app with their availability in the first place. General
third-party advertising is also rejected: a gap is short, and interrupting it
with unrelated ads would directly undermine the value the app is meant to
deliver.

### 1.4 Value Proposition

For university students who spend their free-time gaps alone, the obstacle is
not the absence of people nearby. It is that no one knows who else is free, and
that being the one to reach out first carries the risk of being ignored. Gap
makes availability visible without anyone having to ask, and turns the activity
itself into the invitation, so a student can join a plan instead of having to
approach a person.

The current alternative is to message one or two close friends in a group chat
and wait. That process is slow, replies arrive unevenly, and the gap is often
over before anything is confirmed. When those friends are unavailable, the
search stops there. Shared calendars solve a different problem: they show what
is already scheduled, not who is free right now and open to company, and they
still require someone to take the initiative. 

Gap's specific promise is that a student never has to expose themselves to a
personal rejection to use a gap well. Availability is published only for the
duration of that gap and only to the audience the student chooses. Accounts are
verified through institutional email and profiles surface shared context, so an
approach is never toward a complete stranger. Every meetup has a built-in
ending, which removes the anxiety of deciding when it is over. And when no match
happens, the gap still ends with something worth doing, because being alone by
choice is a valid outcome and only an empty gap is a failure.

---

## 2. PAS (Problems, Alternatives, Solutions)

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
| 11 | A single successful gap match rarely becomes anything more than a one-off; even when two students genuinely enjoyed spending a gap together, nothing in the experience prompts them to reconnect the next time their schedules overlap, so the app produces isolated good moments instead of the ongoing social connection students are actually looking for. | After a good match, students would have to manually exchange contact info and independently remember to check in with each other in the future — the same slow, initiative-heavy process the app was built to avoid in the first place. | Let either student flag a completed match as "would repeat," and automatically notify both the next time their free-time gaps overlap again, turning a one-time meetup into a low-effort, recurring connection without either person having to reinitiate contact from scratch. |
| 12 | Gap's location-based suggestions (Open Table pins, nearby activities) assume every student can reach any spot on campus equally easily, so students with a temporary or permanent mobility limitation either get matched to inconvenient or hard-to-reach locations, or quietly stop using the location features altogether. | Students currently have to ask individually, case by case, exactly where a match is sitting or how to get there, and decide manually whether the distance or terrain works for them, which adds friction on top of an already uncomfortable disclosure about their condition. | Let students set a private, optional mobility preference (e.g., maximum walking distance, ground-floor-only spots) that automatically filters which matches and locations are ever suggested to them, without requiring them to explain or disclose the reason to anyone else. |


---

## 3. Context Canvas


Context Canvas for the proposed solution (actors, environment, technology, constraints).


<img width="6398" height="867" alt="contextcanvas_final" src="https://github.com/user-attachments/assets/5eb08b3f-a885-4a63-b0ce-f832ae4dd7fd" />



[contextcanvas_final.drawio](https://github.com/user-attachments/files/31849570/contextcanvas_final.drawio)

---

## 4. Personas

_Team of 6: at least 3 prospective personas + 1 analytics persona (4 total)._

### Persona 1 
<img width="750" alt="Persona1 drawio (3)" src="https://github.com/user-attachments/assets/54661651-998a-4003-8db1-50aff9b15684" />


### Persona 2 
<img width="750" alt="Persona2 drawio" src="https://github.com/user-attachments/assets/71047325-c9b9-4491-ac5a-0b26d9e417ab" />


### Persona 3 
<img width="750" alt="Persona3- Juan Jose drawio" src="https://github.com/user-attachments/assets/dfacaffe-d5c5-44d8-b3ab-c4eb2941548b" />


### Persona 4 (Analytics Persona)

<img width="750" alt="Persona4 drawio" src="https://github.com/user-attachments/assets/be650634-5de9-4050-a182-1e384b42ef3f" />

---

## 5. Empathy Maps

### Empathy Map 1 – William – First semester student

<img width="650" height="1000" alt="Empathy map Nicolas Godoy" src="https://github.com/user-attachments/assets/a6f46fff-9518-402a-ac5c-b5d3afc229df" />


**WHO are we empathizing with?**

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A university student of first semester who regularly has free-time gaps between classes and often ends up spending them alone. |
| 2 | What is the situation they are in? | They have two to four hours of unstructured time between classes/labs, and either don't know who else is free or feel too shy to reach out. |
| 3 | What is their role in the situation? | They are a passive participant, waiting to be included rather than actively initiating social contact. |
| 4 | What relationships/social context surround them? | They belong to one or more friend groups, but coordinating with them is slow, and building new connections outside those groups feels risky. |

**What do they need to DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Take the first step to reach out to someone, or find a low-risk way to discover who else is available nearby. |
| 2 | What job do they want or need to get done? | Fill long gaps with meaningful company or activity instead of passing time alone on their phone. |
| 3 | What decision do they need to make? | Whether to message a friend, wait passively, or settle for a solo activity (library, food, phone). |
| 4 | How will we know they succeeded? | When they consistently find company or a satisfying activity during gaps instead of defaulting to isolation. |

**What do they SEE?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Classmates chatting in groups, empty benches, crowded common areas, and people already paired up. |
| 2 | What do they see friends/peers doing? | Friends posting in WhatsApp group chats trying to coordinate plans that take days to finalize. |
| 3 | What do they see in the market/marketplace? | General-purpose apps (WhatsApp, calendars) but nothing built specifically to match people's free time on campus. |
| 4 | What do they see others struggling with? | Other students also waiting for someone else to propose a time or a plan, creating a stall in coordination. |

**What do they SAY?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "Who's free right now?" "I don't want to be the one who suggests something and gets left hanging." |
| 2 | What can we imagine them saying? | "I wish there was an easier way to know who's around during this gap." |
| 3 | What do they say about their attitude in public? | "It's fine, I don't mind being alone" (even when it bothers them privately). |
| 4 | What do they say about their needs? | "I'd rather meet someone through a shared interest than approach a total stranger." |

**What do they DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Messaging one or two close friends first, and stopping the search if those friends are unavailable. |
| 2 | What can we imagine them doing? | Scrolling their phone, going to the library, or eating alone while waiting for the next class. |
| 3 | What do they do to solve the problem today? | Occasionally calling friends abroad or joining group projects to build visibility with classmates. |
| 4 | What do they tell others about their behaviors? | They downplay it, telling others they "don't mind" being alone to avoid seeming needy. |

**What do they HEAR?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | "Who's free?" messages that go unanswered for hours in the group chat. |
| 2 | What do they hear from people who influence them? | Classmates casually mentioning plans they were not included in. |
| 3 | What do they hear in their environment? | Conversations and laughter from groups nearby, reinforcing their sense of exclusion. |
| 4 | What media/channels influence them? | Social media showing peers' active social lives, which can amplify feelings of isolation. |

**What do they THINK and FEEL?**

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Fear that reaching out to someone new will be awkward or unwelcome; frustration at slow, unreliable coordination via chat. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants a low-friction way to find company or activities without having to take the first social step. |
| 3 | What worries them most? | Being perceived as "desperate" for company if they message too many people. |
| 4 | What makes them feel successful/relieved? | Unexpectedly running into an available friend, or being introduced to new people through a mutual connection. |

### Empathy Map 2 – Juan José – Second semester student

![jose](https://github.com/user-attachments/assets/59af5d9f-fae6-4b0c-b7a0-afc37786695a)


## WHO are we empathizing with?

| # | Question | Answer |
|---|----------|--------|
| 1 | Who is the person we want to understand? | A second semester Systems Engineering student who commutes daily from far away by TransMilenio and has several free time gaps between classes. |
| 2 | What is the situation they are in? | He often has one or two long gaps between classes and spends most of that time alone since many of his old friends have drifted into different groups. |
| 3 | What is their role in the situation? | He tries to be helpful and social in group activities, but tends to withdraw and stay quiet when it is an individual task or he does not feel like talking. |
| 4 | What relationships/social context surround them? | He has old friends from school whose paths have drifted apart and describes his career as a lonely one because many classmates are too shy to talk to each other. |

## What do they need to DO?

| # | Question | Answer |
|---|----------|--------|
| 1 | What do they need to do differently? | Find an indirect way to meet new people without always having to take the first step himself. |
| 2 | What job do they want or need to get done? | Decide how to spend a long gap and find someone to talk with, share time with, or play games with instead of waiting alone. |
| 3 | What decision do they need to make? | Decide whether to look for company such as an old friend nearby or simply accept spending the gap alone with his phone. |
| 4 | How will we know they succeeded? | When he can meet new people easily and enjoy his free time gaps with company instead of feeling alone and tired afterward. |

## What do they SEE?

| # | Question | Answer |
|---|----------|--------|
| 1 | What do they see in their immediate environment? | Long gaps between classes, the daily TransMilenio commute, and the video game room he used to enjoy but no longer visits. |
| 2 | What do they see friends/peers doing? | Classmates who are shy and do not talk to each other, and old friendships fading as people find new social groups. |
| 3 | What do they see in the market/marketplace? | Shared spaces like the library or the video game room that he can go to, but nothing that shows him who else is free at the same time. |
| 4 | What do they see others struggling with? | First semester students who mostly only know each other through mutual friends, showing how hard it is to build new connections. |

## What do they SAY?

| # | Question | Answer |
|---|----------|--------|
| 1 | What have we heard them say? | "It's been pretty good, but I just, I'm alone." "I don't even bother anymore." |
| 2 | What can we imagine them saying? | "Maybe there is someone I know nearby who also has some free time right now." |
| 3 | What do they say about their attitude in public? | He explains that he may look serious at first but is actually very different once people get to know him. |
| 4 | What do they say about their needs? | He says something that helped him meet people indirectly would boost his own confidence. |

## What do they DO?

| # | Question | Answer |
|---|----------|--------|
| 1 | What have we observed them doing? | Joins group projects to show he is more than just serious, avoids going home during gaps, and calls friends abroad for a short distraction. |
| 2 | What can we imagine them doing? | Checking his phone while waiting for the next bus and deciding whether to go to the library or just stay alone on campus. |
| 3 | What do they do to solve the problem today? | Eats lunch alone, spends his gaps on his phone, waits for the bus, or goes to the library. |
| 4 | What do they tell others about their behaviors? | He says he has gotten used to spending most gaps alone and feels tired and unmotivated after a day spent mostly by himself. |

## What do they HEAR?

| # | Question | Answer |
|---|----------|--------|
| 1 | What do they hear their friends/peers saying? | He rarely hears from his old friends since their schedules changed and they found new social groups over time. |
| 2 | What do they hear from people who influence them? | An older student once introduced him to new people, and that experience helped him enjoy university a lot more. |
| 3 | What do they hear in their environment? | Conversations among students who already know each other, usually because they share mutual friends. |
| 4 | What media/channels influence them? | Calls with friends abroad are his main way of connecting when he feels alone, since he has no easy way to find company nearby. |

## What do they THINK and FEEL?

| # | Question | Answer |
|---|----------|--------|
| 1 | What are their pains (fears, frustrations, anxieties)? | He feels insecure approaching new people, worries more about how he comes across than how others react, and feels alone during most gaps. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | He wants something that helps him meet people indirectly, someone to share his free time with, and a boost to his own confidence. |
| 3 | What worries them most? | Whether the other person will actually enjoy talking with him, more than what that person thinks about him at first. |
| 4 | What makes them feel successful/relieved? | Feeling more confident and comfortable, like the time a friend introduced him to new people in his first semester. |

### Empathy Map 3 – Juan Miguel – Second-year Industrial Engineering student

![juan](https://github.com/user-attachments/assets/5fd89dc8-a07c-4ad4-a05a-a25094e6f1c6)

**WHO are we empathizing with?**

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A second-year Industrial Engineering student who regularly coordinates plans across about three different friend groups, on top of a weekly schedule that changes so much he says he doesn't know what a given week looks like until he's already living it. |
| 2 | What is the situation they are in? | They're trying to lock in a group plan (e.g. a friend's birthday), but landing on a date/time everyone can make takes days of back-and-forth in a group chat, and sometimes it falls apart before it happens. |
| 3 | What is their role in the situation? | They're mostly a participant, not a driver — they wait for someone else to propose a time rather than taking charge of the coordination themselves. |
| 4 | What relationships/social context surround them? | Roughly three regular friend groups, each coordinated informally over WhatsApp, where availability gets shared once as a screenshot and after that everyone just relies on memory. |

**What do they need to DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Get a real, at-a-glance view of who's actually free instead of asking "¿quién está libre?" and waiting on replies to trickle in. |
| 2 | What job do they want or need to get done? | Land on a time the whole group can do without several days of back-and-forth, and without anyone having to risk proposing a time that falls through. |
| 3 | What decision do they need to make? | Whether to keep holding out for full agreement, or settle for going ahead with whoever's actually available. |
| 4 | How will we know they succeeded? | When a plan gets confirmed in a day or so instead of dragging out over four, and fewer plans get quietly dropped altogether. |

**What do they SEE?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | A WhatsApp group chat with messages piling up, replies trickling in slowly, and conflicts surfacing one at a time as people respond. |
| 2 | What do they see friends/peers doing? | Friends dropping in and out of a plan over several days as their individual schedule conflicts come up one by one. |
| 3 | What do they see in the market/marketplace? | WhatsApp for messaging and a calendar screenshot shared once in the group — nothing built specifically to keep everyone's free time visible and current. |
| 4 | What do they see others struggling with? | Other people in the group also hesitating to be the one who commits to a specific time, so the whole group stalls waiting for someone else to go first. |

**What do they SAY?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "¿Quién está libre?" "Nobody wants to be the one who picks a time and then it turns out someone can't make it." |
| 2 | What can we imagine them saying? | "I wish we didn't have to spend four days just agreeing on when to hang out." |
| 3 | What do they say about their attitude in public? | They go along with whatever the group eventually lands on, without pushing back or insisting everyone show up. |
| 4 | What do they say about their needs? | They'd rather have visibility into everyone's schedule up front than keep asking around message by message. |

**What do they DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Waiting for someone else to send the first message in the group chat rather than proposing a time themselves. |
| 2 | What can we imagine them doing? | Scrolling back through old chat messages hunting for a schedule screenshot instead of checking a live, current source. |
| 3 | What do they do to solve the problem today? | Nothing structured — everything defaults to group messaging and memory; it's never occurred to him to look for a dedicated tool. |
| 4 | What do they tell others about their behaviors? | He frames the four-day negotiation as just how it goes, not as a problem worth fixing on its own. |

**What do they HEAR?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | "¿Quién está libre?" messages sitting unanswered while people are in class or otherwise unavailable. |
| 2 | What do they hear from people who influence them? | Friends casually dropping out one by one, days after a plan was first floated, saying they can't make the proposed date after all. |
| 3 | What do they hear in their environment? | Not much beyond the group chat itself — mostly notification pile-up as the conversation drags on without resolving. |
| 4 | What media/channels influence them? | The WhatsApp group chat is effectively the only channel shaping how the group coordinates. |

**What do they THINK and FEEL?**

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Frustration at waiting on everyone else to commit; at one point ready to just give up on the plan entirely ("let's just forget it"). |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants a faster, lower-effort way to land on a workable time without days of back-and-forth. |
| 3 | What worries them most? | Being the one blamed if they propose a time that ends up not working for someone else. |
| 4 | What makes them feel successful/relieved? | Relief when someone finally breaks the stalemate and takes direct action, like calling people instead of continuing to text. |

### Empathy Map 4 – Emilia – Fifth-semester Biology student


![emilia](https://github.com/user-attachments/assets/7468bfd6-c7dc-4fe5-9ea6-f35018232a01)

**WHO are we empathizing with?**

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A fifth-semester Biology student who frequently has long and irregular free-time gaps because of classes and laboratory sessions. |
| 2 | What is the situation they are in? | She often has two to four hours between academic activities. Although she knows people at university, their schedules frequently do not match, so she often spends these gaps alone. |
| 3 | What is their role in the situation? | She checks whether one or two close friends are available, but usually stops searching if they are busy and adapts to spending the remaining time alone. |
| 4 | What relationships/social context surround them? | She has friends and knows classmates from Biology, but does not feel strongly connected to most classmates outside academic settings. Many students around her already have established social groups. |

**What do they need to DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Find an easier and less uncomfortable way to know who is available during the same gap instead of contacting people individually. |
| 2 | What job do they want or need to get done? | Decide how to spend a long gap and, when she wants company, find someone available to eat, study, get coffee, or simply talk with. |
| 3 | What decision do they need to make? | Decide whether she wants to spend the gap alone or with someone, and whether it is worth contacting friends to look for company. |
| 4 | How will we know they succeeded? | When she can choose how to spend her gap and find company when she wants it without repeatedly asking different people who is free. |

**What do they SEE?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Long breaks created by her Biology schedule, libraries and campus spaces where she waits, and groups of students spending their free time together. |
| 2 | What do they see friends/peers doing? | Friends following different class schedules and classmates usually spending time with already established social groups. |
| 3 | What do they see in the market/marketplace? | Messaging and schedule tools that allow her to contact people or check her own schedule, but do not directly show which people she knows are currently free. |
| 4 | What do they see others struggling with? | People may be physically close and available at the same time without knowing that the other person is also free. |

**What do they SAY?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "I've gotten used to doing things by myself." "I don't want to text five or ten people asking if someone wants to hang out." |
| 2 | What can we imagine them saying? | "Maybe someone I know is free right now, but I don't know who." |
| 3 | What do they say about their attitude in public? | She explains that being alone is not always a problem and that sometimes she genuinely prefers having time to herself. |
| 4 | What do they say about their needs? | She would like it to be easier to know who is available and wants to have the option of finding company when she feels like it. |

**What do they DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Messages one or two close friends when she wants company and stops searching when those people are unavailable. |
| 2 | What can we imagine them doing? | Checking how long the gap is and deciding whether to study, eat, relax, or look for someone depending on her mood and available time. |
| 3 | What do they do to solve the problem today? | Eats alone, goes to the library, studies, watches something, or uses her phone when she cannot find someone available. |
| 4 | What do they tell others about their behaviors? | She describes herself as having become more independent and accustomed to spending university free time alone. |

**What do they HEAR?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | Friends tell her they are in class, busy, or not on campus when she asks whether they are available. |
| 2 | What do they hear from people who influence them? | Conversations with classmates mainly remain related to classes and labs rather than becoming invitations to spend free time together. |
| 3 | What do they hear in their environment? | Conversations from groups of students eating, studying, and spending time together around campus while she is sometimes alone. |
| 4 | What media/channels influence them? | Messaging apps are her main way of checking whether close friends are available, which means she has to ask people individually. |

**What do they THINK and FEEL?**

| # | Question | Answer |
|---|----------|--------|
| 1 | What are their pains (fears, frustrations, anxieties)? | She feels awkward about messaging many people, finds it difficult to enter already established social groups, and can become bored or lonely during long gaps when she wanted company. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | She wants an easy way to know who is free, have the option to find company, and connect with people who share some interests or university context. |
| 3 | What worries them most? | Not knowing whether someone she knows might actually be available and feeling as though she is desperately searching for company if she asks too many people. |
| 4 | What makes them feel successful/relieved? | Clearly knowing that another person is free and open to spending time together, as happened when she unexpectedly saw an available friend and they went for coffee. |


### Empathy Map 5 – Valentina – Transfer student, third semester, new to Bogotá


<img width="600" height="1000" alt="Empathy map Daniela_page-0001" src="https://github.com/user-attachments/assets/adf56a64-a703-4da5-8638-fa4b988ca708" />

**WHO are we empathizing with?**

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A third-semester student who transferred from another city/university and has no established friend group yet, unlike most of her classmates who already know each other from earlier semesters. |
| 2 | What is the situation they are in? | She has several free-time gaps every day but does not know anyone well enough to reach out to during them, since she is still new to the program and the city. |
| 3 | What is their role in the situation? | She is an outside observer, watching how existing friend groups coordinate their time without having a way to join in. |
| 4 | What relationships/social context surround them? | She has classmates who are polite in class but already belong to tight-knit groups formed in earlier semesters, making her feel like an outsider looking in. |

**What do they need to DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Find a way to meet people gradually, without the pressure of breaking into an already-formed group all at once. |
| 2 | What job do they want or need to get done? | Build a small social circle at the university from scratch while still keeping up with a demanding transfer-student course load. |
| 3 | What decision do they need to make? | Whether to keep spending gaps alone while waiting to "naturally" make friends, or actively look for ways to meet people sooner. |
| 4 | How will we know they succeeded? | When she has at least a few people she can casually spend a free-time gap with, without having to explain that she is new every time. |

**What do they SEE?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Established friend groups sitting together at lunch, in hallways, and in common areas, clearly familiar with each other. |
| 2 | What do they see friends/peers doing? | Classmates greeting each other by name and making plans that reference shared history she was not part of. |
| 3 | What do they see in the market/marketplace? | General social or messaging apps, but nothing designed to help a newcomer specifically identify who else might be open to meeting someone new. |
| 4 | What do they see others struggling with? | Other transfer or exchange students who also seem to eat alone or leave campus immediately after class. |

**What do they SAY?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "Everyone already has their group, I don't know where I'd even fit in." |
| 2 | What can we imagine them saying? | "I wish there was a way to meet people without having to explain my whole transfer story every time." |
| 3 | What do they say about their attitude in public? | "I'm fine on my own for now, I just need time to settle in." |
| 4 | What do they say about their needs? | "I'd rather meet one or two people slowly than try to join a big group all at once." |

**What do they DO?**

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Eating lunch alone, reviewing class material during gaps, and leaving campus as soon as her last class ends. |
| 2 | What can we imagine them doing? | Watching how other groups interact from a distance, looking for an opening to join a conversation. |
| 3 | What do they do to solve the problem today? | Relies mostly on small talk with classmates before/after class, hoping it eventually turns into something more. |
| 4 | What do they tell others about their behaviors? | She frames it as "still getting used to the new university" rather than admitting she feels isolated. |

**What do they HEAR?**

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | Classmates making plans among themselves that she is not included in, simply because she was not part of the group from the start. |
| 2 | What do they hear from people who influence them? | Occasional friendly small talk from classmates, but nothing that leads to a concrete invitation to hang out. |
| 3 | What do they hear in their environment? | Laughter and conversation from established groups nearby, reminding her of the social circle she has not yet built. |
| 4 | What media/channels influence them? | Messages from friends back in her previous city/university, which she relies on for social connection in the meantime. |

**What do they THINK and FEEL?**

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Fear of being seen as an outsider, frustration that friendships elsewhere seem to form "automatically" while hers do not, anxiety about approaching an already-established group. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants a low-pressure way to be introduced to people who are also open to meeting someone new, rather than trying to break into a closed group. |
| 3 | What worries them most? | That she will finish the semester still without a real friend group, despite attending all her classes regularly. |
| 4 | What makes them feel successful/relieved? | Finding even one person in a similar situation (new, without an established group) to share free-time gaps with. |

---

## 6. Business Questions

_14 business questions total, distributed as: at least 2 type 1, 4 type 2, 4 type 3, 2 type 4, 2 type 5._

## 6. Business Questions

_14 business questions total, distributed as: at least 2 type 1, 4 type 2, 4 type 3, 2 type 4, 2 type *._

| # | Business Question | Type | Data Source | Rationale |
|---|-------------------|------|-------------|-----------|
| 1 | Which calendar provider fails to synchronize most often? | Type 1 | Sync service logs: provider, error code, timestamp | The subject is the system reporting on itself. Developers consume the answer to fix a connector, not to redesign anything users see. |
| 2 | At which step of institutional email verification do accounts most often fail to complete, and with which error? | Type 1 | Verification flow logs: step reached, error code, retry attempts, time to completion | The system reporting on its own onboarding process. The consumer is the development team and the decision is where to fix the verification connector. Nothing the student sees is redesigned. |
| 3 | At which step do students most often leave the gap-publishing process? | Type 2 | Screen and event tracking across the publishing flow | Points to friction inside a flow that already exists. The decision is how to simplify that flow. |
| 4 | How long after a gap starts do students open the app? | Type 2 | Imported schedules + session start events | Shows whether the app reaches students while the gap is still usable. The decision is when to prompt within the current experience. |
| 5 | Which gap durations most often end without a match? | Type 2 | Published gaps (duration) + match outcomes | Tunes how the existing matching experience behaves for short and long gaps. No new functionality is implied. |
| 6 | Which parts of the app do students spend the most time in during a gap? | Type 2 | Screen-level time and navigation events | Reveals where attention actually goes inside the current interface, guiding what to prioritize on screen. |
| 7 | Which connection method leads to more accepted meetups: open plans or direct invitations? | Type 3 | Match events labeled by connection mechanism + acceptance outcome | Two competing mechanisms; the answer decides which one is reinforced and which may be deprecated. |
| 8 | Which Gap features do students stop using after their first week? | Type 3 | Feature usage events per user cohort over time | The answer decides whether a feature is kept, reworked, or removed. |
| 9 | Which visibility option leads to the most accepted connections? | Type 3 | Visibility configuration per published gap + accepted connections | Determines whether visibility options are kept, changed, or reduced. |
| 10 | Which published gaps do students cancel or let expire without acting on them, and what do those gaps have in common? | Type 3 | Published gaps + cancellation and expiry events + gap attributes (duration, visibility audience, location, time of day) | Cancelled and expired gaps are already observable today. The answer decides whether publishing needs to be reworked, whether some visibility options should be deprecated, or whether a reminder mechanism has to be added. |
| 11 | When and where do the most students have free time on campus? | Type 4 | Aggregated imported schedules + location of published gaps | The consumer is campus administration and student organizations. The decision — where to open spaces, when to program activities — happens entirely outside the app. |
| 12 | Which faculties and semesters concentrate the highest amount of unmatched free time on campus? | Type 4 | Aggregated published gaps + match outcomes, joined with faculty and semester from the verified institutional profile | The consumer is Bienestar Universitario, not the app. The decision — which cohorts to target with wellbeing programming and where to concentrate resources — happens entirely outside Gap. Data is aggregated by cohort, never individual. |
| 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type * | User interest profiles + overlapping gap windows | Combines Type 2 and Type 4: it improves recommendations and group suggestions inside the app, and the aggregated interest clusters are valuable to clubs planning their offering. |
| 14 | Which campus locations are suggested often but rarely accepted by students with a mobility preference set? | Type * | Location suggestions + acceptance outcomes, filtered by private mobility preference, joined with publicly available campus accessibility data | Combines Type 2 and Type 4. Inside the app it recalibrates which locations are ever suggested to these students, addressing PAS 12. Outside it, the aggregated mismatch between suggested and accepted locations is evidence campus administration can use to prioritize accessibility work. |
---

## 7. VD Map (Visualization-Data Map) * se debe actualizar con las nuevas BQ

_The VD Map must display all 14 business questions above, and the data sources must be obtainable through the designed solution or be publicly available._

`[VD Map image/diagram placeholder]`

| Business Question # | Data Source(s) | Visualization Type |
|----------------------|------------------|----------------------|
| 1 |  |  |
| 2 |  |  |
| ... |  |  |
| 14 |  |  |

---

## 8. Functional Scenarios

*Team of 6: at least 12 functional scenarios. Format: User Action, System Response, Execution Context.*

| # | User Action | System Response | Execution Context |
|---|---|---|---|
| 1 | Laura Gómez publishes her current free-time gap because she wants to spend it with someone. | Gap publishes her availability for the selected time and makes it visible only to students who fit her visibility preferences. | Laura has just finished class and is on campus with almost three hours before her next lab. Her calendar is already connected to Gap, and she is using the app on her smartphone to see if someone is available. |
| 2 | Laura Gómez checks which of her friends are free during her current gap. | Gap compares Laura's availability with her friends' schedules and shows the people whose free time overlaps with hers. | Laura is in an active three-hour gap on campus. Her schedule and her friends' shared availability are already registered in Gap, so she can check who is actually free without messaging them one by one. |
| 3 | Valentina Rojas checks when the members of her friend group are free at the same time. | Gap compares the group's schedules and shows the time periods where the highest number of members have overlapping availability. | Valentina is trying to organize something with one of her friend groups. The members have already shared their schedules with Gap, and she is checking the app instead of searching through WhatsApp messages and schedule screenshots. |
| 4 | Juan José Pérez creates an Open Table at the place where he is already sitting. | Gap creates a temporary Open Table with its location, remaining duration, and optional activity, and makes it visible to compatible students nearby. | Juan is sitting in a common area on campus during a 90-minute gap. He has location access enabled and wants company, but directly inviting or approaching someone makes him uncomfortable. |
| 5 | Juan José Pérez joins an Open Table created by another student. | Gap confirms that Juan joined the Open Table and shows him its location, remaining time, activity, and the basic information he needs to find the other student. | Juan is on campus during a long gap and is browsing nearby Open Tables from his smartphone. He finds one that is close enough and ends before his next class. |
| 6 | Laura Gómez chooses who can see the gap she is publishing. | Gap applies the selected privacy settings and only shows Laura's availability to the audience she chose, such as friends or students with shared university context. | Laura is about to publish an active gap from her smartphone. She wants the option of finding company, but she does not feel comfortable making her location and availability visible to everyone on campus. |
| 7 | Juan José Pérez checks what he has in common with another student before deciding to join them. | Gap shows limited shared information such as interests, faculty, classes, clubs, or mutual connections. | Juan finds another student who is available during the same gap and open to company. Before joining, he checks their shared context because knowing something about the other person makes the interaction feel less uncomfortable. |
| 8 | Valentina Rojas creates an open lunch plan during a free period she shares with several friends. | Gap creates the plan with its activity, time, location, and available spots, and makes it visible to the friends Valentina selected. | Valentina sees in Gap that several members of her friend group are free around lunchtime. She is on campus and creates the plan directly from that shared time block instead of starting another coordination conversation in WhatsApp. |
| 9 | Laura Gómez connects her university calendar to Gap. | Gap imports her classes and labs, organizes them into her weekly schedule, and identifies the free periods between them. | Laura is setting up Gap on her smartphone. Her university schedule contains irregular classes and long laboratory sessions, so she connects her calendar instead of entering each activity manually. |
| 10 | Juan José Pérez asks for help starting a conversation after joining a plan with someone new. | Gap generates a short icebreaker based on information the two students have in common, such as an interest, class, program, or activity. | Juan has already joined a plan with another verified student, but they have never spoken before. Their profiles contain shared information that Gap can use to suggest a simple conversation starter before they meet. |
| 11 | Laura Gómez looks for something to do after finding that none of her friends or compatible social options are available. | Gap suggests solo activities, university events, clubs, or nearby options that fit her interests and the remaining duration of her gap. | Laura is on campus with almost two hours before her next lab. She has already checked for friends, Open Tables, and open plans, but no suitable social option is available during that time. |
| 12 | Laura Gómez stops sharing her availability after deciding that she wants to spend the rest of the gap alone. | Gap immediately removes her active availability and stops showing her as available to other students. | Laura published her gap earlier because she wanted company, but while studying she changes her mind and decides to spend the remaining time alone. She opens Gap from her smartphone and turns off her current availability. |

---

## 9. Quality Scenarios

_Team of 6: at least 12 quality scenarios. Format: Scenario Name, Quality Attribute, App Status and Context, Change in Context, System Reaction._
| Scenario Name | Quality Attribute | App Status and Context | Change in Context | System Reaction |
| :--- | :--- | :--- | :--- | :--- |
| **1. Instant Free-Gap Discovery** | **Performance** | The student is on campus with the app running in the background under normal cellular or Wi-Fi connectivity. | The student finishes class, opens the app, and taps the "Free Right Now" feed to see who is available. | The system queries mutual friends' overlapping schedules and displays the list of available peers and general campus zones in **less than 1.2 seconds** |
| **2. Spontaneous Free-Time Toggle** | **Usability** | The student has the app open on her phone while walking out of an early biology lab. | The student decides to announce she is free for the next 45 minutes by activating a quick status broadcast. | The system enables and broadcasts her free status to mutual contacts in under 2 taps and 4 seconds of user effort. |
| **3. Zone-Level Privacy Shielding** | **Privacy** | The user has active location permissions enabled and is marked as "Free on Campus" during an afternoon gap. | An approved contact views the user's current status and campus availability on the discovery feed. | The system displays only general zones ( Central Library, Engineering Labs, etc), completely omitting raw GPS coordinates from network payloads and API responses. |
| **4. Dismissal Hour Traffic Surge** | **Scalability** | The backend is operating at standard daytime capacity | At 1:50, thousands of students across campus finish classes simultaneously, causing a spike in concurrent queries within 3 minutes. | The infrastructure automatically balances the load and serves cached schedule snapshots, maintaining 0% dropped requests. |
| **5. Campus Wi-Fi Blindspot Resilience** | **Offline Resilience** | The student is browsing friends' schedules while moving through campus buildings. | Network connection drops abruptly | The app immediately displays cached schedule data with a "Last updated" timestamp without freezing or crashing, queues any outgoing interaction pings, and automatically resyncs within 2 seconds of signal restoration. |
| **6. All-Day Passive Battery Efficiency** | **Energy Efficiency** | The app is installed on a student's phone, running background services for geofence | The student moves across campus between classes over an **8-hour period** with typical device usage. | The system relies on passive OS geofencing and push triggers instead of continuous GPS polling, consuming less than 3% of total battery discharge across the 8-hour period. |
| **7. Academic Schedule Ingestion** | **Interoperability** | The student is setting up their profile during the first week of the semester. | The student imports an institutional `.ics` calendar file or links their Google Calendar containing a full semester schedule. | The system parses recurring classes, extracts mutual free gap intervals across the entire semester, and updates the profile in under 9 seconds. |
| **8. Institutional Domain Validation** | **Security** | A new user opens the registration screen on the mobile app. | The user attempts to register an account using an unverified personal email instead of the required university email domain. | The system rejects the registration attempt in under 1 second, displays a clear explanation requiring institutional domain verification, and prevents unverified access to campus student listings. |
| **9. Extensible Activity Tagging** | **Modifiability** | The system is in active production with existing logic matching students by schedule overlap. | The engineering team needs to introduce a new matching filter into the domain and data layer. | Developers integrate the new activity category and its corresponding query filter without modifying or breaking existing schedule-overlap algorithms, completing the change in less than 8 hours. |
| **10. Lunch-Hour Operational Uptime** | **Availability** | The cloud backend is serving requests during peak coordination hours on a weekday (11:00 AM – 2:00 PM). | One of the primary backend application instances experiences an unexpected process crash. | The health-checking load balancer detects failure and redirects all incoming student requests to healthy standby replicas within 30 seconds. |
| **11. Instant Privacy Blacklist / Blocking** | **Safety** | A student is visible to their classmates during common free gaps. | The student receives an unwanted interaction ping and selects "Hide my schedule from [User X]". | The system immediately updates access control rules in under 500 ms, removing the student from User X’s availability feed and blocking all future invitations. |
| **12. Real-Time Gap Alert Dispatch** | **Responsiveness** | The student’s mutual friends have the app in the background with notifications enabled during campus hours. | A student marks herself as "Free for the next 45 minutes at the Terrace". | The system matches nearby mutual contacts and delivers an actionable push notification to their devices in less than 2.5 seconds. |


---

## 10. Ethics Video

_Link to the 5-10 minute team video on ethical considerations for this sprint._

**Video link:** 

---

## 11. Repository Evidence / Collaboration

_Include evidence of repository management and collaboration practices: issues, milestones, Kanban board/project, pull requests, verbose commits, etc._

- **Kanban Board / Project link:** 
- **Milestones:** 
- **Issues:** 
- **Pull Requests:** 


