## getRelevantFeed

Description:

The getRelevantFeed endpoint provides a feed of posts tailored to a user’s specific interests. When a user makes a POST request to this endpoint, the system retrieves their selected interests and filters posts based on tags matching those preferences.

Method:

POST

Endpoint:

/api/getRelevantFeed

Request Body:

	•	userid (string): The ID of the user requesting the feed.

Example:

{
  "userid": "12345"
}

Response:

Returns a JSON array of posts matching the user’s interests.

	•	200 OK: A list of posts matching the user’s selected interests.
	•	400 Bad Request: If the request is not a POST request.

Example Response:

[
  {
    "post_id": 1,
    "title": "Learning AI",
    "content": "An introduction to AI",
    "tags": ["AI", "Machine Learning"],
    ...
  },
  ...
]

Logic:

	1.	The endpoint parses the userid from the JSON request.
	2.	It retrieves the user’s selected interests from the User model.
	3.	All posts are retrieved, and then filtered to only include posts with tags matching any of the user’s selected interests.
	4.	The filtered posts are serialized and returned in JSON format.

Error Handling:

If the request method is not POST, the endpoint returns:

"Failed to Get. Not POST."

## getFollowingFeed

Description:

The getFollowingFeed endpoint provides a feed of posts from users that the requester is following. A POST request to this endpoint retrieves posts from all users the specified user follows.

Method:

POST

Endpoint:

/api/getFollowingFeed

Request Body:

	•	userid (string): The ID of the user requesting the feed.

Example:

{
  "userid": "12345"
}

Response:

Returns a JSON array of posts created by users that the requesting user follows.

	•	200 OK: A list of posts from users the requester follows.
	•	400 Bad Request: If the request is not a POST request.

Example Response:

[
  {
    "post_id": 2,
    "title": "Latest Tech News",
    "content": "Updates on the latest technology trends",
    "tags": ["Technology", "News"],
    ...
  },
  ...
]

Logic:

	1.	The endpoint parses the userid from the JSON request.
	2.	It retrieves all connections where the specified user is the follower.
	3.	Using these connections, it filters posts created by followed users.
	4.	The filtered posts are serialized and returned in JSON format.

Error Handling:

If the request method is not POST, the endpoint returns:

"Failed to Get. Not POST."

These endpoints are intended to streamline feed customization by focusing on user interests and social connections, ensuring personalized and relevant content delivery.


## get-similar-users

Description: Fetches a list of up to 4 random users who share similar interests with a specified user.

Endpoint
 
/api/get-similar-users

Method

    GET

Request Body

	•	JSON body containing the following:
	•	userid: (integer) — The unique identifier of the user whose preferences will be used to find similar users.
Example:

{
    "userid": 123
}



Response

	•	Success Response (200 OK):
	•	Returns a JSON array containing up to 4 randomly selected users who have similar interests to the specified user.
Example Response:

[
    {
        "id": 124,
        "username": "user1",
        "selectedInterests": ["hiking", "photography"]
    },
    {
        "id": 125,
        "username": "user2",
        "selectedInterests": ["photography", "traveling"]
    }
]

Each user object includes:
	•	id: (integer) — The unique identifier of the user.
	•	username: (string) — The username of the user.
	•	selectedInterests: (list of strings) — The list of interests selected by the user.

	•	Error Responses:
	•	400 Bad Request: Returned when the userid is missing in the request body.
	•	Example: { "error": "User ID is required." }
	•	404 Not Found: Returned when no user with the specified userid is found.
	•	Example: { "error": "User not found." }
	•	405 Method Not Allowed: Returned when the request method is not GET.
	•	Example: { "error": "Failed to Get. Not POST." }

Implementation Details

	•	Retrieves the specified user’s preferences based on userid.
	•	Filters all users to find those with at least one matching interest with the specified user.
	•	Randomly selects up to 4 users from the filtered list.
	•	Returns the selected users’ details in JSON format.

Notes

	•	Ensure that the selectedInterests field exists for each user object to avoid iteration issues.
	•	The randomization is applied each time, so different users may appear in successive requests.

Here’s the documentation for the searchUsers and searchPosts endpoints:

## search-users

Searches for users whose usernames contain a specified search query.

Request Method

	•	GET

Request Body

	•	JSON body containing the following:
	•	search_query: (string) — A substring to search within usernames.
Example:

{
    "search_query": "john"
}



Response

	•	Success Response (200 OK):
	•	Returns a JSON array of users whose usernames contain the specified search query.
Example Response:

