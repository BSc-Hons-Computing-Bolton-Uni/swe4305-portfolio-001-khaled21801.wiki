== UC‑01: Add Student to Module ==

<pre> {| class="wikitable" cellspacing="0" cellpadding="4" |- ! Use‑Case ! Actor ! Description ! Preconditions ! Steps ! Postconditions |- | UC‑01 | User (Admin) | Register a new student under a specific module. | • System running at main menu.<br/>• No existing module with entered code.<br/>• No existing student with entered ID. | # User selects “Add student to module”.<br/> # System prompts “Enter Module Code:”.<br/> # User enters code.<br/> # System checks for duplicate module code (if exists → A1).<br/> # System prompts “Enter Module Name:”.<br/> # User enters name.<br/> # System creates Module and adds to list.<br/> # System prompts “Enter Student ID:”.<br/> # User enters ID.<br/> # System checks for duplicate student ID (if exists → A2).<br/> # System prompts “Enter Student Name:”.<br/> # User enters name.<br/> # System creates Student and adds to module.<br/> # System confirms addition. | • New Module (if needed) and Student objects exist in memory.<br/>• Student enrolled in module. |} </pre>

== UC‑02: Update Student Marks ==

<pre> {| class="wikitable" cellspacing="0" cellpadding="4" |- ! Use‑Case ! Actor ! Description ! Preconditions ! Steps ! Postconditions |- | UC‑02 | User | Add a new mark to an existing student’s record. | • ≥1 module with students exists. | # User selects “Update student marks”.<br/> # System prompts “Enter Module Code:”.<br/> # User enters code.<br/> # System locates module (if not → B1).<br/> # System prompts “Enter Student ID:”.<br/> # User enters ID.<br/> # System locates student (if not → B2).<br/> # System prompts “Enter Mark (0–100):”.<br/> # User enters value.<br/> # System constructs Mark (if invalid → B3).<br/> # System adds Mark and confirms. | • New Mark object appended to student’s marks list. |} </pre>

== UC‑03: Display Student Grades ==

<pre> {| class="wikitable" cellspacing="0" cellpadding="4" |- ! Use‑Case ! Actor ! Description ! Preconditions ! Steps ! Postconditions |- | UC‑03 | User | View all marks and grade classifications for a student. | • ≥1 module with ≥1 student and ≥1 mark exists. | # User selects “Display student grades”.<br/> # System prompts “Enter Module Code:”.<br/> # User enters code.<br/> # System finds module (if not → C1).<br/> # System prompts “Enter Student ID:”.<br/> # User enters ID.<br/> # System finds student (if not → C2).<br/> # For each mark:<br/> a. call calculateGrade().<br/> b. print “Mark: X, Grade: Y”. | • Grades printed for each mark. |} </pre>

== UC‑04: Calculate Module Stats ==

<pre> {| class="wikitable" cellspacing="0" cellpadding="4" |- ! Use‑Case ! Actor ! Description ! Preconditions ! Steps ! Postconditions |- | UC‑04 | User | Compute and display mean, max, and min marks for a module. | • Module exists. | # User selects “Calculate module stats”.<br/> # System prompts “Enter Module Code:”.<br/> # User enters code.<br/> # System finds module (if not → D1).<br/> # System invokes calculateStats():<br/> a. aggregate all marks.<br/> b. compute mean, max, min.<br/> c. print results or “No marks available”. | • Module statistics printed (mean, max, min) or no‑marks message. |} </pre>

== UC‑05: Exit Program ==

<pre> {| class="wikitable" cellspacing="0" cellpadding="4" |- ! Use‑Case ! Actor ! Description ! Preconditions ! Steps ! Postconditions |- | UC‑05 | User | Terminate the application gracefully. | • System is running. | # User selects “Exit” (option 5).<br/> # System terminates main() loop and exits. | • Process ends; control returns to OS. |} </pre>