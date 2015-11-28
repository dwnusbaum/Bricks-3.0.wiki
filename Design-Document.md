## Architecture

Remember that this is the starting point for the reader of the document. It is described in the Architecture section of the development deliverables.

## Decomposition

The next three sections give different views of the model defined in the architecture. The terminology used here is not object-oriented because not all class projects are OO. If your project is OO, feel free to use the OO terminology. This is the next level of decomposition from the architecture. It should flow from the architecture and relate the components, but not define any of the components completely. If you are extending other people's code, you need to explain how pieces relate, but do not need to detail code that you have not written or modified. That's what the next two sections do!

### Modules

* Pair Selection
* Pair Editor
* Admin Matrix
* Pair Programing Server

### Processes

Explain why the share server is separate from the bricks web server.

### Data

The main data model we added is "pairs". Pairs are groups of users who are working together to complete a specific problem that the administrator has marked to be a paired programming problem. The model consists of a reference to the specific problem, a unique ID used for to create unique instances of the code editor for each pair, and an array of user onyens that are in the pair.

(see detailed data definitions for more detailed look at pairs)

## TODO: Detailed module definitions

**Acorn.js**: external js parser

**Pnut.js**: extracts style facts for style grading

**Qunit**: Qunit API external unit testing framework for Pnut

**Admin.js**: Controls the display for the admin pages. Reads from the database to create displays for the user.  Writes to the database to create new entries and edit existing ones.

*fillProblemEdit(problem): fills in problem edit form with passed problem
*emptyProblem(): removes all problem information from problem display
*fillProblemDisplay(problem): fills in information display on problem view with info from passed problem
*getStudentResults(problem): fills in student results table for given problem
*updateProblemProgressBar(): updates the problem progress bar and functionality/style indicators for the current problem
*problemCorrect(user, problem, student, totalStudents): fills in information of a particular student for the results table on the problem view
*getStudentList(): fills in general view students list
*getSubmission(submission, user, problem): fills in information for a given submission on the submission view
*getIndividual(user, refresh): fills in individual student’s information for student view. if given student’s information is already loaded, it will reload the information only if refresh = true
getIndividualNone(onyen): generates error message returned when user searches for an onyen that is not in the database
*reloadFolders(): reloads the navigable folder list on the left side
*addFolder(folder): adds folder to the navigable folder list on the left side
*addProblemToAccordian(problem, folderName): adds problem to its proper folder in the navigable folder list on the left side
*reloadSortableFolders(): changes the navigable folders on the left side to sortable folders on the left side
*loadUsers(): loads interface for editing who is an admin

**Index.js**: Controls the display for the student view pages.  Reads from the database to display existing problem and submission information. Writes to the database when users create new Submissions.

*addProblemToAccordian(): Appends each problem to the correct folder.
*correct(): inserts a Twitter Bootstrap green checkmark into the element.
*wrong(): inserts a Twitter Bootstrap red x’s into the element.
*inProgress(): inserts a Twitter Bootstrap red minus into the element.
*addFolder(): Appends folders to the left menu.
*addProbInfo(): Loads problem view on the right side of the interface when a student clicks a problem from the menu bar.
*addSubmission(): Sends code from codemirror to be graded and updates the score box in the user interface based on the result.
*resizeWindow(): Runs when window size changes and adjusts the heights/widths of various page elements.
*foldersReload(): Reloads the folders when student submits code.

**Paired Programming**
* Pair Selection
* Pair Editor
* Admin Matrix
* Pair Programing Server

## Detailed data definitions
#### User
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

This is the place to document any decisions that you made that effected the overall design of the system that you have been capturing on your website. Any dependencies that the application has should be explicitly stated here and the reason for that dependency explained. Decisions about things that you chose not to do are as important as those that you chose to do.

In addition, consider this the repository of any other information that will be helpful to the next developer.

Consider this the one document that survives for the developer. It should include references to the other formal deliverables: the functional spec, user manuals, and the test plan, as well a pointer to the code repository.