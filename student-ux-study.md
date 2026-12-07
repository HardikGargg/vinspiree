# Vinspire student UX study

**Product:** Vinspire prototype at [https://vinspire-topaz.vercel.app/login](https://vinspire-topaz.vercel.app/login)  
**Role tested:** Student  
**Account:** Arjun Sharma · `arjun.sharma@bitsom.edu` · BITS School of Management  
**Walkthrough date:** 1 September 2026  
**Purpose:** Define the student’s core jobs, then run moderated user testing to see whether people can complete them.

This document is the moderator-facing protocol. Pair it with the live app.

---

## 1. What this platform is

Vinspire is a **cohort learning-and-building product for business schools**, not a content library and not a generic LMS.

A student is enrolled by an institution. They take instructor-led courses (frameworks, cases, assessments) **and** run a live team venture through a gated build journey: problem statement → user research → prototype → public showcase. Moderators review work. Instructors own the course. Entity admins run the school. The student’s end-state is not “I finished the videos.” It is “my team shipped a defensible problem, evidence, and a showcase others can view.”

**Student motive (seeded scenario):** Arjun is Team Lead of **Team Catalyst**. The venture is **OnboardIQ** — a role-based onboarding layer for B2B SaaS. He is mid-course on Strategic Management, newly enrolled in Product Management Fundamentals, and mid-milestone on User Research (3 of 5 interviews done, due 4 Sep 2026). Moderator feedback is waiting on the problem statement (target user is too broad).

---

## 2. What a student can do

Observed from the live student IA after signing in as Arjun.

### Learn

| Destination | URL | What the student can do |
|---|---|---|
| My Courses (home) | `/student` | See where they left off; open active courses; jump to team and next milestone; dismiss enrollment notice |
| Course | `/student/courses/c-101` | Read overview, outcomes, modules/activities, materials; continue learning; see instructor, dates, assessment |
| Feedback | `/student/feedback` | Rate the **platform** (stars + 0–10 recommend + comment). Course/instructor feedback is locked until the course is complete |

**Strategic Management (MBA-501)** — 8 weeks, team + cohort, 18 activities, 5 outcomes, pass via **Final Strategy Roadmap Presentation** (75%, 3 criteria, **1 attempt**). Progress shown as 60% / 5 of 18 activities / 2 of 5 outcomes.

**Product Management Fundamentals (MBA-502)** — new enrollment, Module 2 Market Research, “Continue learning” from home.

### Build

| Destination | URL | What the student can do |
|---|---|---|
| My Team | `/student/team` | See roster and roles; invite; request a team switch; keep shared notes. If not on a team: form one, join with a code, or contact instructor. If a switch was denied: read moderator reason and appeal (3 appeals) |
| Workspace | `/student/workspace` | Write/edit the team problem statement (title, context, pain, target user, solution direction); resubmit after moderator enhancement feedback |
| Progress | `/student/progress` | Track 4 milestones; post an update; upload an artifact or attach an external link; download existing files |
| Showcase | `/student/showcase` | Edit the public story (OnboardIQ); attach artifacts; **Publish Showcase** (early publish allowed; incomplete milestones stay visible) |

**Build milestones**

1. Problem Statement Approved — due 22 Aug 2026 (late accepted but flagged)  
2. User Research & Discovery — due 4 Sep 2026 (in progress)  
3. Solution Design & Prototype — due 28 Aug 2026  
4. Final Showcase & Submission — due 14 Sep 2026  

### System

| Destination | URL | What the student can do |
|---|---|---|
| My Profile | `/student/profile` | View/edit bio, LinkedIn, learning goal |
| Settings | `/student/settings` | Display name (email locked — contact entity admin); dark mode; notification toggles; public profile / public showcase; password reset email; sign out all devices |

### Account (pre-student)

From `/login`: Google, institution email, OTP, forgot password, create account (admin approval). Prototype quick-sign-in includes Arjun as Student.

---

## 3. Core tasks (run these)

Eight tasks. They map to jobs, not to “find this button.” Run in order. After each task, ask SEQ: *“Overall, how difficult or easy was that?”* 1 = very difficult, 7 = very easy.

**Before the session:** hide or ignore orange **Prototype** chrome (Switch Persona, Multi-course / Empty / Alumni, Has team / No team / Switch denied). Testers will treat those as product if they stay visible.

**For T4 only:** set My Team to **No team** before the participant starts that task, then restore **Has team**.

### T1 — Resume where you left off

- **Goal:** Continue the Strategic Management course and identify the next thing to do.  
- **Start:** Logged in on `/student`.  
- **Script:** “You have a bit of time before class. Continue Strategic Management and tell me what you should do next.”  
- **Success:** Reaches course content and names an incomplete Competitive Analysis activity (or clearly states the next incomplete module).  
- **Fail:** Stays on Overview; cannot tell next vs done; thinks Continue Learning launched a lesson when it only opened the Content tab.  
- **Time:** 3–5 min.  
- **Watch for:** Continue Learning → Content tab; activity rows that do not open; home “Module 3 of 5” vs “5 of 18 activities.”

### T2 — Figure out how to pass

- **Goal:** Explain what “done” means for this course.  
- **Start:** Course page (`/student/courses/c-101`) or home.  
- **Script:** “What do you actually have to do to pass Strategic Management? How would you know you’re on track?”  
- **Success:** Mentions learning **outcomes** (evidence, not just watching), **2 of 5 achieved**, and the **final presentation** (75%, one attempt).  
- **Fail:** Only talks about percent complete or “finish the modules.”  
- **Time:** 4–6 min.  
- **Watch for:** 5/18 activities shown as 60%; Outcomes tab copy: “Course completion requires evidence against each outcome, not just content consumption.”

### T3 — Get the file the team needs

- **Goal:** Find and download the working canvas for competitive analysis.  
- **Start:** Course page.  
- **Script:** “Your team needs the Competitive Landscape Canvas for this week. Get that file.”  
- **Success:** Opens **Materials**, finds `Competitive Landscape Canvas.xlsx`, uses Download.  
- **Fail:** Searches Content, Workspace, or Progress instead and gives up.  
- **Time:** 2–4 min.

### T4 — Get onto a team

- **Goal:** Join or form a team when not already on one.  
- **Start:** `/student/team` in **No team** state.  
- **Script:** “You’re enrolled in Strategic Management but you’re not on a team yet. Get yourself onto a team however this product expects.”  
- **Success:** Uses **Form a new team**, **Join** with an invite code, or **Contact instructor** — and can explain when they’d pick each.  
- **Fail:** Goes to Workspace/Progress first; cannot find join vs form.  
- **Time:** 4–6 min.  
- **Do not** actually send invites in a shared prototype if others are testing.

### T5 — Act on moderator feedback

- **Goal:** Address the moderator note and resubmit the problem.  
- **Start:** `/student` or `/student/workspace`.  
- **Script:** “Your moderator commented on the problem statement. Fix what they asked for and send it back.”  
- **Success:** Opens Workspace, finds the target-user comment, edits (or starts **Revise Statement**), clicks **Resubmit for Review**.  
- **Fail:** Edits Team Notes instead; publishes Showcase; cannot find the feedback.  
- **Time:** 5–8 min.  
- **Moderator note in product:** target user “operations managers” is too broad; narrow to an industry vertical.

### T6 — Log progress for the current milestone

- **Goal:** Post an update on User Research & Discovery and attach evidence.  
- **Start:** `/student/progress`.  
- **Script:** “You just finished a fourth user interview. Log that for the current milestone and attach notes or a link.”  
- **Success:** Selects **User Research & Discovery**, types an update, posts it, and attaches a file **or** an external link.  
- **Fail:** Posts to the wrong milestone; cannot find upload; blocked by 100 KB limit with no recovery.  
- **Time:** 5–8 min.  
- **Watch for:** 100 KB max; late-submission flags; milestone dates out of order (Solution Design due 28 Aug listed after User Research due 4 Sep).

### T7 — Publish proof of work

- **Goal:** Make the team’s work visible as a showcase, or correctly explain the risk of publishing early.  
- **Start:** `/student/showcase`.  
- **Script:** “Someone from industry will look at your work on Friday. Publish your showcase — or tell me what they would see if you published now.”  
- **Success:** Finds **Publish Showcase**, notices **Draft**, and states that incomplete milestones would still be visible. Optional: Edit title/description or Attach Artifact.  
- **Fail:** Thinks Progress artifacts are already public; cannot find Showcase.  
- **Time:** 3–5 min.  
- **Prefer not** to click Publish on a shared prototype if later testers need Draft. Ask them to stop at the confirmation and talk through it.

### T8 — Tell Vinspire what to improve

- **Goal:** Submit platform feedback.  
- **Start:** `/student`.  
- **Script:** “Vinspire’s team wants your honest take on the product. Leave platform feedback.”  
- **Success:** Opens Feedback, sets overall stars, sets recommend score, writes a comment, **Submit Platform Feedback** enables and they submit (or clearly reach a ready-to-submit state).  
- **Fail:** Stuck on locked **Course & Instructor Feedback**; cannot find Feedback under Learn.  
- **Time:** 2–3 min.

---

## 4. Secondary tasks (if time)

Use only after T1–T8, or if a core task finishes very early.

1. Edit profile bio / learning goal.  
2. Turn off deadline emails in Settings.  
3. Explain a denied team switch and whether they would appeal (use **Switch denied** prototype state).  
4. Sign in from scratch with institution email (OTP is shown in-product as `123456`).  
5. Find the final presentation rubric (`Strategy Presentation Rubric.pdf` in Materials).

---

## 5. Hypotheses to confirm or kill

These are the UX issues the tasks are built to surface. Do not brief testers on them.

1. **Resume is broken at the last mile.** Continue Learning does not open an activity; Content rows may not be clickable. Students cannot actually *do* the next lesson.  
2. **Progress has three different truths.** Home module bar, 60% ring, 5/18 activities, 2/5 outcomes, and four team milestones compete. Students cannot say if they are on track.  
3. **Learn vs Build split is unclear.** Testers look for team work inside the course, or for course files inside Progress.  
4. **Feedback is two products on one page.** Course eval is gated; platform NPS is not. Label “Feedback” under Learn is easy to misread.  
5. **Build loop is long.** Problem lives in Workspace, evidence in Progress, story in Showcase. Testers may not know where to *act* on moderator comments.  
6. **Upload policy fights the job.** 100 KB is too small for interview notes or slides; the external-link escape hatch may be missed.  
7. **Team empty state is the real first-week job.** Form / join code / contact instructor may be the highest-stakes path for new students.  
8. **Showcase publish is high-risk.** Early publish is allowed while work is incomplete. Testers may not notice the warning.

---

## 6. Method

| Item | Recommendation |
|---|---|
| Format | Moderated, in-person or remote share-screen, think-aloud |
| Length | 45–60 minutes (intro 5, tasks 35–45, debrief 10) |
| n | 6–8 students (MBA / PGDM or similar). Stop adding people when the same 3 failures repeat |
| Device | Laptop first (this prototype is sidebar-heavy). Optional 1–2 phone sessions for Settings / Feedback only |
| Account | Prototype button **Arjun Sharma / Student**. Do not use Switch Persona during the session |
| Recording | Screen + audio with consent. Capture SEQ and quotes, not just pass/fail |

**Opening script (after consent):**  
“This is a prototype of a student platform your school might use. There is no right answer. I’m testing the product, not you. Think out loud. If you get stuck, that’s useful. I won’t jump in unless you’re fully blocked.”

**Closing prompts:**  
- What did you think this product was *for*?  
- If you had to check this twice a week, what would you open first?  
- What felt like schoolwork vs what felt like building a real project?  
- What would you be afraid of getting wrong (team switch, publish, final presentation)?

---

## 7. Scoring sheet (copy per participant)

Participant: ____________  Date: ____________  Device: ____________

| Task | Result (P / S / F) | Time | Hints | SEQ 1–7 | Notes / quotes |
|---|---|---|---|---|---|
| T1 Resume learning | | | | | |
| T2 How to pass | | | | | |
| T3 Get the canvas | | | | | |
| T4 Get onto a team | | | | | |
| T5 Act on moderator notes | | | | | |
| T6 Log progress | | | | | |
| T7 Publish showcase | | | | | |
| T8 Platform feedback | | | | | |

**Result codes:** P = pass unaided · S = struggle (hint or long detour) · F = fail / wrong outcome  

**After all tasks:** one sentence on what they believe Vinspire is.

---

## 8. Analysis plan (after 6+ sessions)

1. Task completion rates (P / S / F). Any core task under ~70% pass is a product issue, not a training issue.  
2. SEQ averages. Tasks with SEQ ≤ 4 need redesign even if people eventually succeed.  
3. First-click analysis on T1, T4, T5, T8 (home vs sidebar vs in-page CTA).  
4. Mental model: do they describe Vinspire as “courses,” “a team project tool,” or both?  
5. Severity: blockers (cannot complete T1/T5/T6) vs confusion (labels) vs trust (publish, 1-attempt exam, 100 KB).

---

## 9. Prototype caveats for the research team

- Seeded demo data, not a live BITSOM class.  
- Designer toggles on home: Multi-course / Empty / Alumni. On team: Has team / No team / Switch denied.  
- Second course (`/student/courses/c-102`) was not fully walked after a browser drop; home card is enough to know it exists as a second Continue Learning path.  
- Do not score testers for discovering prototype chrome.  
- Avoid Invite Member / Publish / Sign out all on a shared environment if other sessions need the default Draft + Has team state.
