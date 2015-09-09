# Student Use Cases
The student is someone in COMP 110 who is assigned pair programming problems to complete.

1. The student opens a problem.
    - The problem not enabled as a pair programming problem.
        - The student sees the normal interface and nothing special happens.
    - The problem is a pair programming problem.
        - If the student has already started working with another student then they see the pair programming interface.(2)
        - Otherwise the usual code input section is replaced with two buttons.
            - The first button allows the student to create a new Pair Programming Session that others can connect to.
                - A database entry is created for this pair programming problem and student.
            - The second button allows the student to input an id that they obtained from another student in order to connect to their pair programming session.
                - The database entry for this pair programming problem and the original student is updated to include the student who just connected.
2. A student has created a new session or connected to an existing session.
    - This code input box appears and is editable by both students, who see each other's changes.
    - Students can test the code locally as normal by pressing the "test locally" button.
    - If either student submits a question or share request for the problem, the other student can see the same request.
3. Once the students are happy with their work, they submit the assignment.
    - Once one student clicks submit, then the other student receives a notification that their submission is ready for approval.
    - The submit button for the second student now shows "Approve submission", and upon clicking that button the assignment is submitted.

# Instructor Use Cases
The instructor is the only one who creates new problems or edit existing ones.

1. The instructor creates or edits an existing problem.
    - If the instructor checks the "Pair programming" option when editing the problem, then students are able to work on it in pairs.
    - Otherwise, the students are not able to use the pair programming features.

# Teaching Assistant (And Instructor) Use Cases

1. The TA grades a problem.
    - A single pair programming problem is only graded once per pair, because it only exists in the database once.
    - The instructor can easily see all of the students associated with a particular solution.
2. The TA provides feedback to a pair of students on a pair programming problem.
    - The instructor writes his feedback once, and both students are notified automatically.
3. The TA wants to view which students are working together.
    - The matrix for a particular problem sorts the students by pairs according to who is working together.
