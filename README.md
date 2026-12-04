Student Result Management System in C

A menu-driven console program written in C that stores student results (roll number, name and marks in 5 subjects) in a binary file, calculates the total, percentage and grade automatically, and lets you display or search the saved records at any later time, even after the program is closed.

	
Student	Shyamakoora Deekshitha
Roll No.	26AG1A66B9
Class Incharge	Ms. Bhargavi
Department	CSE (Artificial Intelligence and Machine Learning)
College	ACE Engineering College
Course	Programming for Problem Solving (PPS) – Macro Project, 2026–2027
Features
Add Student – enter roll number, name and marks of 5 subjects (each out of 100); total, percentage and grade are calculated and the record is appended to students.dat
Display All Students – reads every record from the file and prints it
Search Student by Roll No – shows the matching record or "not found"
Exit – ends the program
Input checks: marks must be 0–100, non-numeric input is rejected, duplicate roll numbers are not allowed, file errors show a message
Grading scheme
Percentage	Grade
90 and above	A
75 to 89	B
60 to 74	C
40 to 59	D
below 40	F

Total = sum of 5 marks, Percentage = Total / 5

Concepts used

Arrays (float marks[5]), structures (struct Student), functions, strings (fgets, strcspn), file handling (fopen, fwrite, fread, fclose), control statements (do-while, switch, if-else, for) and the preprocessor (#include, #define).

Repository contents
Student-Result-Management-System/
├── student.c          # complete source code
├── students.csv       # sample dataset (10 students, readable in Excel)
├── sample_input.txt   # keystrokes that load the same 10 students into the program
├── students.dat       # sample binary data file created from sample_input.txt
├── docs/              # flowcharts, output screenshots and the project report (PDF)
├── .gitignore
└── README.md
How to compile and run

Linux / macOS / Windows (MinGW or Git Bash)

bash
gcc student.c -o student
./student            # on Windows: student.exe
Using the sample dataset

students.dat is the file the program reads. To start with the 10 sample students you can either keep the provided students.dat in the same folder as the program, or recreate it:

bash
rm -f students.dat                 # on Windows: del students.dat
./student < sample_input.txt       # adds the 10 students, displays all, searches 105 and 999

Then run ./student normally and choose option 2 or 3. Delete students.dat at any time to start with an empty database.

students.dat is a binary file, so it can only be read by this program on a similar system. If it does not load on your computer, recreate it with sample_input.txt as shown above. students.csv is the same data in a human-readable form.

Sample dataset (students.csv)
Roll No	Name	Marks	Total	%	Grade
101	Rahul Sharma	85 78 92 88 80	423	84.60	B
102	Ananya Reddy	95 92 98 96 94	475	95.00	A
103	Kiran Kumar	72 65 68 70 61	336	67.20	C
104	Sneha Patel	55 48 60 52 45	260	52.00	D
105	Arjun Verma	35 28 40 32 30	165	33.00	F
106	Priya Nair	88 91 79 85 90	433	86.60	B
107	Mohammed Faizan	62 70 58 66 64	320	64.00	C
108	Lakshmi Devi	100 97 99 100 98	494	98.80	A
109	Venkat Rao	45 52 41 49 56	243	48.60	D
110	Divya Singh	76 81 74 79 83	393	78.60	B
Sample run

Add and search

More screenshots and flowcharts are in the docs folder.

Limitations / future scope
No edit or delete option yet
Records are shown in the order they were added (sorting / rank list can be added)
Fixed number of subjects (SUBJECTS constant)
