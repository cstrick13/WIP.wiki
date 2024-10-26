### Prerequisite.
* node.js
* angular
* firebase
### Initial Setup
* Created Splashscreen component - includes login, register, and create user profile
* App module.ts - firebase is initialized in the app **only once**
### Firebase Console
 Group members are added as admin collaborators on the Firebase console.https://console.firebase.google.com/u/0/
 Console allows members to see users and access Firestore not important(unless adding Firestore collections)
### User Authentication
Users are authenticated through firebases built-in function
 ie. createuserwithemailandpassword these are basically prebuilt functions that take in an input and send it as a payload to the Firebase console
![image](https://github.com/user-attachments/assets/cd574705-9ac4-4c36-a578-cafe511e8696)

Functions can be found in the splashscreen.ts for reference
### Role Acess
* Through the application routing is setup to navigate to the splash screen and home screen based on if the user is logged in or not
* **Route Guarding** is preventing unauthorized users acces to certain pages by directly accessing the path
* AuthGuard component is made to detect if a user is verified and can be attached to route paths
![image](https://github.com/user-attachments/assets/a2055c58-ae37-4165-9da7-6c85e5963fdc)
### Profile Creation & Firestore
* Follwoing the user creation: users are given a list of preferences that are attached to there specific profile in a json array
* We utilize Firestor which is firebase's cloud storage by calling a function for _doc refs__ 
* Firestor functions off of colections in the database essentialy we created a user collection and eveyr entry passes the users id,name
,email,password,and then various additional data as a payload sent to the firestore
![image](https://github.com/user-attachments/assets/7ff18ba2-642f-4ba5-a479-978528aa86be)

### Testing and Debugging
If someone wants to test the authentication they can open the console log and see if creating a user is verified or logging in works.If not they can directy check the firebase console for any new user entries

