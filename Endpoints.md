Endpoints Documentation

1. getRelevantFeed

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

2. getFollowingFeed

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