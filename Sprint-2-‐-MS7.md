# MS7

## 1. Value Proposition

### 1.1 Value Proposition Statement
*[Restate Gap's core value proposition, consistent with the Problem/Solution Statement already defined in prior deliverables.]*

### 1.2 How Smart Features Generate Value
*[Explain the mechanism: which smart feature(s), what user need they address, why that creates value.]*

### 1.3 How CAS Features Generate Value
*[Same structure: which CAS feature(s), what they solve, why that creates value.]*

## 2. UI/UX Design

### 2.1 Color Palette & Rationale

#### Proposed palette

![Gap Finder colour palette](images/fig1-palette.png)

Figure 1. Gap Finder colour palette and assigned roles.

| Role | Hex | Assigned meaning | Where it appears |
|---|---|---|---|
| Base / background | `#F6F7F8` | Canvas, deliberately meaningless | Screen background behind all content |
| Contrast | `#011627` | Structure, and committed time | Top app bar, bottom navigation, screen headings, body text, class markers |
| Accent 1 | `#FF3366` | Opportunity that expires: free time and the act of matching | GAP blocks, Match FAB, primary buttons (Get Started, Create Account), active tab indicator, You are here |
| Accent 2 | `#2EC4B6` | People: profile, friends, and buildings where people are | Profile and Friends surfaces, user status, buildings with active Open Tables |
| Accent 3 | `#20A4F3` | Availability: the Open Tables layer | Open Tables pins, counters and badges, Create button |
| Neutrals | `#FFFFFF` / `#000000` | No meaning by design | Card surfaces, reversed text on dark or accent fills |

### 2.2 Typography
*[Fonts chosen + rationale (readability, tone, platform conventions).]*

### 2.3 Iconography
*[Icon style + rationale.]*

### 2.4 Images & Illustrations
*[Visual style + rationale.]*

### 2.5 UI Prototype — Mockups
*[Total views required: 2 × (number of team members). Organize by member below.]*

---

#### Miguel — [screen/flow] (2 views)

Description:

Key elements:

---

#### Joel — [screen/flow] (2 views)

Description:

Key elements:

---

#### Sofía Morato 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e3d3abd1-99d1-4d3c-8084-c3c452f0e6e9" />

Description:

Key elements:

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/2213da6a-7000-48f1-9986-8f0c06e15040" />

Description:

Key elements:

---

#### Daniela — [screen/flow] (2 views)

Description:

Key elements:

---

#### Sofía Arias — [screen/flow] (2 views)

Description: The profile view summarizes the user's indentity within Gap and serves as the hub for account settings. It shows how the users appears to others(name, program, semester, and interests) and gives access to  the settings that power matching, such as interests, activity preferences, and location permissions, it also provides the logout option.
Key elements:

	•	Profile card: Avatar, username, academic program, semester, and interest tags (e.g., Gaming), highlighted with the profile accent color (#2EC4B6).
	•	Account → Edit Interests: Lets users update the interests used to match them with other students.
	•	Preferences → Activity Preferences: Lets users set the kinds of activities they want to be suggested.
	•	Setup → Location Permissions: Manages location access, needed to find nearby students and Open Tables.
	•	Log out button: Destructive action styled in a soft red.
	•	Bottom navigation bar: Access to Schedule, Friends, Match (central button), Open Tables, and Profile (active tab).

<img width="576" height="1280" alt="PHOTO-2026-09-18-20-23-31" src="https://github.com/user-attachments/assets/8a0eb4a2-40aa-4545-9e13-2c046f4b839d" />

---


Description:This view shows the full details of an Open Table, an activity that another student has posted and that anyone nearby can join during their free time. It gives users everything they need to decide whether to join: who created the table, what the activity is, where it happens, how much time is left, and who is already participating. The goal is to lower the barrier to approaching others by making the invitation explicit and public before the user commits.

	•	Creator card: Avatar and username of the student who opened the table, so users know who is hosting.
	•	Activity info: Activity name, icon, expected duration, and effort level (e.g., Recipe Exchange · 30 min · normal effort).
	•	Logistics: Two side-by-side cards showing the location (campus building) and a countdown of how long the table stays open.
	•	Proposal: Free-text description written by the creator explaining what the activity is about.
	•	Participants list: Number and list of students who have already joined.
	•	Join Table button: Primary call to action in the Open Tables accent color (#20A4F3), fixed at the bottom of the screen.
	•	Back navigation: Header with a back arrow to return to the Open Tables list.



<img width="576" height="1280" alt="PHOTO-2026-09-18-20-28-41" src="https://github.com/user-attachments/assets/51b44a39-df2a-4ba8-a82c-a6ddb2097d85" />



---

#### Nicolás — Create Account / Profile Setup

## Create account

<img width="576" height="1280" alt="36c0fa28-16c8-425a-8568-2583d8fef861" src="https://github.com/user-attachments/assets/8d7a7561-46d0-48dc-9df5-1ebe7665fe86" />


Description: This view provide the users upload their information to create their account to access the app

Key elements:
- Blank space for name, email, semester password
- Selector to academic program and preference
- Create account button

## Profile setup

<img width="576" height="1280" alt="b7ed5425-c2c5-4da4-ade6-cb4ad6a513cc" src="https://github.com/user-attachments/assets/253b1a4a-2e2a-4767-8937-3fa96a09afeb" />


Description: Screen after de account creation to adapt preferences to the user

Key elements: Multiple selectors that allow find the preferences of interest for the user

## Daniela Martinez - Schedule View/ Schedule Setup

## Schedule view

Description: This view displays the user's daily academic schedule and visually highlights the available free time periods, or "gaps," between their classes[cite: 1].

Key elements:
- Cards displaying scheduled classes with their respective titles and time slots[cite: 1].
- A prominently highlighted "GAP" block indicating free time, featuring a "Tap" button for interaction[cite: 1].
- A bottom navigation bar with menu options for Schedule, Friends, Match (central button), Open Tables, and Profile[cite: 1].


<img width="576" height="1280" alt="WhatsApp Image 2026-09-18 at 7 55 04 PM" src="https://github.com/user-attachments/assets/7b07784c-6ddb-4524-a308-152c9307dfb5" />

## Schedule setup

Description: This screen allows users to choose their preferred method for inputting their classes to build their schedule within the application[cite: 2].

Key elements:
- A top header with a back navigation arrow and the app name "GAP FINDER"[cite: 2].
- A "Connect Google Calendar" button to automatically import classes from a personal calendar[cite: 2].
- An "Add Schedule Manually" button allowing users to enter their classes one by one[cite: 2].


<img width="576" height="1280" alt="WhatsApp Image 2026-09-18 at 7 55 03 PM" src="https://github.com/user-attachments/assets/5c38bc76-11db-4962-bc4f-5730dd5b6a97" />
---


### 2.6 Navigational Patterns
*[Nav structure — tabs, stack, drawer, etc. — and why it fits Gap's user flows.]*