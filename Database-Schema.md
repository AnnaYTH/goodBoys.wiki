# `users`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique:true`
* `has_many reviews`


# `relationships`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `relationship_id` | string | not null |
| `author_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* joins table for users on author_id and relationships on relationship id


# `reviews`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `rating` | integer | not null |
| `review` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


# `friends`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `friend_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

(tables from https://www.tablesgenerator.com/markdown_tables) 



