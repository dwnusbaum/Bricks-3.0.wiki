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

The data for the project is stored in MongoDB

The main data model we added is "pairs". Pairs are groups of users who are working together to complete a specific problem that the administrator has marked to be a paired programming problem. The model consists of a reference to the specific problem, a unique ID used for to create unique instances of the code editor for each pair, and an array of user onyens that are in the pair.

## TODO: Detailed module definitions

* Pair Selection
* Pair Editor
* Admin Matrix
* Pair Programing Server

## Detailed data definitions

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