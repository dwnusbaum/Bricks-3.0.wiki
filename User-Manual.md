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
* We are using [ShareJS 0.6](https://github.com/share/ShareJS), because it is more stable than the 0.7 release for our purposes. THe current configuration keeps all of the current pair documents in memory, but if this proves to be undesirable it can be configured to store them in a database as well.
* Marking a problem as a Pair Problem
    1. When adding/editing a problem, there is a field called 'Max Users'.  If this field is set to 1, then the problem is normal, and does not have any pair programming functionality.  If it is set to a number greater than 1, then the problem will be a pair problem, and the students will be able to work in groups.
    2. If there are an odd number of users, you should set the limit higher than 2, because no one can join a group if it already has the max number of people, and no one is able to work on a pair problem without joining a pair.  You could set the limit to 2 at first, and then later switch it to 3 so the last person can join a group, and none of the current groups would be modified.  Also, if 3 people are in a group, and you make the limit smaller, those 3 people will still be in a group, and will be connected to the group with no issue, but if they left the group, they would not be able to join it again.
* Viewing the current pairs for a Pair Problem
    1. In the admin view, if you click on a pair problem in the left sidebar, the matrix will display all of the students in the class, grouped by their current pairing on the problem.
* Viewing everyone who was in the pair for a specific submission on a pair problem
    * In the admin view for a pair problem, the list of submissions contains a column that displays the Onyen's of everyone in the group at the time of submission.

### Bricks System Admin
* Starting the Pair Programming Server
    1. In order for pair problems to work correctly, the pair programming server must be started.
    2. To start it, navigate to the bricks/pair-programming directory, and run `node server.js`
    3. The server will start on port 2528.
