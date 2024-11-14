### Prerequisites
- node.js
- angular
- django

### Search Bar
The Search Bar is part of the right-sidebar component. It deals with providing the user the ability to search through the Django backend through the frontend. It is not intended to be used independently without the Django database since it will be loading nothing without it active.

### HTML Code
The search is split into two parts: users and posts

#### Users
It gets all the users from usersSearch (from the javascript) and makes a new dropdown item for each. It only shows 5 dropdown item because of the slice. Clicking on the item will redirect users to the selected user's profile page by passing the active routing userid to the template user profile page.

#### Posts
It gets all the posts from postsSearch (from the javascript) and makes a new dropdown item for each. It only shows 5 dropdown item because of the slice. Clicking on the item will redirect users to the selected post's page by passing the active routing postid to the template post page.

![image](https://github.com/user-attachments/assets/3b8a6494-af9e-408f-9422-3b1db0c59679)

### Javascript Code

#### ngOnInit
Function that runs on component (page) load up. It fetches all the users and posts from the database.

#### fetchUsers
Function that "fetches" all the users from the Django database. The getAllUsers function is referenced from sharedService.ts located in the root of the project files. That function (getAllUsers), retrieves all users from users url in django database. The fetchUsers function take those responses (users) and stores them in users[].

#### fetchPosts
Function that "fetches" all the posts from the Django database. The getAllPosts function is referenced from sharedService.ts located in the root of the project files. That function (getAllPosts), retrieves all posts from posts url in django database. The fetchPosts function take those responses (posts) and stores them in posts[].

#### onKeydown
Function that activates whenever a key is pressed on the website while the search bar is active. It filters the users[] and posts[] array to show only the most relevant ones and save them into new usersSearch[] and postsSearch[] arrays for the HTML.

![image](https://github.com/user-attachments/assets/3c9e77f5-05dc-48e0-9776-a1e3f3de3a76)

![image](https://github.com/user-attachments/assets/09a88e95-5130-4176-872e-c66cc8e7856e)


