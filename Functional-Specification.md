##User Types and Use Cases

#### Student Use Cases
The student is someone in COMP 110 who is assigned pair programming problems to complete.

1. The student opens a problem.
    - The problem not enabled as a pair programming problem.
        - The student sees the normal interface and nothing special happens.
    - The problem is a pair programming problem.
        - If the student has already started working with another student (There is an entry in the database for this problem with their name in it) then they see the pair programming interface.(2)
        - Otherwise the usual code input section is replaced with a list of Onyens and Pairs.
            - The student selects the person they are working with.
                - A database entry is created for this pair programming problem and student.
            - The student selects the pair they wish to join
                - They are added to the chosen pair in the database
2. A student has created a new session or connected to an existing session.
    - This code input box appears and is editable by both students, who see each other's changes.
    - Students can test the code locally as normal by pressing the "test locally" button.
3. Once the students are happy with their work, they submit the assignment.
    - Each student must submit their code separately, but their submissions contain a list of everyone who was in the group when that code was submitted.

#### Instructor Use Cases
The instructor is the only one who creates new problems or edit existing ones.

1. The instructor creates or edits an existing problem.
    - If the instructor checks the "Pair programming" option when editing the problem, then students are able to work on it in pairs.
    - Otherwise, the students are not able to use the pair programming features.

#### Teaching Assistant (And Instructor) Use Cases

1. The TA modifies the grade for a submission.
    - A single pair programming problem is only graded once per pair, because it only exists in the database once.
2. The TA provides feedback to a pair of students on a pair programming problem.
    - The instructor writes his feedback once, and both students are notified automatically.
3. The TA wants to view which students are working together (On the Matrix).
    - The matrix for a particular problem groups the students according to who is working together.

<a name="requirements"></a>
## Requirements from Client

1. Implement Pair Programming
    * Make it useable for students
    * Show users in pair for submissions
    * Add pair view for admin matrix 
2. (Here and below is nice-to-have, but pair programming was the primary goal) Add a way for students to share unsubmitted code
3. Add some form of polling/clickers
4. Add Java/Other language interpreters
5. Refactor the style checker

## Self-imposed Requirements
1. Refactor Views - Keep views DRY.  Move repeated HTML into templates.
2. Refactor Code - Move common procedures functions into functions and reduce monolithic JavaScript.
3. Design/Layout changes - Implement better design principles

##Interfaces

#### Existing
* Admin Interface - Allows professor and TA to manage class, grades, etc.

* Student Interface - Students use this to attempt problems, submit for grading, etc.

#### To be added
* Pair Programming Interface - A new view in the student interface that will allow students to work together on problems

