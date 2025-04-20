For this part, I have added a JUnit Test: 

**Tests for the Mark Class**

**test Valid Mark Creation**

Purpose: Verifies that a valid mark (within the range 0–100) is correctly stored.

Tests: That the constructor properly sets the value for a valid input.

<img width="959" alt="testValidMarkCreation " src="https://github.com/user-attachments/assets/116e3b03-a29d-4b87-ba37-8685b17f7133" />


<img width="332" alt="testValidMarkCreation p" src="https://github.com/user-attachments/assets/58fd38a5-0ee8-40b9-aaa1-fa091b3ac574" />

**test Invalid Mark Below Zero**

Purpose: Ensures that marks below 0 are rejected.

Tests: The constructor throws an IllegalArgumentException if the input is negative.

<img width="933" alt="testInvalidMarkBelowZero" src="https://github.com/user-attachments/assets/7eba8cc5-d571-4beb-b24a-8c1d4f11fbbe" />


**test Invalid Mark Above Hundred**

Purpose: Ensures that marks above 100 are rejected.

Tests: The constructor throws an IllegalArgumentException if the input exceeds the valid maximum (100).

<img width="959" alt="testInvalidMarkAboveHundred" src="https://github.com/user-attachments/assets/0497c2da-388e-4175-8dd0-08e70bd2998a" />

**Test Grade Calculation**

Purpose: Validates correct grade classification based on mark ranges.

Tests: The calculateGrade() method returns the expected Grade enum value for various mark values (A, B, C, D, F).

<img width="959" alt="testGradeCalculation" src="https://github.com/user-attachments/assets/118f4d8b-6950-41b4-96fc-80976baba9e4" />

**Tests for the Student Class**

**Test Add Mark to Student**

Purpose: Confirms that marks can be added to a student.

Tests: After adding a mark, the student’s mark list contains it, and the list size increases accordingly.

<img width="959" alt="testAddMarkToStudent" src="https://github.com/user-attachments/assets/5e65abe8-a7ec-4039-b6e3-0b17bcaac9a1" />

**Test Get Grade For Valid Module Index**

Purpose: Checks grade retrieval for a specific mark.

Tests: That the getGradeForModule(int index) method returns the correct grade for the given index if a mark exists.

<img width="959" alt="testGetGradeForValidModuleIndex" src="https://github.com/user-attachments/assets/b11badc4-4e89-42da-83a0-bb4d6bb00c25" />

**Test Get Grade For Invalid Module Index**

Purpose: Ensures safe handling of invalid index access.

Tests: That requesting a grade for an out-of-range index returns null, avoiding an exception.

<img width="959" alt="testGetGradeForInvalidModuleIndex" src="https://github.com/user-attachments/assets/07ebd7c9-31df-4738-9fbb-816071a1e8ac" />

**Tests for the Module Class**

**Test Add Student To Module**

Purpose: Verifies that a student can be added to a module.

Tests: That the addStudent() method adds the student to the internal list and reflects the correct list size.

<img width="959" alt="testAddStudentToModule" src="https://github.com/user-attachments/assets/42b383be-5f2b-4a9d-a853-bb1a9959d28e" />


**Test Module Stats With Marks**

Purpose: Tests the statistical calculation on modules with multiple students and marks.

Tests: That the calculateStats() method handles multiple students and their marks correctly and does not throw any errors.

<img width="959" alt="testModuleStatsWithMarks" src="https://github.com/user-attachments/assets/6f7c6724-a90d-4f6d-95ba-88dca4b6c29a" />


**Test Module Stats With No Marks**

Purpose: Validates behavior when no marks are present.

Tests: That calculateStats() runs without error and handles the edge case gracefully when no marks are available.

<img width="959" alt="testModuleStatsWithNoMarks" src="https://github.com/user-attachments/assets/d65e3547-63eb-46b3-a596-4fac9e17d22c" />
