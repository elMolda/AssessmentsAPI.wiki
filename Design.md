# Assessments API Design


### Entity Relationship Diagram

![ERD](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/ERD%20Diagram.png)

For better visualization of the diagram go to [ERD Diagram](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/ERD%20Diagram.png)

The Users table stores basic users data. Mail is used as primary key in order to let only one email be used by a user and also to associate the assessments a user takes with its corresponding email.

The Assessments table stores assessments data. References the user email corresponding with the assessment from the user table.
Holds the unique key of assessment, which in production environment should be assigned by the database it self and also be the primary key of the table, in order to optimize storage space used and take advantage of indexing.
Start and end times are required in every row of the table, app logic sets this times.
End time stores the time when the user answered the last question and finishes the assessment.

Questions table stores questions data. Aside from the text of the question itself has the binary/boolean field is open, to validate if a question has answers stored or not.

Answers table stores answers to closed questions. References the question associated with the answer. Stores if the answer is correct for the given question in the binary/boolean field is correct, which enables test scoring.
Text answer is stored as blob given that it could contain data types other than text.

AssessmentsXQuestion relates an assessment with its questions. The assessment key and the question id reference entries in the corresponding tables. App logic selects the questions randomly for each assessment.
References the answers table with user answer closed, this way a user can select only one answer to a closed question.
The user answer closed stores the user answer to an open question, which can be text or other type.
Has the question number field, to indicate question number in corresponding assessment.
This two last fields can be null since question type is not stored in this table, App logic manages this.


### Class Diagram

![Class Diagram](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/Class%20Diagram.png)

For better visualization go to [Class Diagram](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/Class%20Diagram.png)

The app is divided in 4 packages
1. Controllers
2. Database access
3. Entities/Models/Sidecar
4. Utils
app.py is the main controller of the app. It associates request endpoints with methods to build responses corresponding to specific requests. Each method makes appropriate calls to a Controller in order to handle business logic. 

Controllers handle app logic, they make calls to specific Database access classes to make CRUD operations on the DB.
Database access classes use prepared statements to interact with the DB. This way no overhead is added, as opposed to the case of using ORM or ODM.

The Entities are the data classes known by all the components of the system. Entities are related with DB tables. Each entity defines the toJson() method in order to serialize the object in Json formart correctly.

Utils are classes that make specific tasks of general validation. Utils are used by app.py in order to define if make or not a call to a controller, which would result in unnecessary processing/database querying.

This way of design allows a separation of concerns and applies the Single Responsibility Principle. Each class is so specific that testing or refactoring is made easy. Components interact with each other exchanging only row data/Entities, and not by operations which aims decoupling. Adding or removing functionality is not a hard task, since doing so implies creating or deleting classes, having no effect in the global system.