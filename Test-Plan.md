##The Ideal Plan
* Write unit tests for all existing bricks code 
** Test eadf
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

### Stress Testing
To stress test the pair server:

1. Run `node bricks/pair-programming/server.js -test` to start the pair server in test mode.
2. Leave that command running, and in another window run `cd bricks/pair-programming/test`.
3. Run `node stress-test NUM_GROUPS GROUP_SIZE` where NUM_GROUPS is the number of pairs you wish to test, and GROUP_SIZE is the number of people you want to be in each group.

This will create NUM_GROUPS groups, each with GROUP_SIZE members, and cause each group member to connect to a ShareJS document for their group, and write a message every 2 seconds, until you close the command using CTRL+C.

Use Activity Monitor or Task Manager to see how much CPU and memory the node pair programming server takes while the groups are messaging each other.  Additionally, there is a simple test console you can visit by going to http://127.0.0.1:2528 in your browser.  Use the group id field to connect to a specific group, and then you will be able to see all of the messages that group is sending in real-time, and modify that group's document if you wish.

We found that performance scales well with a large number of groups as long as the number of people per group is small.  Increasing the number of people per group causes a larger performance hit.  In our testing, we found that 500 pairs and 20 groups of 20 were roughly sensible limits for the server's capacity.

### Testing of Pairs
The tests for pairs can be run using 'npm test'.  The tests should all return green (if they pass) and will be red with an error message if they fail.

The Pairs.test.js file tests the pair model by testing the.

The PairsController test.js file tests the Pair Controller.  It contains tests for the read and readForDisplay methods in the controller.

The PairsFlow test.js file tests an example workflow and various scenarios regarding paris in Bricks.  The test begins by creating and authenticating a three new test users that are automatically deleted after the tests are completed.  A test is run that verifies if a pair is properly stored when two users begin to work together and that that pair can be returned properly.  A new user is added to the pair to ensure that pairs can be expanded after creation.  The pair is unlocked and then locked, and then users leaving the pair and the pair being deleted are tested. 