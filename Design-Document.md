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

Folder: Has many associated Problems
Problem: Has one associated Folder, and many associated Submissions
Submission: Has one associated User, and one associated Problem
User: Has many associated Submissions

Describe the pairs table in the database. Also explain how it is used for pair programming.

## TODO: Detailed module definitions

For each module, you now will describe its specifics, including the interfaces, details of decomposition, and key algorithms. If this is a class, you will define its attributes and their types as well as all of the associated methods. You need to describe what functions the methods are doing and a natural language explanation of the attributes. In addition, if there are identifiable invariants, pre- or post-conditions of the methods, they should be documented here. In addition this is the place to define any of the key algorithms that you use. If you are using a standard routine or data structure (e.g., a binary tree), you do not need to do more than state that fact. You should be using a document generator like Javadoc. I do not expect anyone to be creating this section manually. A reference to the generated document is sufficient.

If you are using existing modules from other people or sources, be sure to identify all options and configurations that are set.

## Detailed data definitions

```
 problem_id: {
      type: 'integer',
    },
    document_id: {
      type: 'string',
    },
    users: {
      type: 'json',
    }
```

## Design decisions

This is the place to document any decisions that you made that effected the overall design of the system that you have been capturing on your website. Any dependencies that the application has should be explicitly stated here and the reason for that dependency explained. Decisions about things that you chose not to do are as important as those that you chose to do.

In addition, consider this the repository of any other information that will be helpful to the next developer.

Consider this the one document that survives for the developer. It should include references to the other formal deliverables: the functional spec, user manuals, and the test plan, as well a pointer to the code repository.