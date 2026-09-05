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

**Empathy Map #1 – José Cuartas**

<img src="https://github.com/user-attachments/assets/56288747-78cd-4564-b89e-630df05304a4" width="500" alt="1">


### WHO are we empathizing with?

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A second-semester Systems Engineering student who comes from outside Bogota and commutes daily by TransMilenio. |
| 2 | What is the situation they are in? | He has two to three long gaps a week with no one to talk to, sometimes broken up by a brief run in with someone he knows. |
| 3 | What is their role in the situation? | He helps others interact during group activities, but withdraws and stays quiet during individual tasks or when he does not feel like talking. |
| 4 | What relationships/social context surround them? | Old friendships have faded since many classmates are too shy to talk to each other, and his one attempt to reconnect with a classmate was not reciprocated. |

### What do they need to DO?

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Find an indirect way to meet new people, ideally through someone else introducing him rather than approaching strangers himself. |
| 2 | What job do they want or need to get done? | Fill his long gaps with company instead of spending them alone on his phone or at the library. |
| 3 | What decision do they need to make? | Whether to keep waiting for someone else to make the introduction, or take the first step himself despite feeling insecure about it. |
| 4 | How will we know they succeeded? | When he can meet new people easily and feels confident afterward, instead of tired and unmotivated. |

### What do they SEE?

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Long gaps between classes, the bus stop while waiting to get home, and the library where he spends time alone. |
| 2 | What do they see friends/peers doing? | Classmates who are shy and rarely start conversations with people outside their own group. |
| 3 | What do they see in the market/marketplace? | General messaging apps that let him contact people he already knows, but nothing that helps him meet people open to new connections. |
| 4 | What do they see others struggling with? | Other classmates who also seem too shy to talk to people outside their circle. |

### What do they SAY?

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "Meeting people outside my current circle matters more to me than almost anything else about university." |
| 2 | What can we imagine them saying? | "I wish I didn't have to be the one to make the first move every time." |
| 3 | What do they say about their attitude in public? | He joins group projects deliberately so classmates can see a side of him different from how he usually comes across. |
| 4 | What do they say about their needs? | He believes something that helps him meet people without taking the first step would boost his confidence, even if it does not fully solve how he feels. |

### What do they DO?

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Stays on his phone waiting for the bus or goes to the library instead of going home, since he lives far away. |
| 2 | What can we imagine them doing? | Watching how classmates interact in group settings, since that is where he feels most comfortable engaging. |
| 3 | What do they do to solve the problem today? | Joins group projects to be seen differently, and occasionally calls friends abroad when he feels alone. |
| 4 | What do they tell others about their behaviors? | He frames his solitary gaps as just part of his routine rather than admitting how tired and unmotivated they leave him. |

### What do they HEAR?

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | Very little from old friends, since those friendships have faded as people found new groups. |
| 2 | What do they hear from people who influence them? | An older student once introduced him to new people in his first semester, which he still refers back to. |
| 3 | What do they hear in their environment? | Mostly silence, since many classmates around him are too shy to start conversations themselves. |
| 4 | What media/channels influence them? | Calls with friends abroad, which distract him briefly but do not really solve the feeling. |

### What do they THINK and FEEL?

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Feels insecure approaching new people on his own, and exhausted and flat by the end of a mostly solitary day. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants to be introduced to people rather than introduce himself, and wants something that boosts his confidence indirectly. |
| 3 | What worries them most? | Not whether others judge him, but whether the other person would actually enjoy talking to him. |
| 4 | What makes them feel successful/relieved? | Felt genuinely more confident and comfortable the one time someone else made the introduction for him. |

### Empathy Map #2 – Juan Miguel

<img src="https://github.com/user-attachments/assets/f01801b4-529b-4ae5-8620-10fdd88c0c1e" width="500" alt="2">


### WHO are we empathizing with?

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A second-year Industrial Engineering student who regularly coordinates plans across three separate friend groups, with a weekly schedule that changes often. |
| 2 | What is the situation they are in? | Landing on a workable time for a plan usually takes several days of back and forth messaging, and sometimes falls apart before it happens. |
| 3 | What is their role in the situation? | He waits for someone else to send the first message in the group chat rather than proposing a time himself. |
| 4 | What relationships/social context surround them? | Three regular friend groups, each coordinated informally over a group chat, where availability gets shared once and after that everyone relies on memory. |

