 # Introduction

This system is designed to manage student records, including their marks, grades, and statistics for academic modules. The user can input, update, and analyse student data through a menu-driven command-line interface. The implementation follows object-oriented principles and provides modular functionality.

**System Architecture and Class Responsibilities**

Grade (Enum)
This enumeration (enum) defines five academic classifications:

A – First Class

B – Upper Second Class

C – Lower Second Class

D – Third Class

F – Fail

Each grade is associated with a human-readable classification, accessible via the getClassification() method. This allows consistent representation and interpretation of grades.


<img width="944" alt="Enum for Grade Classification 1" src="https://github.com/user-attachments/assets/41e12df9-cdb5-4c64-a8e5-c2fc462c5777" />


**Mark (Class)**

The Mark class encapsulates a single numeric mark and provides functionality to validate and classify it.

Key Functionalities:
Validation: Ensures the mark is within the valid range (0–100).

Grading: The calculateGrade() method returns the appropriate Grade enum based on the mark value using the following thresholds:

70 and above → A

60–69 → B

50–59 → C

40–49 → D

Below 40 → F

This class serves as the foundation for evaluating academic performance.

<img width="959" alt="marks" src="https://github.com/user-attachments/assets/19486d2b-163e-41c6-ac8d-9bdb982f6d95" />

**Student (Class)**

This class represents a student with a unique ID and name, and maintains a list of their marks.

Key Functionalities:
addMark(): Adds a new mark to the student’s record.

getMarks(): Returns all recorded marks.
This class supports storing and retrieving individual student academic records.

<img width="959" alt="student 1" src="https://github.com/user-attachments/assets/af844807-e0c9-4d52-bee0-2310555f243e" />

<img width="455" alt="get mark" src="https://github.com/user-attachments/assets/68b6e9d6-4f7d-4f54-9280-1274c43d5d2f" />


**Module (Class)**

The module class represents an academic module (or course) that students can enroll in.

Attributes:
module Code: Unique identifier for the module.

module Name: Descriptive name of the module.

students: A list of enrolled students.

Key Methods:
addStudent(Student student): Registers a new student to the module.

calculateStats(): Computes and displays statistical data for all student marks within the module:

Mean (average)

Maximum

Minimum

This class enables module-level analytics and management of enrolled students.

<img width="959" alt="modual" src="https://github.com/user-attachments/assets/b54c60e4-b24a-4d74-bcd7-f4e116d973fa" />


<img width="959" alt="moudl2" src="https://github.com/user-attachments/assets/7debf5fc-c11b-4c86-8ca8-8db38c350352" />

<img width="959" alt="moudl3 png " src="https://github.com/user-attachments/assets/2f2daf06-4004-49a4-a5fc-0e2bff011123" />


Main Application – Solution Class**
The Solution class serves as the main driver of the application. It uses a console interface to guide users through operations.

Main Functionalities:
The application uses a while(true) loop to display a menu and respond to user input:

1. Add Student to Module
Prompts for module code and name.

Checks for existing module codes.

Prompts for student ID and name.

Adds the student to the specified module.

2. Update Student Marks
Asks for module code and student ID.

Prompts for a mark and adds it to the student after validation.

Ensures both module and student exist.

3. Display Student Grades
Displays all marks and corresponding grade classifications for a selected student in a module.

4. Calculate Module Stats
Computes the mean, maximum, and minimum marks for all students in a module.

5. Exit
Terminates the application.

**Supporting Utility Methods:**

getIntInput(): Handles integer input with error checking.

findModuleByCode(): Finds a module using its code.

findStudentById(): Locates a student either across all modules or within a specific module.

**Input Validation and Error Handling**

The system robustly handles invalid inputs for both numeric entries and object lookups.

Marks are validated during entry to ensure they fall within acceptable academic ranges.

Duplicate student or module entries are prevented using conditional checks.

<img width="959" alt="main8" src="https://github.com/user-attachments/assets/1f1bf6b6-39c4-46a1-83b1-ab0d44e5702a" />

<img width="959" alt="main1" src="https://github.com/user-attachments/assets/0b45bc90-4b61-44db-b522-f2755234e2f2" />

<img width="959" alt="main2" src="https://github.com/user-attachments/assets/b3238b26-85e8-477a-989c-b5847230925e" />

<img width="796" alt="names" src="https://github.com/user-attachments/assets/e5d9eb01-0eaf-4278-8f10-3a6db0dd7a28" />

<img width="959" alt="main3" src="https://github.com/user-attachments/assets/ed01f258-dfad-485e-bd11-ef411e31edaa" />

<img width="959" alt="main4" src="https://github.com/user-attachments/assets/48623e9e-1f95-441a-bc01-b931a04a84e2" />

<img width="959" alt="main5" src="https://github.com/user-attachments/assets/beb413cc-5ffa-42db-95d6-89d8ebd9477a" />

<img width="959" alt="main6" src="https://github.com/user-attachments/assets/8b224798-7be8-4444-a114-e5a7ce41f99b" />

<img width="959" alt="main7" src="https://github.com/user-attachments/assets/1f5fb3b2-b4e9-4e63-84ed-c234c60e3d2a" />
