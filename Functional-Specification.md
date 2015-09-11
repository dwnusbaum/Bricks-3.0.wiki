##User Types and Use Cases

#### Student Use Cases
The student is someone in COMP 110 who is assigned pair programming problems to complete.

1. The student opens a problem.
    - The problem not enabled as a pair programming problem.
        - The student sees the normal interface and nothing special happens.
    - The problem is a pair programming problem.
        - If the student has already started working with another student (There is an entry in the database for this problem with their name in it) then they see the pair programming interface.(2)
        - Otherwise the usual code input section is replaced with a list of Onyens.
            - The student selects the person they are working with.
                - A database entry is created for this pair programming problem and student.
2. A student has created a new session or connected to an existing session.
    - This code input box appears and is editable by both students, who see each other's changes.
    - Students can test the code locally as normal by pressing the "test locally" button.
    - If either student submits a question or share request for the problem, the other student can see the same request.
3. Once the students are happy with their work, they submit the assignment.
    - When one student clicks submit, the problem is submitted for both students.

#### Instructor Use Cases
The instructor is the only one who creates new problems or edit existing ones.

1. The instructor creates or edits an existing problem.
    - If the instructor checks the "Pair programming" option when editing the problem, then students are able to work on it in pairs.
    - Otherwise, the students are not able to use the pair programming features.

#### Teaching Assistant (And Instructor) Use Cases

1. The TA grades a problem.
    - A single pair programming problem is only graded once per pair, because it only exists in the database once.
2. The TA provides feedback to a pair of students on a pair programming problem.
    - The instructor writes his feedback once, and both students are notified automatically.
3. The TA wants to view which students are working together.
    - The matrix for a particular problem sorts the students by pairs according to who is working together.

##Requirements

Prioritized top to bottom

1. Pair Programming - allow multiple students to work together on the same problem. (Time-consuming task, will take the most time)
2. Refactor Views - Keep views D.R.Y. Common components are currently copy and pasted into various view files.
3. Refactor Code - Modularize JavaScript and CSS code into separate, more specific files.
4. Implement more efficient style checking and grading algorithms.
5. Design/Layout changes - Implement better design principles

##Interfaces

####Already
**Admin Interface** - Allows professor and TA to manage class, grades, etc.

**Student Interface** - Students use this to attempt problems, submit for grading, etc.

**API/Backend** - Interacts with MongoDB

####To Be Added
**Pair Programming Interface** - A new view in the student interface that will allow students to work together on problems