### What do they need to DO?

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Get a faster way to land on a time everyone can do, instead of days of back and forth messaging. |
| 2 | What job do they want or need to get done? | Land on a time the whole group can commit to without risking a plan that falls through. |
| 3 | What decision do they need to make? | Whether to keep waiting for full agreement, or take the risk of proposing a time himself. |
| 4 | How will we know they succeeded? | When a plan gets confirmed quickly instead of dragging out over days, without plans restarting from scratch every time someone's schedule shifts. |

### What do they SEE?

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Conflicts surfacing one by one as people reply in the chat, instead of all at once. |
| 2 | What do they see friends/peers doing? | Someone in the group eventually breaking out of the chat to call people directly when the conversation stalls. |
| 3 | What do they see in the market/marketplace? | A group chat for messaging where calendars get shared once and then no one updates them. |
| 4 | What do they see others struggling with? | Other people in the group hesitating to commit first, which stalls the whole plan. |

### What do they SAY?

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | "Let's just forget it" when ready to give up on a plan. |
| 2 | What can we imagine them saying? | He wishes plans didn't have to restart from scratch every time someone's schedule shifts. |
| 3 | What do they say about their attitude in public? | He goes along with whatever the group eventually lands on, without pushing to be the one who proposes a time. |
| 4 | What do they say about their needs? | He wishes there were a faster way to land on a time everyone can do, instead of days of back and forth. |

### What do they DO?

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Waits for someone else to send the first message in the group chat. |
| 2 | What can we imagine them doing? | Scrolling back through old messages looking for a shared calendar instead of checking something current. |
| 3 | What do they do to solve the problem today? | Regularly coordinates plans across three separate friend groups, defaulting to the group chat and memory. |
| 4 | What do they tell others about their behaviors? | He describes spending four days going back and forth before settling on a time for a friend's birthday plan as just how it goes. |

### What do they HEAR?

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | Conflicts surfacing one by one as people reply in the chat with their availability. |
| 2 | What do they hear from people who influence them? | Friends dropping out of a plan days after it was floated, saying they can't make the proposed date. |
| 3 | What do they hear in their environment? | Mostly the group chat itself, with messages piling up as the conversation drags on. |
| 4 | What media/channels influence them? | The group chat is effectively the only channel shaping how the group coordinates. |

### What do they THINK and FEEL?

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Frustrated waiting on everyone else to commit, at times ready to give up on the plan entirely. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants a faster, lower-effort way to land on a workable time without days of back and forth. |
| 3 | What worries them most? | Being the one who risks proposing a time that ends up falling through for someone else. |
| 4 | What makes them feel successful/relieved? | Relieved when someone finally takes direct action, like calling instead of continuing to text. |

### Empathy Map #3 – Valentina

<img src="https://github.com/user-attachments/assets/1abb6d49-32ee-4ce2-b525-e32000cf511b" width="500" alt="4">

### WHO are we empathizing with?

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A third-semester student who transferred from another city and university and does not yet have an established friend group. |
| 2 | What is the situation they are in? | She arrived after everyone had already paired off, which makes fitting in now feel harder than it would have at the start. |
| 3 | What is their role in the situation? | She acts like a spectator to conversations and plans that are already in motion around her, rather than someone already part of them. |
| 4 | What relationships/social context surround them? | Groups that already know each other well are the norm around her, and old friends from her previous city fill the gap for now, mostly through messages. |

### What do they need to DO?

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Find a way to meet people without having to explain her transfer story every single time. |
| 2 | What job do they want or need to get done? | Decide whether to wait for things to fall into place naturally, or actively look for a way to meet people sooner. |
| 3 | What decision do they need to make? | Whether to keep relying on small talk before and after class, or risk coming on stronger with an already formed group. |
| 4 | How will we know they succeeded? | When someone includes her in a plan without her having to ask first, instead of that being a rare exception. |

### What do they SEE?

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Groups that already know each other well at lunch tables and in hallways. |
| 2 | What do they see friends/peers doing? | Classmates making plans in conversation that reference memories she was never part of. |
| 3 | What do they see in the market/marketplace? | Messaging apps she has tried, none of which actually point her toward people open to meeting someone new. |
| 4 | What do they see others struggling with? | Other transfer and exchange students following the same pattern, eating alone or leaving campus right after class. |

### What do they SAY?

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | She describes explaining her transfer story over and over as a cost she keeps paying that others never have to. |
| 2 | What can we imagine them saying? | Part of her wants to just wait for things to fall into place naturally, part of her wants to go looking sooner. |
| 3 | What do they say about their attitude in public? | She avoids coming on too strong with an already formed group, since that risks looking needy. |
| 4 | What do they say about their needs? | She would rather be included first than have to push her way into a group that already feels closed. |

### What do they DO?

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Relies on old friends from her previous city for connection, mostly through messages. |
| 2 | What can we imagine them doing? | Watching how established groups interact, gauging whether there is an opening to join in. |
| 3 | What do they do to solve the problem today? | Small talk before and after class is her strategy, in the hope it eventually grows into something more. |
| 4 | What do they tell others about their behaviors? | Lunch alone and reviewing class notes is how she frames most of her gaps, without mentioning how isolating it feels. |

### What do they HEAR?

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | Classmates casually referencing shared history and memories she was never part of. |
| 2 | What do they hear from people who influence them? | Little that leads to an actual invitation, mostly small talk before or after class. |
| 3 | What do they hear in their environment? | Conversations and plans already in motion around her at lunch tables and in hallways. |
| 4 | What media/channels influence them? | Messages from friends back in her previous city, her main source of connection for now. |

### What do they THINK and FEEL?

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Nervous just imagining walking up to a group that already feels closed, and frustrated that friendships used to come without this much effort. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants to meet people without repeating her transfer story every time, and wants to be included rather than have to ask. |
| 3 | What worries them most? | Coming across as needy by trying too hard to join a group that is already fully formed. |
| 4 | What makes them feel successful/relieved? | A small wave of relief on the rare occasion someone thinks to include her first. |

### Empathy Map #4 – Emilia Mejía

<img src="https://github.com/user-attachments/assets/30f7869d-6831-4a88-a6ad-95f33c14fb40" width="500" alt="3">
---

### WHO are we empathizing with?

| # | Question | Answer |
|---|---|---|
| 1 | Who is the person we want to understand? | A fifth-semester Biology student who entered university with her boyfriend and, after the breakup, realized she had not built her own social group. |
| 2 | What is the situation they are in? | Her schedule alternates between class, an open stretch, and then a long lab, rarely in a predictable pattern, which often leaves her without company. |
| 3 | What is their role in the situation? | She messages the one or two closest friends she has when looking for company, and stops the search there if they are busy. |
| 4 | What relationships/social context surround them? | She knows classmates but rarely spends free time with them, and by fifth semester most people around her already belong to an established social group. |

### What do they need to DO?

| # | Question | Answer |
|---|---|---|
| 1 | What do they need to do differently? | Find a way to see which of the people she already knows are free right now, instead of messaging people individually. |
| 2 | What job do they want or need to get done? | Decide how to spend a long gap and, when she wants company, find someone available without widening the search to people she barely knows. |
| 3 | What decision do they need to make? | Whether to accept spending the gap alone, or keep looking for a friend who happens to be free at the same time. |
| 4 | How will we know they succeeded? | When she can tell that someone she knows is free and open to spending time together, instead of relying on chance. |

### What do they SEE?

| # | Question | Answer |
|---|---|---|
| 1 | What do they see in their immediate environment? | Her lab schedule creates irregular blocks, often a morning class then a free stretch then a long afternoon lab. |
| 2 | What do they see friends/peers doing? | She knows classmates but rarely spends free time with them, since schedules rarely line up. |
| 3 | What do they see in the market/marketplace? | Messaging apps that let her check whether a specific friend is available, but nothing that shows this for everyone she knows at once. |
| 4 | What do they see others struggling with? | Someone she knows may be nearby and free without her knowing it. |

### What do they SAY?

| # | Question | Answer |
|---|---|---|
| 1 | What have we heard them say? | She describes herself as too independent now, and wishes she did not depend so much on chance to have company. |
| 2 | What can we imagine them saying? | She believes the real cause of her problem is that her schedule and her friends schedules rarely match, not that she lacks friends. |
| 3 | What do they say about their attitude in public? | She sometimes genuinely prefers being alone on short gaps, but wants the option of company on long ones. |
| 4 | What do they say about their needs? | She thinks she would be more comfortable with someone she does not know well if that person also wanted company. |

