| Route                                             | HTTP Verb | Description                                               |
|---------------------------------------------------|-----------|-----------------------------------------------------------|
| /api/courses                                      | GET       | Get all courses                                           |
| /api/courses/users                                | GET       | Get all users in a course                                 |
| /api/courses/:courseName                          | GET       | Get a course by courseName                                |
| /api/courses/:courseId                            | GET       | Get a course by courseId                                  |
| /api/courses                                      | POST      | Create a course                                           |
| /api/courses/addUser/:courseId                    | PUT       | Add a user to a course