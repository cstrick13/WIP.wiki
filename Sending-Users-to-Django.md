### Why are we sending users to Django Backend
* Firestore stores the user profiles but we need to be able to run queries, filter, etc
* We decided once the user is created successfully that it would also send the profile to the Django backend through a post-request
* Now in addition to the firebase the profile is also sent to the Django backend through a function to the Firestore function it just takes the payload as a whole and sends it directly in a requests

![image](https://github.com/user-attachments/assets/6567330a-815c-46fe-a93c-b86f80780500)

### Testing and Debugging
* Start the Django server and create a user in the application there should be a new user entry in the SQLite database
* The SQLite database is more strict on their datatypes so every entry must be filled out in order for the user to be sent to the database, for example, the birthday is a type date field so you won't be able to put text in.
