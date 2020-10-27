# API Endpoints
| Path                                         | Method   | Result                                |
|----------------------------------------------|----------|---------------------------------------|
| `/api/session`                               | `POST`   | login                                 |
| `/api/session`                               | `DELETE` | logout                                |
| `/api/users`                                 | `POST`   | create new account                    |
| `/api/problems`                              | `GET`    | return all problems                   |
| `/api/problems/<problem_id>`                 | `GET`    | return all problems                   |
| `/api/users/<user_id>/attempts`              | `GET`    | get all problems a user has attempted |
| `/api/users/<user_id>/attempts/<problem_id>` | `GET`    | get user's attempt for problem        |
| `/api/users/<user_id>/attempts/<problem_id>` | `POST`   | update/create attempt for problem     |
| `/api/users/<user_id>`                       | `GET`    | get user info for profile             |


More to come...
