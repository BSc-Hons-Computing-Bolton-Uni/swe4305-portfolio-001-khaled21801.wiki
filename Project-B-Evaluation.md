**1. Allow Multiple Modules per Student**

**Current Limitation:**

A student can only be added when a new module is created. If the same student takes multiple modules, you have to create a new student again.

**Extension:**

Allow students to be shared across multiple modules without duplicating their profiles. For example, a real student like "John Smith" should appear under "Math 101" and "Physics 201" without being re-created.

**Justification:**

This would better reflect real university systems, reduce duplication, and make management easier for users (admins or instructors).

**2. Search for Students or Modules by Name (Not Only ID)**

Current Limitation:
Students and modules can only be found by ID numbers. If a user forgets the ID, they have no way to search.

**Extension:**

Add functionality to search students/modules by name (partial match) as well as by ID.

**Justification:**

It makes the app far more user-friendly. In real systems, users often know names ("Physics" or "Alice") but not numeric IDs.

**3. Handle Multiple Marks Per Module**

**Current Limitation:**

Students can store multiple marks, but the system treats them all the same — it doesn't separate which mark is for which assignment/exam.

**Extension:**

Introduce an Assignment or Assessment class, linking each mark to an assignment name like "Midterm", "Final Exam", "Coursework".

**Justification:**

Users will want detailed reporting: average midterm scores, final exam results, etc. This improves clarity, analytics, and grading transparency.

**4. Better Input Validation and Error Messages**

**Current Limitation:**

Although integer input validation exists, other fields (like names) are not validated. Also, error messages could be more helpful.

**Extension:**

Ensure student names are not blank.

Prevent duplicate names within the same module.

Give clearer error messages like "Student not found in this module. Did you select the correct module?"

**Justification:**

Reduces frustration for users and minimizes input mistakes, making the app more professional and reliable.

**5. Save and Load Data from Files**

**Current Limitation:**

All data is lost when the app closes — there’s no persistence.

**Extension:**

Implement saving modules, students, and marks to a file (e.g., using serialization or simple text files) and loading them on app startup.

**Justification:**

Data persistence is essential in real applications. Users can safely exit the app and continue working later, making it a serious tool, not just a temporary one.