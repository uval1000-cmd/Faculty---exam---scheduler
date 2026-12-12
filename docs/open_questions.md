# Open questions

## Year 1, semester A
- [ ] Software engineering: exam dates for Infinitesimal Calculus 1 (88132) and Intro to Computer Science (89110). They are set by the Math and CS departments and are not on the engineering schedule. Check them together with year 1, semester B.
- [ ] Moed B schedule for year 1.

- [ ] Are there high-school students in year 1 (grade 11) in the two programmes? If so, their semester 1 courses are Mechanics (86115), Linear Algebra 2 (88113) and Infinitesimal Calculus 1 (88132), all from the physics and math departments.

## Year 2, semester A
- [ ] Materials: Applied Mathematics (83581) and Tools for Numerical Analysis (83214) are both on 24.1 in moed A. A real overlap, or a wrong date?
- [ ] Electrical, biomedical track: exam dates for Biology for Engineers (83201). The track syllabus confirms it is in semester 3.
- [ ] Software engineering: moed B dates for 83531 and for the CS department courses (89200, 89213, 89220, 893210).
- [ ] High-school programmes: moed A dates for Infinitesimal Calculus 3 (88230) and Mathematics for Physicists 3 (86207).

## Year 2, semester B
- [ ] The committee submitted change requests (no answer yet). Update the dates that get approved.
- [ ] Intro to Machine Learning (83622): moed A 15.7 comes from the committee's request, not yet approved. Moed B date is missing.
- [ ] Software engineering: does year 2 sit Digital Computer Architecture (83301)? It is in the curriculum but not on the track's exam list. Also the dates of Computability and Complexity (892226, CS department).
- [ ] High-school programmes: the date of Data Structures and Algorithms 1 (83119), which is the year 1 course and comes with year 1, semester B. The year 3 draft puts moed A on 25.7, the same day as Signals and Systems (83245).
- [ ] Electrical, biomedical track: exam dates for Quantitative Physiology (83661).

## Known overlaps
- Year 2, semester A, moed B, 25.2: Computer and Data engineering have Object-Oriented Programming (83223) and Intro to Probability (83501) on the same day. The committee asked to move OOP to 21.2, and the request was not approved.

## Design questions
- Final project submissions (the data engineering project 83552, the software workshop 83533) have no exam, but they have a final deadline that matters to each track. How should they be modelled? One option: a `kind` column in `exams.csv` (exam / submission), so the same checks cover deadlines too.
- Presentation: with full course lists per group, the output has to stay easy to read, for example grouped by `parent_track`.
- Back-to-back exam days were the committee's real concern in semester B (23–24.8 in five groups, 9.8–10.8 in materials), and the same-day rule does not catch them. Proposal: a second rule that warns, without failing, when a group has exams on consecutive days.

## Decisions

### General
- Exam times are not tracked. The rule is: no group has two exams on the same day.
- Markings on source schedules (colours, asterisks) are ignored. Who takes an exam comes from the curricula.
- The system models groups by their standard programme, not individual students. Personal exceptions (summer courses, a late Physics 1, personal electives) are out of scope.
- Only final exams are tracked. Mid-semester quizzes are not.
- Exams on Friday are possible (mostly in small courses), so a Friday date is not an error.
- The 2026-27 curricula on the faculty site match the year 2 cohort (checked against the probability course and the semester B schedule).
- Every group lists all of its courses explicitly. `parent_track` only says which programme a group belongs to, for grouping in reports; nothing is inherited. (The first rule, "a sub-track takes all of its parent's courses", was wrong for both real sub-tracks.)
- A sub-track is its own group only in the semesters where its courses differ from its parent's. In year 1 the sub-tracks study exactly like their parent.
- Sub-track and high-school programmes come from their own syllabus pages on the faculty site, which are more specific than the main curriculum pages. The high-school computers + physics syllabus is node/11422 (programme 83181), linked from the faculty's High School Academy page.
- Scope: combined programmes with other faculties are out. High-school students: only the two programmes in the year 2 cohort. Neuro-engineering (83103) has no group of its own while its courses match electrical. The quantum programmes are out for now.
- An exam row needs a course number. Exams known only by a nickname wait in the open questions until the number is found.

### Year 1
- Year 1 uses the schedule proposal approved by the student representatives.
- The unnamed exam on the year 1 schedule ("מבחן נוסף", 24.1) is Chemistry for Engineers 1 (83191).
- Data engineering students without high-school physics sit Intro to Physics (83121) on 20.1, together with Industrial.

### Year 2, semester A
- The cohort calendar for 21.2–8.4 is moed B.
- Linear Systems (83206), moed B: 23.2. The 4.3 entry was a requested move that was not approved.
- Intro to Electrical Engineering (83237), moed A: 17.2. The requested move was approved.
- Object-Oriented Programming (83223) is one exam for Computer, Data and Industrial engineering.
- Physics 1 belongs to year 1 only. Data students who take it late sit the year 1 exam.
- Workshop in Advanced Software Tools (83015, materials) has no exam.

### Year 2, semester B
- Dates come from the department's original exam lists, as they reached the committee. The committee's change requests are still pending.
- The year 2 schedule is final for year 2 courses. The year 3 draft is ignored for now.
- The computer hardware track (83105) takes Semiconductor Devices (83244) instead of Algebraic Structures (83218). The overlap once reported for it on 21.7 and 24.8 does not exist.
- The biomedical track (83115, formerly called "חשמל ביו-הנדסה" here) takes Biology for Engineers (83201) instead of Logic Design (83253) in semester A, and adds Quantitative Physiology (83661) in semester B.
- Labs, the data engineering project and the software workshop have no exam.
