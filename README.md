# Exam Scheduler

A tool for seeing exam overlaps across all tracks and years of an engineering faculty.

## The problem
The exam schedule is built by hand. Tracks share courses, electives open up in later years, and some courses are shared between years. Nobody sees the full picture, so clashes are found late, and a simple question like "who is free on July 20?" takes manual digging.

## Who it's for
The faculty secretariat and the student committees, and later the students too.

## Version 1
- Data for years 2 and 3, in a structure that fits the whole faculty (a group = track + year)
- A checker that lists the problems of each group
- An overlap map: which groups share exams, including across years
- "Who is free on a date": pick a date and see which groups have an exam that day, or the day before or after

## Not in version 1
An automatic solver, real enrollment data, users and permissions, rooms.

## How we'll know it works
- The checker reproduces the known results for year 2: 2 of 8 tracks clean in the official schedule, 7 with the 4 proposed changes
- The overlap map shows the courses shared by years 2 and 3
- "Who is free?" answers in one click

## Status
In progress: building the data tables.