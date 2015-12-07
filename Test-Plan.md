##The Ideal Plan
* Write unit tests for all existing bricks code 
* Test UI features of bricks in a variety of browsers (IE, Chrome, Firefox, Safari)


Platforms to be tested
Test Cases
In addition they may include (as appropriate):

Expected results of test cases
Link to automated test cases or files needed for testing
Whether there will be freelance testing and if so who and when it will be done

##The Intended Test Plan

What are you planning to test? 
* Testing of pair programming functionality
* Number of students that can interact with pair programming documents at the same time (large number of students on one document as well as many documents with a few students)
* Usability of pair programming interface (possibly interview / test with a few students in class, with Stotts)

What tools are you going to use?
* Mocha (Sails default, js test framework)
* Should (assertion library)
* SuperTest (Assists with testing HTTP requests)
* [Sails Testing Docs](http://sailsjs.org/documentation/concepts/testing)

How are you going to generate test cases?
* Use use cases for pair programming functionality (write out the scenario, expected result, and various data values to test for that use case)
* List expected behavior

###Test Plan

What are you planning to test? 
* Testing of pair programming functionality
* Number of students that can interact with pair programming documents at the same time (large number of students on one document as well as many documents with a few students)
* Usability of pair programming interface (possibly interview / test with a few students in class, with Stotts)

What tools are you going to use?
* Mocha (Sails default, js test framework)
* Should (assertion library)
* SuperTest (Assists with testing HTTP requests)
* [Sails Testing Docs](http://sailsjs.org/documentation/concepts/testing)

How are you going to generate test cases?
* Use use cases for pair programming functionality (write out the scenario, expected result, and various data values to test for that use case)
* List expected behavior

### Testing of Pairs
Pair programming has many edge cases. We list the most important things to check when making changes to pair programming here:
* Make sure all functions in the control panel work for pairs and regular problems.
* Make sure users can leave problems without removing all of the group's code.
* Make sure new users can't join locked pairs.
* Make sure the pair controls don't show on regular problems.
* Make sure users can't join pairs that are already full.

### Our automated tests
The tests for pairs can be run using 'npm test'.  The tests should all return green (if they pass) and will be red with an error message if they fail.

test/e2e/PairsFlow test.js file tests an example pairs workflow in Bricks.  Because all of the backend functions for pairs rely on database info, they are difficult to unit test.  On the other hand, it is easy to do an end-to-end test of the functions by calling the different function in a specific order and making sure the results are correct. 

Test steps:
1. Create 3 test users, and delete any residual pair for the test users.
2. Create a pair for users 1 and 2 as user 1.
3. Check that the current pair for user 2 is the same as in step 2.
4. Joins user 3 to the pair for users 1 and 2.
5. Locks the pair.
6. Unlocks the pair.
7. Lets user 1 leave the pair.
8. Lets user 2 leave the pair.
9. Lets user 3 leave the pair, and then deletes it.
10. Deletes all of the test users.

test/unit/models/Pairs.test.js tests the pair model by making sure the Pair.find() function works and returns an array of Pairs.

test/unit/controllers/PairsController.test.js tests the Pair Controller.  It contains tests for the read and readForDisplay methods in the controller.

### Stress Testing
To stress test the pair server:

1. Run `node bricks/pair-programming/server.js -test` to start the pair server in test mode.
2. Leave that command running, and in another window run `cd bricks/pair-programming/test`.
3. Run `node stress-test NUM_GROUPS GROUP_SIZE` where NUM_GROUPS is the number of pairs you wish to test, and GROUP_SIZE is the number of people you want to be in each group.

This will create NUM_GROUPS groups, each with GROUP_SIZE members, and cause each group member to connect to a ShareJS document for their group, and write a message every 2 seconds, until you close the command using CTRL+C.

Use Activity Monitor or Task Manager to see how much CPU and memory the node pair programming server takes while the groups are messaging each other.  Additionally, there is a simple test console you can visit by going to http://127.0.0.1:2528 in your browser.  Use the group id field to connect to a specific group, and then you will be able to see all of the messages that group is sending in real-time, and modify that group's document if you wish.

We found that performance scales well with a large number of groups as long as the number of people per group is small.  Increasing the number of people per group causes a larger performance hit.  In our testing, we found that 500 pairs and 20 groups of 20 were roughly sensible limits for the server's capacity.

### Stress Testing
To stress test the pair server:

1. Run `node bricks/pair-programming/server.js -test` to start the pair server in test mode.
2. Leave that command running, and in another window run `cd bricks/pair-programming/test`.
3. Run `node stress-test NUM_GROUPS GROUP_SIZE` where NUM_GROUPS is the number of pairs you wish to test, and GROUP_SIZE is the number of people you want to be in each group.

This will create NUM_GROUPS groups, each with GROUP_SIZE members, and cause each group member to connect to a ShareJS document for their group, and write a message every 2 seconds, until you close the command using CTRL+C.

Use Activity Monitor or Task Manager to see how much CPU and memory the node pair programming server takes while the groups are messaging each other.  Additionally, there is a simple test console you can visit by going to http://127.0.0.1:2528 in your browser.  Use the group id field to connect to a specific group, and then you will be able to see all of the messages that group is sending in real-time, and modify that group's document if you wish.

We found that performance scales well with a large number of groups as long as the number of people per group is small.  Increasing the number of people per group causes a larger performance hit.  In our testing, we found that 500 pairs and 20 groups of 20 were roughly sensible limits for the server's capacity.