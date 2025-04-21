l{| class="wikitable" cellspacing="0" cellpadding="4"
|+ UC‑01: Add Student to Module Use Case
|-
! Use‑Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| UC‑01
| User (Admin)
| Register a new student under a specific module.
| • System running at main menu.<br/>• No existing module with entered code.<br/>• No existing student with entered ID.
| # User selects “Add student to module”.<br/># System prompts “Enter Module Code:”.<br/># User enters code.<br/># System checks for duplicate module code (if exists → A1).<br/># System prompts “Enter Module Name:”.<br/># User enters name.<br/># System creates Module and adds to list.<br/># System prompts “Enter Student ID:”.<br/># User enters ID.<br/># System checks for duplicate student ID (if exists → A2).<br/># System prompts “Enter Student Name:”.<br/># User enters name.<br/># System creates Student and adds to module.<br/># System confirms addition.
| • New Module (if needed) and Student objects exist in memory.<br/>• Student enrolled in module.
|}
