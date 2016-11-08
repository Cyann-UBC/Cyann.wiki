| Route                                                                        | HTTP Verb | Body Param       | Description                    |
|------------------------------------------------------------------------------|-----------|------------------|--------------------------------|
| /api/courses/{:courseId}/posts/{:postId}/comments                            | GET       | userId           |  Retrieves all comments        |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}               | GET       | userId           |  Retrieve comment by its ID    |
| /api/courses/{:courseId}/posts/{:postId}/comments                            | POST      | userId, content  |  Create comment                |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}               | PUT       | userId, content  |  Edit comment                  |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}               | DELETE    | userId           |  Delete comment                |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}/setAsAnswer   | PUT       | userId           |  Set comment as Answer         |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}/unsetAsAnswer | PUT       | userId           |  Unset comment as Answer       |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}/upvote        | PUT       | userId           |  Upvote comment                |
| /api/courses/{:courseId}/posts/{:postId}/comments/{:commentId}/resetVote     | PUT       | userId           |  Reset vote for comment        |
