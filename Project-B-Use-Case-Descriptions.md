{| class="wikitable"
|+ Add Student to Module
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| Add Student to Module
| User (Admin)
| Register a new student under a specific module. Creates the module if it does not already exist.
| 
* System is running at main menu.  
| 
# User selects “Add student to module”.
# System prompts: “Enter Module Code:”.
# User enters module code.
# System checks if module exists.  
## If it exists, proceed to step 7.  
## If it does not exist:  
## → System prompts: “Enter Module Name:”.  
## → User enters name.  
## → System creates module and adds it to list.
# System prompts: “Enter Student ID:”.
# User enters ID.
# System checks if student ID already exists in the module.  
## If yes → Show error (A1), return to main menu.  
# System prompts: “Enter Student Name:”.
# User enters name.
# System creates Student and adds to the module.
# System confirms: “Student successfully added to module.”
| 
* Student is added to the specified module.  
* Module is created if it did not exist.  
* All data stored in memory.
|-
! colspan="6" | Alternate Flows
|-
| A1: Duplicate Student ID
| colspan="5" | If the entered Student ID already exists in the module, the system displays an error and returns to the main menu.
|}
