Add Student to Module

{| class="wikitable"
|+ Add Student to Module
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
|Add new student 
|User (Admin)
|Register a new student under a specific module.
|
*System is running at main menu.
*No existing module with entered code.
*No existing student with entered ID.
|
*User selects “Add student to module”.
*System prompts “Enter Module Code:”.
*User enters code.
*System checks for duplicate module code (if exists → A1).
*System prompts “Enter Module Name:”.
*User enters name.
*System creates Module and adds to list.
*System prompts “Enter Student ID:”.
*User enters ID.
*System checks for duplicate student ID (if exists → A2).
*System prompts “Enter Student Name:”.
*User enters name.
*System creates Student and adds to module.
*System confirms addition.
|
* New Module (if needed) and Student objects exist in memory.
*Student enrolled in module.
|}