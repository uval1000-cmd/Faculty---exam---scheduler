# Open questions

## Year 1, semester A
- [ ] Materials: is the unnamed exam on the schedule ("מבחן נוסף") Chemistry for Engineers 1 (83191)?
- [ ] Data engineering: do students without high-school physics sit the Intro to Physics (83121) exam on 20.1, together with Industrial?
- [ ] Software engineering: exam dates for Infinitesimal Calculus 1 (88132) and Intro to Computer Science (89110). They are set by the Math and CS departments and are not on the engineering schedule. Check them together with year 1, semester B.
- [ ] Moed B schedule for year 1.

## Year 2, semester A
- [ ] Materials: Applied Mathematics (83581) and Tools for Numerical Analysis (83214) are both on 24.1 in moed A. A real overlap, or a wrong date?
- [ ] Electrical, bio-engineering: exam dates for Biology for Engineers (83201). The curriculum lists it in semester 5, but the bio-engineering students take it now. Find out why.
- [ ] Software engineering: moed B dates for 83531 and for the CS department courses (89200, 89213, 89220, 893210).
- [ ] High-school students: course numbers and programmes for "אינפי 3" (moed B 28.2) and "ממפיס 3" (moed B 14.3), their moed A dates, and their other courses.

## Known overlaps
- Year 2, moed B, 25.2: Computer and Data engineering have Object-Oriented Programming (83223) and Intro to Probability (83501) on the same day. The committee asked to move OOP to 21.2, and the request was not approved.

## Decisions

### General
- Exam times are not tracked. The rule is: no group has two exams on the same day.
- Markings on source schedules (colours, asterisks) are ignored. Who takes an exam comes from the curricula.
- The system models groups by their standard programme, not individual students. Personal exceptions (summer courses, a late Physics 1, personal electives) are out of scope.
- Only final exams are tracked. Mid-semester quizzes are not.
- Exams on Friday are possible (mostly in small courses), so a Friday date is not an error.
- The 2026-27 curricula on the faculty site match the year 2 cohort (checked against the probability course and the semester B schedule).
- Electrical specializations are modelled as tracks with a `parent_track` (for example "חשמל ביו-הנדסה" → "חשמל"). A sub-track takes all of its parent's courses, and `course_groups.csv` lists only its extra courses. To revisit with years 3–4, where each electrical student picks two specializations.
- An exam row needs a course number. Exams known only by a nickname wait in the open questions until the number is found.

### Year 1
- Year 1 uses the schedule proposal approved by the student representatives.

### Year 2
- The cohort calendar for 21.2–8.4 is moed B.
- Linear Systems (83206), moed B: 23.2. The 4.3 entry was a requested move that was not approved.
- Intro to Electrical Engineering (83237), moed A: 17.2. The requested move was approved.
- Object-Oriented Programming (83223) is one exam for Computer, Data and Industrial engineering.
- Physics 1 belongs to year 1 only. Data students who take it late sit the year 1 exam.
- Workshop in Advanced Software Tools (83015, materials) has no exam.
