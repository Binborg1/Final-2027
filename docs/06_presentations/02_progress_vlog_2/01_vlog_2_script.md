# Vlog 2: script and shot list

**Funza Teacher Studio · ENSE 400 · v0.1 · 1 December 2026**

**Length:** about 17 minutes (the limit is 20). **Speakers:** Aubin and Chop, both on camera. **Period covered:** Vlog 1 (15 October) to today.

**Video:** *link to come (unlisted YouTube)*

Lines marked ⚑ depend on things the repo can't confirm: work done after the 24 November demo, the status colour, and who does what next. Check them before you record (the list is at the end).

---

## How to film it

The quickest way to have both of you on screen the whole time, as the brief asks:

1. Start a Teams or Zoom meeting with both cameras on, and press **Record**. If you're in the same room, sit side by side in front of one laptop.
2. Share the screen: the [Vlog 2 deck](https://claude.ai/artifact/NVi2pAx6cmAPyjfgfc4JZn) (24 slides, in Present mode; each slide's speaker notes hold its lines from this script) or its PDF, [`02_vlog_2_slides.pdf`](02_vlog_2_slides.pdf), then <https://funza-rose.vercel.app> for the demo. For the camera parts, stop sharing or leave the slide up.
3. Record one part at a time. If you trip over a line, pause and say the whole sentence again. Trim afterwards in Clipchamp.
4. Export at 1080p and check that it's under 20 minutes.

If you'd rather film it the Vlog 1 way (phone camera, OBS and Clipchamp), that guide is Part A of the [Vlog 1 script](../../archive/01_ai_learning_environment/06_progress_vlog_1/01_vlog_1_script.md).

## Running order

| Part | Brief section | Time | On screen | Speaker |
|---|---|---|---|---|
| 1 | Team member (re)introductions | 1:00 | Slides 1–2, or camera | Both |
| 2 | Brief project blurb | 0:45 | Slide 3 | Chop |
| 3 | Project activity, 15 October to today | 5:30 | Slides 4–15 | Both |
| 4 | Project demo: the research, then the app | 4:00 | Slides 16–17, then the app and a phone | Aubin drives, Chop narrates |
| 5 | Status description | 1:00 | Slide 18 | Chop, then Aubin |
| 6 | Next up | 1:30 | Slides 19–20 | Both |
| 7 | Retrospective and team reflection | 3:00 | Slides 21–23 | Both |
| 8 | Close | 0:15 | Slide 24 | Both |
| | **Total** | **about 17:00** | | |

Slide numbers are from the [Vlog 2 deck](https://claude.ai/artifact/NVi2pAx6cmAPyjfgfc4JZn).

---

## Part 1: Who we are (1:00)

**CAMERA: both of you.** Name captions.

**AUBIN:** Hi, I'm Aubin Chriss Izere.

**CHOP:** And I'm Chop Kur. We're Software Systems Engineering students at the University of Regina, and this is our second vlog for our ENSE 400 capstone with Dr. Tim Maciag.

**AUBIN:** Our project has a new name since Vlog 1: it's now Funza Teacher Studio. We're still a team of two, and we still share the project management. We plan together, and every change one of us makes is reviewed by the other before it goes in.

**AUBIN:** What changed is how we split the work. I led the build: the database, sign-in, Live mode, templates and the Library. I also wrote the requirements and architecture. ⚑

**CHOP:** I led research and presentations: the usability test in October, the research behind our problem, the work-in-progress demo, and reaching out to teachers. I also built the prototypes we tried along the way. ⚑ In the winter we're changing that split, and we'll explain why in the retrospective.

## Part 2: The project (0:45)

**SCREEN: slide 3. Chop.**

**CHOP:** Funza Teacher Studio is a web app for Saskatchewan Grade 10 to 12 teachers, with two modes. Prepare is for before class. Courses start from the Saskatchewan curriculum, and Funza drafts notes, quizzes, tests and exams, in the teacher's own format. Live is for class. The teacher runs a quick quiz, and students answer on their own phones, with no account and no app.

**CHOP:** What's new is doing both in one place, starting from the provincial curriculum, with one rule: Funza drafts, and the teacher approves. Nothing reaches students until the teacher has checked it. And we keep student data to a minimum: a name, stored in Canada and deleted after 30 days.

## Part 3: What we did, 15 October to today (5:30)

### 3.1 How we got here (0:50)

**SCREEN: slide 4. Chop.**

**CHOP:** At Vlog 1, on October 15, we were building the AI Learning Environment, a study app for university students. On October 20 we ran a usability test of our Funza student tutor prototype with our classmates.

**CHOP:** Then we hit a wall. Both student products depended on students uploading their lecture notes and slides to an AI, and many courses, ours included, treat that as an academic integrity and copyright breach. On November 3, Dr. Maciag rated us red, because our problem and our users weren't clear. We tried a version for professors, then one for Saskatchewan high schools, and on November 19 we settled on teachers. We locked the plan on November 21, built it in four days, and showed it at the work-in-progress demo on November 24.

### 3.2 What each of us did (1:40)

**SCREEN: slide 5, or camera. Each person on their own lines.**

**AUBIN:** My part. In October I finished Vlog 1 and our pitch slides. In November I wrote the Teacher Studio plan: the user flows, the requirements and architecture, and the build order, with a "done when" check for every step. Then I built it: the database, with row-level security on all 19 tables; the Saskatchewan curriculum data; sign-in with Google or email; courses, the question bank and Google Classroom publishing; and Live mode, from the students' phones to the projector. On the 24th I added teachers' own templates and the Library, and wrote the demo script. I also reorganized our repo and started the document tracker, which lists every document we owe and where it stands.

**CHOP:** My part. In October I prepared the materials for our usability test and ran it on October 20, and I set up the naming for our documents. In early November I updated our questionnaire, then built a version for professors, and a feature that answers from a course's own files. Both fed into the teacher version. ⚑ For the demo I built the deck with Aubin and presented most of it. ⚑ After Dr. Maciag's feedback, I replaced our assumptions with published research on teacher workload. I also wrote the plan for letting teachers modify the material they already have, which came out of the bazaar, and I emailed Dr. Alec Couros in the Faculty of Education to help us reach teachers for interviews. ⚑

### 3.3 Stakeholders (0:30)

**SCREEN: slide 6. Aubin.**

**AUBIN:** Our key stakeholders. We manage three groups closely: Grade 10 to 12 teachers, who are our users and the only people with accounts; Dr. Maciag; and the two of us, as co-founders. We keep school divisions satisfied, because their IT and privacy staff decide whether a tool can hold student data, and the same goes for the Ministry of Education, whose curriculum we build on. We keep students and department heads informed, and we monitor parents, who care how student data is handled.

### 3.4 Problems, needs and business goals (0:50)

**SCREEN: slides 7, 8 and 9. Chop.**

**CHOP:** The problem: teachers plan and mark on their own time. In a survey of Prairie Spirit School Division, here in Saskatchewan, educators reported 23 hours of work a week outside the school day: seven of them planning and almost five marking. Across Canada, a 2024 survey by the Canadian Teachers' Federation found that nearly 80 percent of teachers struggle to cope, and 65 percent want more preparation time.

**CHOP:** So teachers need material that matches the outcomes they teach, a quick check during class, the final say on what students see, and privacy a school division can accept. For schools, the pain is risk. A 2024 breach at a software vendor exposed more than 28,000 student records in one Saskatchewan division, so divisions want as little data as possible, kept as briefly as possible.

**CHOP:** Our business goals for Release 1: a teacher goes from signing in to the first live question in under 10 minutes, 30 students join in under a minute, no answers are lost with 40 phones, and we stay within our 150-dollar budget. The bigger goal is a pilot with teachers in March and April.

### 3.5 Value proposition, competitors and strategy (0:50)

**SCREEN: slides 10 and 11. Aubin.**

**AUBIN:** Our value proposition: from a Saskatchewan curriculum outcome to a checked quiz on students' phones, in one place, and nothing reaches students until the teacher approves it. We imported 135 Grade 10 to 12 curricula from the Ministry's website, and the 100 that publish outcomes give us 3,219 of them. Every draft is checked for structure, answers and curriculum coverage before the teacher sees it.

**AUBIN:** Competitors do parts of this well. Kahoot and Socrative are strong at live quizzes, but we found no Saskatchewan alignment, and Socrative's preparation stops at quiz questions. Quizlet is built for students studying flashcards. ChatGPT and Gemini are flexible, but they're a chat with one person, and the teacher has to supply the outcomes. Our strategy is focus: one province and one grade band, done deeply. It's free for teachers first, and departments and divisions pay later.

### 3.6 Requirements and scope (0:30)

**SCREEN: slide 12. Aubin.**

**AUBIN:** Our requirements fall into four groups: accounts and courses, Prepare, Live, and guardrails, such as the checks on every draft and a daily AI allowance for each teacher. Behind them are quality targets: under a second for an update to reach every phone, 40 students in a session, the database in Canada, and no student names sent to the AI. Out of scope: student accounts, sending marks to a gradebook, app-store apps, parent access and payments.

### 3.7 Milestones: Gantt, story map and Kanban (1:00)

**SCREEN: slides 13, 14 and 15. Chop.**

**CHOP:** Our Gantt chart shows the whole project: the earlier products in September and October, the move to teachers in November, Release 1 now, and Release 2 with a teacher pilot, tentatively by April 9. The bottom chart is the Release 1 sprint. Courses and Live mode were planned for November 24 to 28, and both were built by the 23rd.

**CHOP:** Our user story map follows the teacher from left to right: signing in, building courses, making, reviewing and publishing, and running live, and then what the student does: join and answer. Green cards are built and pass our automated tests. Teachers' own templates and the Library were planned for Release 2, and we built them early.

**CHOP:** And this is our Kanban board as of the demo. Done: the database, the curriculum data, sign-in, Make and Review, courses and Classroom, Live mode, and templates and the Library, all online. Still left for Release 1: the course page, a separate production database, and testing Live on real phones. ⚑ One honest note: these three charts are in our slides. Our GitHub board was cleared when we changed products, and refilling it is on our list.

## Part 4: Demo (4:00)

### 4.1 The research behind it (0:40)

**SCREEN: slide 16, or [`docs/01_research/06_problem_evidence.md`](../../01_research/06_problem_evidence.md) on GitHub. Chop.**

**CHOP:** First, the research. At the bazaar, Dr. Maciag told us that "our assumption" isn't good enough, so we went to the research. This document lists each source, what it found, and its limits. Teacher workload is well supported, by the Saskatchewan and Canadian surveys. The idea that teachers adapt materials more than they start from scratch is supported by a U.S. survey: 45 percent combine materials, and a quarter mostly use their own. That matches what teachers told us at the bazaar: they want to modify what they already have, not generate the same course again. What's still missing is interviews with Saskatchewan high school teachers, and that's our next research step.

### 4.2 The app (3:20)

**SCREEN: slide 17, then the app. Aubin drives, Chop narrates.** The clicks, the files and what to do if something fails are in the [demo script](../01_work_in_progress_demo/02_demo_script.md#the-demo-slide-14). When a phone joins, hold it up to the camera so viewers see the student's side.

| # | Do | Chop says |
|---|---|---|
| 1 | **Add a course**: Science 10. Open it and point at the chapters | "A teacher picks the course they teach. The chapters come straight from the Saskatchewan curriculum." |
| 2 | **Make**: Quiz, chapter **Force and Motion in Our World**. **Format → Template → New template**, drop in **Quiz 4 Chemical Reactions.pdf**, **Read the format**, **Save template** | "Teachers already have their own quiz format. They upload an old quiz once, and Funza learns its layout: the parts, the question types and the marks." |
| 3 | **Make draft** | "Funza writes a new quiz on Force and Motion in the teacher's own format." |
| 4 | In Review, open the calculation. **I've checked this** on both questions, then **Approve version 1** | "Every question shows its answer and the curriculum outcome it covers. Nothing is approved until the teacher has checked every part, and the approved questions go into the chapter's question bank." |
| 5 | **Live → Go live**: Science 10, chapter **Climate and Ecosystem Dynamics**. **Suggest 8 questions**, keep 2, switch off **Student number**, **Open the lobby**, **Open projector view**. Join on two phones with made-up names | "In class, the teacher picks a topic and Funza suggests questions. Students join on their phones: no account and no app." |
| 6 | **Start answering**, answer on the phones, **End early**, **Reveal**, **See results** | "Multiple choice and true or false are marked by code. Each phone sees its own result, the projector shows the class, and the teacher sees which questions were missed most." |

**AUBIN:** That's Release 1 as it stands: Prepare and Live, working end to end, online at funza-rose.vercel.app.

## Part 5: Status (1:00)

**SCREEN: slide 18, or camera. Chop, then Aubin.**

**CHOP:** Our status is yellow: slightly off track. ⚑

**CHOP:** There are three reasons. First, Release 1 isn't quite finished. The course page, the separate production database and the 40-phone test of Live mode are still open. ⚑ Second, our research is behind our build. We haven't interviewed a teacher yet, and this course is clear that you are not the user. Third, our planning documents, like the charter, the story map and the Gantt chart, exist on slides but not yet as documents in our repo, and our GitHub board needs refilling.

**AUBIN:** Here's how we get back to green. We finish those Release 1 items by December 7, run our first teacher interviews in December and January, and write the planning documents and refill the board before the winter term starts. ⚑ The app itself is ahead of plan, so what's left is mostly research and documents, not code.

## Part 6: Next up (1:30)

**SCREEN: slide 19, then slide 20 for each person's own lines.**

**AUBIN:** Our plan for the next several weeks. This week, until the fall term ends on December 7, we finish Release 1. Over the break, we interview teachers and write our planning documents. In January, we plan Release 2 from what teachers tell us, starting with letting teachers bring in and modify the material they already have, and keeping a history of past live sessions. In March and April we run a pilot with teachers, and Release 2 is due April 9.

**AUBIN:** By our next meeting, I'll set up the production database and its email sender, run the 40-phone test of Live mode, and finish the security and device tests. Then I'll build the Live history we planned on November 24. ⚑

**CHOP:** By our next meeting, I'll build the course page, so that I know the code as well as Aubin does. I'll run at least three teacher interviews, and write our competitor, user and business model analyses, the project charter, the story map and the Gantt chart into the repo. I'll also refill our GitHub board from our work breakdown, and write up our fall retrospective. ⚑

## Part 7: Retrospective and team reflection (3:00)

**SCREEN: slides 21, 22 and 23, or camera. Both of you.**

**AUBIN:** Do we feel on track? Yellow, like we said. The app is ahead of where we planned, research and documents are behind, and we know what to do about both.

**CHOP:** What we feel really good about is the decision to move to teachers. It cost us documents we'd already written, but building something our own users couldn't safely use would have been worse.

**AUBIN:** And the build. Once the plan was locked on November 21, we went from an empty database to Prepare and Live working end to end, online, in four days, with 274 automated tests passing. Planning first paid off: every step had a written "done when" check before we wrote any code.

**CHOP:** We also turned feedback around fast. Dr. Maciag's comment about assumptions came on the 24th, and the research was in our deck the same day.

**CHOP:** What could be better? We changed direction several times in ten weeks: a study app, a student tutor, a version for professors, and finally teachers. We should have checked the academic integrity risk at the idea stage, before we wrote a full plan around it.

**AUBIN:** We also built before we talked to users. We have research, but no teacher interviews yet. And our documents fell behind our code: the charter, story map and Gantt chart are on slides, not in the repo, and our board was empty for most of the build.

**CHOP:** And our work came in bursts close to deadlines, split by person, so each of us knows one half of the project much better than the other.

**AUBIN:** In ENSE 477 we'll keep doing what worked: planning before we build, reviewing each other's work before it's merged, running our automated tests, and acting on feedback quickly.

**CHOP:** And we'll change four things. One: no Release 2 feature gets built until we've asked teachers about it. Two: a weekly rhythm. Every week we update the board and write a short status report, and documents change in the same pull request as the code. Three: the product stays locked. Any change goes through a change request, not a new direction. Four: we each work in both halves, code and research, so either of us can demo and explain the whole project.

**AUBIN:** The barriers we see right now: we don't have teacher contacts yet. We need a room with 30 to 40 phones to really test Live mode. School divisions have to approve any tool that holds student data, and some school networks block sites they don't know. And we're both carrying full course loads.

**CHOP:** Where we'd like help: introductions to Saskatchewan high school teachers. Thank you for pointing us to Dr. Couros; we've emailed him. ⚑ We'd also like a class to volunteer for a 40-phone test of Live mode in January, and advice on whether a pilot with teachers and their students needs research ethics approval.

**AUBIN:** And our questions: when the ENSE 477 dates will be published, so we can set our Release 2 schedule, and how the ENSE 400 documents we wrote for our earlier products count, now that we're writing Teacher Studio versions.

## Part 8: Close (0:15)

**SCREEN: slide 24, or camera. Both of you.** Caption: `github.com/Binborg1/Final-2027`

**CHOP:** All our documents and code are on GitHub. The link is in the description.

**AUBIN:** Funza is online at funza-rose.vercel.app. See you in ENSE 477. Thanks for watching.

---

## Before you record

- [ ] **Status colour (Part 5, start of Part 7).** The script says yellow. Agree on it together, or change both parts.
- [ ] **Work since 24 November (Parts 3.7, 5 and 6).** The repo has no commits after the demo. If the course page, the production database or the 40-phone test is done, move it from "left" to "done".
- [ ] **Your own lines (Parts 1 and 3.2).** Each of you reads your own contributions and fixes anything that isn't right. The brief wants each person to speak about their own work.
- [ ] **Next up (Part 6).** The split is a proposal. Agree who does what, and when your next meeting is.
- [ ] **Dr. Couros (Parts 3.2 and 7).** Say whether he has replied, and whether any interviews are booked.
- [ ] **Demo (Part 4).** Do "Before the demo" in the [demo script](../01_work_in_progress_demo/02_demo_script.md#before-the-demo): a fresh account, **Quiz 4 Chemical Reactions.pdf** on the desktop, and two phones. Use made-up names, because the site uses the development database. Check that the demo account still has AI allowance left. Don't open `app/.env.local` on screen.

## After recording

1. Export at 1080p and check it's under 20 minutes.
2. Upload it to YouTube as unlisted: "Funza Teacher Studio — ENSE 400 Vlog 2 (Izere, Kur)". Description: one line about the project, plus `https://github.com/Binborg1/Final-2027`.
3. Put the link at the top of this file, and post it where UR Courses asks for it.
4. Set 6.2 to Done in the [document tracker](../../document_tracker.md).
