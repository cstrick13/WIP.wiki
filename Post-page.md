### Prerequisites
- node.js
- angular
- django

### Post Page
The Post Page is a dedicated page used to display individual posts. At its bare core, it is a template to structure and format posts from the Django database to the frontend. This page is not intended to be used independently without the Django database, it will load nothing if the database is not on and active.
 
### HTML Code
The code defines the HTML structure and layout for displaying the posts and its associated replies.

#### The individual post:
Renders a single post and it's content, user, timestamp, and like count.

![image](https://github.com/user-attachments/assets/268909c9-a15c-44e9-8672-430607e14f00)

#### The reply section:
Renders a list of replies (filtered by a predefined list) associated with the post.

![image](https://github.com/user-attachments/assets/1959adb4-e477-493f-b4cc-430d8ec9ea1b)

### Javascript Code
#### ngOnInit
Function that runs on component (page) load up. It fetches all the posts, replies, and users from the database if it page was loaded by active routing. The active routing is the page's postId.

![image](https://github.com/user-attachments/assets/3019014a-9b3b-410b-8c23-8df5126a836c)

#### fetchPosts
Function that "fetches" all the post from the Django database. The getAllPosts function is referenced from sharedService.ts located in the root of the project files. That function (getAllPosts), retrieves all the posts from post url in django database. The fetchPosts function take those responses (posts) and puts them into function getPost to filter out all the posts.

![image](https://github.com/user-attachments/assets/612f6122-b510-41ae-9250-598878ff2329)

![image](https://github.com/user-attachments/assets/8f91f866-23c8-4c5d-9714-0e3e50aec482)

#### getPost
Function that filters the list of posts to find one that matches the passed postId given at initialization. 

![image](https://github.com/user-attachments/assets/fa547487-21d0-4f40-8d23-dc0c4820827b)

#### fetchReplies
Function that "fetches" all the replies from the Django database. The getAllReplies function is referenced from sharedService.ts located in the root of the project files. That function (getAllReplies), retrieves all the replies from replies url in django database. The fetchReplies function take those responses (replies) and filters them to those that belong to the postId. It then maps the usernames to the replies since the django database do not have the two together.

![image](https://github.com/user-attachments/assets/f508fa71-f581-4224-8b1d-17f27bf67f7d)

![image](https://github.com/user-attachments/assets/e49eecca-a44e-483a-9b74-b28b55d9c0ec)

#### fetchUsers
Function that "fetches" all the users from the Django database. The getAllUsers function is referenced from sharedService.ts located in the root of the project files. That function (getAllUsers), retrieves all users from users url in django database. The fetchUsers function take those responses (users) and maps the usernames to the replies since the django database do have two and two together. It then maps the usernames to the replies since the django database do not have the two together.

![image](https://github.com/user-attachments/assets/d272d045-0165-4804-941e-afc4cfe11ea9)

![image](https://github.com/user-attachments/assets/8e3cd564-8db5-420f-a275-b2f537aafc15)

#### mapUsernamesToReplies
Function that maps the username of each user to corresponding replies in the filteredReplies array based on the userid.

![image](https://github.com/user-attachments/assets/e87579fe-7fb8-4aea-97f9-1733911ed8e3)





