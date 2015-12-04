## Architecture

#### Architecture of bricks as setup by previous developers
Our Bricks auto-grading system is a typical Module-View-Controller web application, so it has a three-layer architecture.

In the representation layer, the View provides clients a user-friendly interface with an organized category layout, so users can directly access different course sections (homework, quiz, test, user info, etc.). The Controller handles the users’ I/O activities. It gives users the ability to run local tests to examine their programming solution on their own machine before a submission. Once the user is confident about their code they can submit the code for grading.

In the business layer, business logic handles the communication between the Controller and the Module. Once the Controller pushes a submitted JavaScript program to this middle level, the JavaScript code will be transformed into a JSON object. The JSON object is an abstract syntax tree that can be used to do a grade evaluation, both on functional correctness and style correctness. The last step of the business layer is to concatenate user information and program grade into a file object and update it to the database.

In the data layer, the database is the core and all the communications between clients and database will be updated to both Viewer and Controller after a successful submission to synchronize all necessary information on all architecture components.

#### Pair Programming additions

In adding the ability for users to work on assignments together, what we call "Pair Programming", we had to change the architecture slightly.  We added an additional server to handle the backend of the pair programming. This is a NodeJS server, which is part of the ShareJS package that we implemented to enable concurrent editing of problems.

## Decomposition

### Modules

* **Pair Selection** - Controller logic, which allows users to choose and leave pairs, as well as providing a unique document ID, so each pair is concurrently editing a separate document instance.
* **Pair Editor** - Connected existing editor, CodeMirror, to ShareJS to allow concurrent editing on frontend.
* **Admin Matrix** - Altered the Admin matrix slightly to show which users are in which groups.
* **Pair Programing Server** - Additional server added to handle the backend of concurrent editing of documents.

### Processes

We added an additional server that listens on a different port than the backend of bricks. We made this decision for two main reasons

1. It was easier to implement. It is its own server in the package ShareJS and it was simpler to implement as a separate server on Onefish as well. This allowed us to implement it quickly without compromising the already working Bricks backend.

2. Separation of concerns. If one server crashes, the other one will still be active. If there is a bug on one server, it's easier to debug it as we will know where the bug originated.

### Data

Bricks uses MongoDB as its database system.

The main data model we added is "pairs". Pairs are groups of users who are working together to complete a specific problem that the administrator has marked to be a paired programming problem. The model consists of a reference to the specific problem, a unique ID used for to create unique instances of the code editor for each pair, and an array of user onyens that are in the pair.

(see detailed data definitions for more detailed look at pairs)

## TODO: Detailed module definitions

**Acorn.js**: external js parser

**Pnut.js**: extracts style facts for style grading

**Qunit**: Qunit API external unit testing framework for Pnut

**Admin.js**: Controls the display for the admin pages. Reads from the database to create displays for the user.  Writes to the database to create new entries and edit existing ones.

* fillProblemEdit(problem): fills in problem edit form with passed problem
* emptyProblem(): removes all problem information from problem display
* fillProblemDisplay(problem): fills in information display on problem view with info from passed problem
* getStudentResults(problem): fills in student results table for given problem
* updateProblemProgressBar(): updates the problem progress bar and functionality/style indicators for the current problem
* problemCorrect(user, problem, student, totalStudents): fills in information of a particular student for the results table on the problem view
* getStudentList(): fills in general view students list
* getSubmission(submission, user, problem): fills in information for a given submission on the submission view
* getIndividual(user, refresh): fills in individual student’s information for student view. if given student’s information is already loaded, it will reload the information only if refresh = true
getIndividualNone(onyen): generates error message returned when user searches for an onyen that is not in the database
* reloadFolders(): reloads the navigable folder list on the left side
* addFolder(folder): adds folder to the navigable folder list on the left side
* addProblemToAccordian(problem, folderName): adds problem to its proper folder in the navigable folder list on the left side
* reloadSortableFolders(): changes the navigable folders on the left side to sortable folders on the left side
* loadUsers(): loads interface for editing who is an admin

**Index.js**: Controls the display for the student view pages.  Reads from the database to display existing problem and submission information. Writes to the database when users create new Submissions.

* addProblemToAccordian(): Appends each problem to the correct folder.
* correct(): inserts a Twitter Bootstrap green checkmark into the element.
* wrong(): inserts a Twitter Bootstrap red x’s into the element.
* inProgress(): inserts a Twitter Bootstrap red minus into the element.
* addFolder(): Appends folders to the left menu.
* addProbInfo(): Loads problem view on the right side of the interface when a student clicks a problem from the menu bar.
* addSubmission(): Sends code from codemirror to be graded and updates the score box in the user interface based on the result.
* resizeWindow(): Runs when window size changes and adjusts the heights/widths of various page elements.
* foldersReload(): Reloads the folders when student submits code.

