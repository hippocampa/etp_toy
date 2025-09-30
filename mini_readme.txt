Mini Toronto-format exam timetabling dataset

Files included:
 - mini.crs : course file, each line '<eCode> <enrl>' sorted by eCode
 - mini.stu : student file, each line lists exam codes taken by one student

How to use:
 - The conflict graph can be derived from mini.stu: two exams conflict if at least one student takes both.
 - Slot assignments (solution) are not provided; many solvers expect an assignment file '.sln' or similar.

Notes:
 - This tiny instance has 8 exams and 20 students (constructed for experimentation with population-based methods).
 - You can compute enrolments from mini.stu; mini.crs contains the computed totals for convenience.
