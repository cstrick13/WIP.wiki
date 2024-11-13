# Overview
The HomeComponent in this Angular project manages the display and functionality of the main "Home" page. It is responsible for fetching and displaying user posts, managing user authentication, and allowing users to create new posts with optional media attachments. It integrates Firebase for authentication and Firestore for user data and interacts with a Django backend for handling posts and likes through a shared service.


`
![image](https://github.com/user-attachments/assets/e5a31fae-59eb-448b-b36c-a95e339d7cd0)


Handles file selection for posts.
Converts the selected file to a base64 string, stored in the selected file.
Firestore media is encoded in base64 because we didn't pay for a plan for the cloud Firestore

![image](https://github.com/user-attachments/assets/d13dd671-8efe-4007-9c22-2c7090d830e7)
I also added the ability to like posts and they are appended to the post through API put request
