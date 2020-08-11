## `users`
| **column name** | **data type** | **details** |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `questions`
| **column name** | **data type** | **details** |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `responses`
| **column name** | **data type** | **details** |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `upvote`
| **column name** | **data type** | **details** |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |
| `post_id` | datetime | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `downvote`
| **column name** | **data type** | **details** |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |
| `post_id` | datetime | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |