# MS3 - Defining a Solution: Problem, Solution, Empathy Maps, and Personas

## Brainstorming Process, Convergent Filtering, and Smart Features

**Problem 1 — Recurring Social Disconnection in Free Time Gaps** was selected as the direction for the app, the team ran a two-stage ideation process: a **divergent** phase to generate as many candidate ideas as possible, followed by a **convergent** phase to filter them down using a feasibility/desirability matrix. This mirrors the divergence–convergence cycle taught in class, where idea generation and idea selection are treated as two separate, deliberately non-overlapping activities so that judgment doesn't shut down creativity too early.

### Procedure Followed

1. **Individual review of evidence.** Each team member started from their own interview data — Joel from Jose Cuartas' interview, Sofía Morato from Emilia's interview, Miguel from Juan Miguel's interview, plus Daniela, Sofía Arias, and Nicolás from Problems 3 and 4 — and re-read the *Insights* and *Opportunities* tables already documented for their interview before writing anything down. This kept the ideation grounded in observed behavior rather than assumptions.
2. **Divergent sticky-noting.** Each member wrote ideas on individually color-coded sticky notes (see the name tags in the top-left of the board: Joel, Sofía Morato, Daniela, Sofía Arias, Nicolás, Miguel), following classic brainstorming rules — quantity over quality, no criticism during generation, and building on others' notes rather than replacing them. The dashed arrows on the board (e.g., linking "conversation starters" → "activity ideas" → "shared-interest matching") show ideas being clustered and extended in real time rather than generated in isolation.
3. **Cross-referencing back to Problem 1.** Since the app direction was Problem 1, ideas originating from other problems were kept only if they translated into a feature relevant to free-time coordination (e.g., Daniela's mental-health angle became a lightweight "mental health tips" note rather than a full wellness app).
4. **Convergent filtering.** The team then plotted every idea on a two-dimensional grid — **feasibility** (how realistic/easy it is to build with the team's current time and resources) on one axis, and **attractiveness/desirability** (how much it would delight users) on the other — and grouped the results into four buckets: **Rational Choice** (high feasibility), **Most Likely to Delight** (high desirability), **The Darling** (ideas the team personally liked, independent of validation), and **The Long Shot** (high potential value, low feasibility).
5. **Extracting cross-cutting principles.** A few notes didn't describe a discrete feature but a requirement that applies across the whole product (usability across semesters, retention/motivation, unified notifications, privacy controls). These were pulled out separately instead of being forced into one quadrant.
6. **Layering in smart features.** For the highest-desirability ideas, the team discussed where an AI/data-driven mechanism could reduce manual effort or increase match quality, directly targeting the root causes named in the interviews (static screenshots, one-by-one conflict discovery, generic reminders).

### Convergent Filtering — The Four Quadrants

#### 1. The Rational Choice (high feasibility)

| Idea | Traces back to |
|---|---|
| Add friends to a friend list | Juan Miguel — coordinates with ~3 regular friend groups (Insight #1) |
| Save favorite activities | Jose Cuartas — ideal gap involves a specific activity, e.g. the video game room (Insight #6) |
| Find clubs/activities of interest at the university | Jose Cuartas — Opportunity #1 (instant matching) extended to structured, recurring groups |
| Control what information is shared, and with whom | Emilia — wants shared context (program, mutual friends) before connecting, not a fully open profile (Opportunity #5) |
| Keep the matching system flexible / suggest a solo activity when no good match exists | Jose Cuartas — Opportunity #3; Emilia — Opportunity #9 |
| Show Decanatura activities inside the app (simple listing, no deep integration) | Supports the general goal of filling gaps with something structured, without requiring institutional API access |

#### 2. Most Likely to Delight (high desirability)

| Idea | Traces back to |
|---|---|
| **Open Table** — mark yourself as open to company, drop a pin, others just walk over (no request, no chat, no match) | Emilia — Opportunity #1/#2 (make overlapping free time visible without messaging); Jose Cuartas — Opportunity #4 (remove the pressure of taking the first step) |
| Match by shared interests, favorite activities, and available time | Jose Cuartas — Opportunity #2; Emilia — Opportunity #1 |
| Suggest activity ideas based on time and people available | Jose Cuartas — Opportunity #3; Emilia — Opportunity #7 |
| Conversation starters for new people | Jose Cuartas — Insight #5 (hesitates before approaching strangers, self-doubt about being good company) |
| Short, simple plans — "20 minutes" or "walk to your next class together" | Jose Cuartas — Insight #1 (currently walks with a friend for 10–15 minutes if he finds one) |
| Show open plans others can join, instead of only 1:1 matches | Emilia — Opportunity #10 (help later-semester students form low-pressure connections) |

#### 3. The Darling (team's personal favorites, not essential for v1)

| Idea | Traces back to |
|---|---|
| Secret Mission — a mini challenge during your gap | General engagement/retention goal, not tied to a single interview quote |
| Upload photos of the free time you spent with people you met, get reactions | Extension of Jose Cuartas' Opportunity #7 (soft check-in messages) into a shareable format |
| Mutual-friend introductions instead of direct matching | Jose Cuartas — Insight #7 (made a friend after an older student introduced them) |
| One-time-events news section, filtered to your registered free time | Extension of the Open Table / activity-suggestion ideas |
| Set goals with friends (e.g. meet at least once a week) | Juan Miguel — the coordination friction that led to a missed birthday plan; framed here as a proactive fix |
| Mental health tips for facing loneliness at university | Cross-problem link to Problem 3 (Daniela / Juan David), adapted lightly for this app rather than built as a full feature |

#### 4. The Long Shot (high value, harder to implement)

| Idea | Traces back to |
|---|---|
| Let students create their own activities or events | Extension beyond Emilia/Jose's data — a natural next step once basic matching works, but needs moderation |
| Connect the app with Decanatura's real system, Bookeau, or sports-center schedules | Institutional-integration idea that goes beyond simply listing activities (contrast with the lightweight version in Rational Choice) |

### Cross-Cutting Guiding Principles

A few ideas didn't fit a single quadrant because they describe requirements for the whole product rather than one feature:
- **Usable in both first and last semesters** — the app needs to work whether a student has an established friend group (like Juan Miguel) or almost none (like Jose Cuartas, a second-semester student new to Bogotá).
- **Centralized, organized notification system** — a direct response to the risk that Open Table, matches, and plan updates could otherwise flood a user with separate pings.
- **Easy enough to motivate continued use** — a retention constraint driving the choice of "Most Likely to Delight" features over purely technical ones.
- **Every student can share only what they want, with whom they want** — the privacy principle behind the "control what information is shared" feature above, made explicit as a design rule rather than a single toggle.

### Smart Features

For several of the "Most Likely to Delight" ideas, the team identified where a data-driven or AI-assisted mechanism would remove manual effort at exactly the point where the interviews showed the current process breaking down:

- **Smart matching engine.** Instead of a simple filter, matches are scored using a weighted combination of live schedule overlap, tagged shared interests, and mutual-connection proximity — directly replacing the manual "¿quién está libre?" messaging Juan Miguel described, and the one-by-one interest-checking Jose Cuartas and Emilia go through today.
- **Automatic conflict/overlap detection for group plans.** Rather than conflicts surfacing one reply at a time (which is what stretched Juan Miguel's birthday plan to four days), the system computes the best common time slot(s) across everyone's schedule up front and ranks them, so the group sees a short list instead of negotiating from zero.
- **Adaptive escalation timing.** Instead of a fixed reminder, the app can learn from response-time patterns when a group chat has effectively stalled and proactively surface the "call someone directly" shortcut at that moment — the same fallback the group already improvises on its own today.
- **Personalized conversation starters.** Rather than generic icebreakers, starters are generated from the two matched students' actual shared attributes (program, semester, mutual activities), addressing Jose Cuartas' specific hesitation — not knowing whether the other person would enjoy talking to him.
- **Context-aware solo-activity fallback.** When no match is found, the suggested individual activity accounts for gap length and time of day, echoing Emilia's point that whether she wants company or solitude depends heavily on how long the gap is and her mood, not just availability.
- **Relevance-ranked notification center.** All match, plan-update, and reminder notifications are consolidated and ranked by relevance rather than sent as separate pushes, addressing the "centralized and organized notifications" requirement above.

### Evidence

<img width="1530" height="784" alt="Brainstorm" src="https://github.com/user-attachments/assets/55758eba-4060-4cdd-82f2-a78a5efb8fe9" />


## 2. Problem Description and Decision Process

### 2.1 Problem Statements
_Describe the candidate problems identified, grounded in the situations, journey maps, and interviews from the previous deliverable._

1. **Problem A:** 
2. **Problem B:** 
3. **Problem C:** 

### 2.2 Decision / Convergence Process
_Explain the convergence technique used to select the final idea (e.g., dot voting, feasibility-viability-desirability matrix, weighted criteria matrix, affinity diagram). Show the evidence of the process (table, image, or diagram)._

| Criteria | Idea 1 | Idea 2 | Idea 3 |
|----------|--------|--------|--------|
| Feasibility |  |  |  |
| Desirability |  |  |  |
| Viability |  |  |  |
| **Total** |  |  |  |

### 2.3 Final Decision
_State clearly which problem/solution was selected and why, referencing the convergence results above._

---

## 3. Solution Description

_Provide a general, clear description of how the selected problem will be solved. Include:_
- Overview of the proposed solution
- Main features/functionalities
- How it addresses the identified problem
- Any relevant diagrams, mockups or flow sketches

---

## 4. Empathy Maps

_As a team of 6, at least **5 empathy maps** must be submitted, each corresponding to a different prospective user. Use the template provided by the course._

Empathy Map 1 – William – First semester student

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

Empathy Map 2 – Juan Miguel – Second-year Industrial Engineering student

<img width="794" height="446" alt="Captura de pantalla 2026-08-21 164710" src="https://github.com/user-attachments/assets/aa362273-eb28-4a42-9d2a-dd4422a1cd98" />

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

### Empathy Map 3 – Emilia – Fifth-semester Biology student

<img width="794" height="446" alt="Black and Blue Modern AI and Machine Learning Presentation" src="https://github.com/user-attachments/assets/ce4d339b-1f68-4444-8181-0904e86fc3e0" />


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
|---|---|---|
| 1 | What are their pains (fears, frustrations, anxieties)? | She feels awkward about messaging many people, finds it difficult to enter already established social groups, and can become bored or lonely during long gaps when she wanted company. |
| 2 | What are their gains (wants, needs, hopes, dreams)? | She wants an easy way to know who is free, have the option to find company, and connect with people who share some interests or university context. |
| 3 | What worries them most? | Not knowing whether someone she knows might actually be available and feeling as though she is desperately searching for company if she asks too many people. |
| 4 | What makes them feel successful/relieved? | Clearly knowing that another person is free and open to spending time together, as happened when she unexpectedly saw an available friend and they went for coffee. |

### Empathy Map 4 - [User Name / Role]
| Section | Description |
|---------|--------------|
| Says |  |
| Thinks |  |
| Does |  |
| Feels |  |
| Pains |  |
| Gains |  |

### Empathy Map 5 - [User Name / Role]
| Section | Description |
|---------|--------------|
| Says |  |
| Thinks |  |
| Does |  |
| Feels |  |
| Pains |  |
| Gains |  |

---

## 5. Personas

_As a team of 6, at least **3 personas** must be submitted. Use the template provided by the course._

<img width="750"  alt="Persona1 drawio (1)" src="https://github.com/user-attachments/assets/84a7cffc-07b5-40d9-88f7-860cc6272e50" />
<img width="750"  alt="MS3_Personas-Persona 2 - Design student drawio" src="https://github.com/user-attachments/assets/779ef73f-6e14-455a-ba35-bc32dc391c2c" />
<img width="750"  alt="MS3_Personas-Persona 1 - Juan Jose drawio" src="https://github.com/user-attachments/assets/3b4c9873-91af-4efa-95d2-361d601eb24c" />