**Paired Programming**
* Pair Selection
* Pair Editor
* Admin Matrix
* Pair Programing Server

## Detailed data definitions
#### User
Consist of both students and admins. Admin field will be set to true if the user has admin privileges. Every user has student privileges, allowing admins to test problems as a student would see.
```
id,
username: { //primary key
   type: ‘string’,
   required: true,
   notEmpty: true,
   unique: true
},
displayName: {
   type: ‘string’,
   required: true
},
admin: {
   type: ‘boolean’,
},
latestCode: {
   type: ‘string’,
   required: true
}
```
 

#### Folder
Folders represent folders of problems, allowing problems to be categorized on the sidebar for both students and admins.
````
id,
name: {
   type: ‘string’,
   notEmpty: true,
   required: true
},
num: {
   type: ‘integer’,
   notNull: true,
   required: true
}
```
 
#### Problem
Created by admins with various settings. Each problem can be submitted up to "max_submissions" by a user.
```
id,
type: {
   type: ‘string’, //twit(Type what I Type), diy(Do It Yourself), wall(traditional sized program assignment), exam(no help        allowed)
   notEmpty: true,
   required: true
},

phase: {
   type: ‘integer’, //0=past, 1=present, 2=future
   required: true
},

num: {
   type: ‘integer’, //denotes order the question appears in the assignments list
   required: true
},

name: {
   type: ‘string’, //print name for use in visible interface
   notEmpty: true,
   required: true
},

language: {
   type: ‘string’,
},

folder: { //foreign key to Folder
   type: ‘string’, //id of containing folder, if not designated, this problem is hidden
   notEmpty: true,
   required: true
},

text: {
   type: ‘string’, //long problem description and correctness/type detail
   notEmpty: true,
   required: true
},

value: {
   type: ‘json’, // points possible to earn ex. { correct:1, style:1 }
   required: true
},
onSubmit: ‘string’ // text of a function that decides the correctness of the submission
// isCorrect( code /* function */, semanticData /* json */, solution /* json */ )

 ```

#### Submission
Individual submissions of problems by users. Each submission has a grade, and can be shared or receive feedback.
```
id,
//foreign key referencing User
user: { 
   type: ‘string’,
   notEmpty: true,
   required: true
},
//foreign key referencing Problem
problem: { 
   type: ‘string’,
   notEmpty: true,
   required: true
},

code: {
   type: ‘string’,
   notEmpty: true,
   required: true
},
style: {
   type: ‘json’
},

value: {
   type: ‘json’, //correct(functionality points) and style(style points)
   required: true
},

message: {
   type: ‘string’
}
```

#### Pairs

Groups of users working on a paired programming problem together. Users can only be in one pair per problem. 
```
 //Unique identifier of the pair; used as the document ID so each pair sees own instance of ShareJS code window
 id: {
    type: 'string',
 },
 //Unique identifier for the problem the pair belongs to
 problem_id: {
    type: 'integer',
 },
 //Array of users currently in pair
  users: {
    type: 'json',
 }
```

## Design decisions

The biggest design decision that we had to make was how to setup pairs. We decided that pairs would be stored per problem, and that each user can only be in one pair on a specific problem at a time. This means that we do not have a record of all pairs that a user works with on a specific problem, we only have a record of their most recent pair.  To keep track of past pairs, we decided that it was sufficient to store the list of users in each pair in the submissions of each of the group members. This way, a single, simple lookup in the pairs table gives us the current state of all pairs, which we can use to display the ui for selecting a pair to join, but we also still have a record of who worked in pairs together at the time of submission. Students could game this system by leaving a pair right before their former group member submits code for the problem, but after talking with Professor Stotts we decided this was an acceptable tradeoff.

####Dependencies

**ShareJS**: Server & client library to allow concurrent editing of any kind of content via OT (Operational Transform, same technology behind Google Docs). Allows multiple users to work on the same problem and concurrently edit it.

**Toastr**: JS notification library

**Bootbox**: Custom confirm and alert dialog boxes

**Bootstrap**: Responsive frontend framework. Includes CSS and JS functions built on top of jQuery.

**jQuery**: Base Javascript library. Allows easy manipulation of DOM elements.