[
    {
        "id": 101,
        "username": "john_doe",
        "selectedInterests": ["reading", "coding"]
    },
    {
        "id": 102,
        "username": "johnny",
        "selectedInterests": ["gaming", "traveling"]
    }
]

Each user object includes:
	•	id: (integer) — The unique identifier of the user.
	•	username: (string) — The username of the user.
	•	selectedInterests: (list of strings) — The list of interests selected by the user.

	•	Error Responses:
	•	400 Bad Request: Returned if search_query is missing from the request.
	•	Example: { "error": "Search query is required." }
	•	405 Method Not Allowed: Returned if the request method is not GET.
	•	Example: { "error": "Failed to Get. Not GET." }

Notes

	•	The search is case-insensitive, and partial matches in usernames will be returned.

## search-posts

Searches for posts whose content contains a specified search query.

Request Method

	•	GET

Path Parameters

	•	None

Query Parameters

	•	None

Request Body

	•	JSON body containing the following:
	•	search_query: (string) — A substring to search within post content.
Example:

{
    "search_query": "summer"
}



Response

	•	Success Response (200 OK):
	•	Returns a JSON array of posts whose content contains the specified search query.
Example Response:

[
    {
        "id": 201,
        "content": "Enjoying the summer vibes!",
        "author": {
            "id": 101,
            "username": "jane_doe"
        }
    },
    {
        "id": 202,
        "content": "Looking forward to summer vacation!",
        "author": {
            "id": 102,
            "username": "john_smith"
        }
    }
]

Each post object includes:
	•	id: (integer) — The unique identifier of the post.
	•	content: (string) — The content of the post.
	•	author: (object) — Contains information about the user who posted:
	•	id: (integer) — The user’s ID.
	•	username: (string) — The user’s username.

	•	Error Responses:
	•	400 Bad Request: Returned if search_query is missing from the request.
	•	Example: { "error": "Search query is required." }
	•	405 Method Not Allowed: Returned if the request method is not GET.
	•	Example: { "error": "Failed to Get. Not GET." }

Notes

	•	The search is case-insensitive, and partial matches in post content will be returned.

## create-replies

Creates a reply for a specified post with user content.

Request Method

	•	POST

Path Parameters

	•	None

Query Parameters

	•	None

Request Body

	•	JSON body containing the following:
	•	post_id: (integer) — The unique identifier of the post to which the reply is being added.
	•	userid: (string) — The unique identifier of the user creating the reply.
	•	content: (string) — The text content of the reply.
Example:

{
    "post_id": 29,
    "userid": "grlZYJ7E8RaDDZG7dPFDNOOhy163",
    "content": "He's right you know. Truer words have never been said."
}



Response

	•	Success Response (200 OK):
	•	Returns a JSON object confirming that the reply was successfully added.
Example Response:

{
    "success": true,
    "message": "Reply added successfully"
}


	•	Error Responses:
	•	400 Bad Request: Returned if validation of the reply data fails.
	•	Example: { "success": false, "message": "Failed to add reply", "errors": { ... } }
	•	405 Method Not Allowed: Returned if the request method is not POST.
	•	Example: { "success": false, "message": "Failed to add reply. Not a POST request" }

## get-replies-from-post

Retrieves all replies for a specified post.

Request Method

	•	GET

Path Parameters

	•	None

Query Parameters

	•	None

Request Body

	•	JSON body containing the following:
	•	post_id: (integer) — The unique identifier of the post whose replies are being requested.
Example:

{
    "post_id": 29
}



Response

	•	Success Response (200 OK):
	•	Returns a JSON array of replies associated with the specified post.
Example Response:

[
    {
        "id": 301,
        "post": 29,
        "userid": "grlZYJ7E8RaDDZG7dPFDNOOhy163",
        "content": "He's right you know. Truer words have never been said."
    },
    {
        "id": 302,
        "post": 29,
        "userid": "kfl32UIQ8K9pLJ6r5EFq6MRhq100",
        "content": "Absolutely agree!"
    }
]

Each reply object includes:
	•	id: (integer) — The unique identifier of the reply.
	•	post: (integer) — The ID of the post the reply is associated with.
	•	userid: (string) — The ID of the user who created the reply.
	•	content: (string) — The text content of the reply.

	•	Error Responses:
	•	404 Not Found: Returned if the post with the specified post_id does not exist.
	•	Example: { "error": "Post not found" }
	•	405 Method Not Allowed: Returned if the request method is not GET.
	•	Example: { "error": "Failed to Get. Not GET." }