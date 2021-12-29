# `users`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email`
* `has_many reviews`
* index on `session_token`


# `relationships`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `relationship_type` | string | not null |
| `relationship_definition` | string | not null |
| `average rating`| float | not null |

* akin to "book" 
* index on `relationship_type, unique:true`
* `has many reviews`
* joins `id` on reviews `relationship_type`

# `reviews`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `reviewer_id` | integer | not null |
| `relationship_type` | integer | not null |
| `name` | string | not null |
| `rating` | integer | not null |
| `review` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* joins `reviewer_id` to `user.id`
* joins `relationship_type` to `relationships.id`
* index on `reviewer_id`

# `friends`
| Column Name | Data Type | Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `friender_id` | integer | not null |
| `friend_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `friend_id`
* index on `friender_id`

(tables from https://www.tablesgenerator.com/markdown_tables) 



