## User Manual

### Bricks Student
* Joining a group on a pair problem
   1. Click on the problem on the left sidebar of bricks.
   2. A list of users will be displayed. The list shows all of the groups for the current problem.  Click on the group you would like to work with. (Groups with a lock icon cannot be joined). If a list of users is not displayed, then someone else has already chosen to work in a group with you, and you can proceed to step 3.
   3. You will be connected to the group you chose, and a shared code editor will be displayed.
   4. All edits made in this editor will be shared to everyone in the group, like in a Google doc.  Your group's code will be automatically saved, and you can close your web browser at any time without losing any code.
* Leaving a pair on a pair problem
   1. If you no longer wish to work with your current group, you can press the 'Leave Group' button from the group code editor controls.
   2. You will be removed from the group, and will have to select a new group to work with on the problem.
* Locking a pair on a pair problem
   1. If you do not want any more students to join your current group, you can press the 'Lock Group' button from the group code editor controls.
   2. New students will not be able to join your group, but anyone who is already a member of your group will still be able to connect to the group code editor.
* Submitting a pair problem
   1. Each member of the group must submit their code individually. When you are ready to submit, press the 'Submit Code' button in the group code editor controls.
* Testing a pair problem
   1. If you would like to test the code in the group editor, you can press the 'Test Code' button in the group code editor controls.  Only you will see the testing results.

### Bricks Admin
* Marking a problem as a Pair Problem
    1. When adding/editing a problem, there is a field called 'Max Users'.  If this field is set to 1, then the problem is normal, and does not have any pair programming functionality.  If it is set to a number greater than 1, then the problem will be a pair problem, and the students will be able to work in groups.
* Viewing the current pairs for a Pair Problem
    1. In the admin view, if you click on a pair problem in the left sidebar, the matrix will display all of the students in the class, grouped by their current pairing on the problem.
* Connecting to a pair to provide assistance or to view the pair's coed while they are working on it
    1. In the admin matrix on a pair problem, you can click on the rightmost part of a group to connect directly to that group's code.  You will not become a member of the pair, you will be directly connected.
* Viewing everyone who was in the pair for a specific submission on a pair problem
    * In the admin view for a pair problem, the list of submissions contains a column that displays the Onyen's of everyone in the group at the time of submission.

### Bricks System Admin
* Starting the Pair Programming Server
    1. In order for pair problems to work correctly, the pair programming server must be started.
    2. To start it, navigate to the bricks/pair-programming directory, and run `node server.js`
    3. The server will start on port 2528.