### What do they DO?

| # | Question | Answer |
|---|---|---|
| 1 | What have we observed them doing? | Only the one or two closest friends get a message when she is looking for company. |
| 2 | What can we imagine them doing? | Deciding whether to widen the search or just accept the gap alone, depending on her mood and how long the gap is. |
| 3 | What do they do to solve the problem today? | Sits somewhere to study, eat, or scroll through her phone, which is how most long gaps actually get spent. |
| 4 | What do they tell others about their behaviors? | She describes herself as having become more independent and accustomed to spending free time alone. |

### What do they HEAR?

| # | Question | Answer |
|---|---|---|
| 1 | What do they hear their friends/peers saying? | That they are in class, busy, or off campus, when she checks whether they are available. |
| 2 | What do they hear from people who influence them? | Conversations with classmates that stay related to classes and labs rather than turning into invitations. |
| 3 | What do they hear in their environment? | Little beyond her own schedule, since most people around her already belong to an established group. |
| 4 | What media/channels influence them? | Messaging apps are her main way of checking availability, which means she has to ask people individually. |

### What do they THINK and FEEL?

| # | Question | Answer |
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | Uncertain when she does not know who is available, and lonely when she wants company but cannot find anyone. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | Wants an easy way to know who is free, and independence that comes from choosing to have alone time, not from lack of options. |
| 3 | What worries them most? | Boredom during long gaps that end up with no plan and no one around. |
| 4 | What makes them feel successful/relieved? | The one time she saw a friend sitting outside a building with clearly nothing to do, approached her, and they went for coffee together. |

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

## 11. Repository Evidence and Collaboration

The team used **GitHub Issues, Milestones, and a GitHub Projects Kanban board** to organize, distribute, and track the work completed during the sprint.

A total of **37 issues** were created. Of these, **36 were individual issues**, with **6 tasks assigned to each of the six team members**, and **1 additional group issue assigned to the entire team** for the final repository evidence and collaboration review.

The individual issues were distributed according to the main areas of the deliverable. To keep related work organized, the team used four main milestones:

* **BQs, Revenue & Value Proposition:** 6 issues assigned to Sofia Arias, including the revenue model, value proposition, Business Questions, Wiki publication, video recording, and persona review.
* **Quality Scenarios & Ethics:** 12 issues divided between Nicolás Godoy and Daniela Martínez. Their work included the 12 quality scenarios, ethics video preparation and editing, scenario validation, Wiki publication, and Context Canvas updates.
* **Functional Scenarios:** 6 issues assigned to Sofia Morato, including drafting scenarios 1–12, formatting them according to the book framework, publishing them to the Wiki, recording the corresponding video segment, and fixing the personas according to milestone feedback.
* **VD Map & Empathy Maps:** 12 issues divided between Joel Niño and Miguel Cabrera, including updates to the VD Map, peer reviews, Business Question changes, Wiki publication, video recording, and corrections to the four empathy maps.

This distribution gave each team member a clear set of responsibilities while still including review activities between members. Several tasks specifically involved reviewing or validating another team member's work, which helped maintain consistency between the different sections of the deliverable.

The team also used the **GitHub Projects Kanban board** to visualize the workflow and overall progress of the sprint. Issues were placed on the board according to their current status, making it easier to identify pending work, tasks in progress, and completed tasks. This provided a shared view of the order and progress of the work throughout the sprint.

**Kanban Board:** https://github.com/users/YuneLotus/projects/4

Finally, the team created one **group issue, “Repository Evidence & Collaboration Review,” assigned to all six members**. This issue was used to coordinate the final review of the repository and verify that the Kanban board, milestones, issues, and other required collaboration evidence were complete and organized for the final deliverable.

Overall, this strategy worked well because it made the distribution of work clear and visible for the entire team. Assigning specific issues to each member helped ensure that everyone had a defined responsibility and contributed equally to the sprint. The milestones helped organize related tasks, while the Kanban board made it easier to follow progress and identify work that was still pending. The review tasks and the final group issue also helped us verify that the different sections were consistent and that all members were actively completing their assigned work.
