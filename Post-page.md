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
 