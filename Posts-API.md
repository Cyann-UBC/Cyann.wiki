| Route                                                   | HTTP Verb | Description                                         |
|---------------------------------------------------------|-----------|-----------------------------------------------------|
| /api/courses/:courseId/posts                            | GET       | Get all posts in a specific course given courseId   |
| /api/courses/:courseId/posts/:postId                    | GET       | Get a specific post in a specific course            |
| /api/courses/:courseId/users/:userId/posts              | POST      | Create a post in a course and reference a user      |
| /api/courses/:courseId/posts/:postId                    | PUT       | Update a post by courseId and postId                |
| /api/courses/:courseId/users/:userId/posts/:postId      | DELETE    | Delete a post by Id and unreference the creator     |
| /api/courses/:courseId/posts/                           | DELETE    | Delete all posts in a specific course               |