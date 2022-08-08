## `Users`
| column_name        | data_type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary_key |
| `emailsdfasdf`            | string    | not null, indexed, unique      |
| `password_digest`  | string    | not null                       |
| `session_token`    | string    | not null, indexed, unique      |
| `first_name`       | string    | not null, indexed              |
| `last_name`        | string    | not null, indexed              |
| `pronouns`         | string    | select from 3 choices          |
| `about`            | text      |                                |
| `location_country` | string    | not null                       |
| `location_city`    | string    | not null                       |
| `headline`         | string    |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* index on `email, unique: true` 
* index on `first_name, last_name`
* index on `session_token, unique: true`
* has many `experiences, educations, connections, posts, comments`

## `Experiences`
| column_name       | data_type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary_key |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `company`         | string    | not null                       |
| `title`           | string    | not null                       |
| `employment_type` | string    | select from 2                  |
| `location`        | string    | not null                       |
| `start_date`      | date      | not null                       |
| `end_date`        | date      |                                |
| `current_job`     | boolean   | not null, default true         |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` references `users`
* index on `user_id`
* belongs to `user`

## `Educations`
| column_name   | data_type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary_key          |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `school_name` | string    | not null                       |
| `field`       | string    |                                |
| `grade`       | integer   | between 0 and 5                |
| `activities`  | text      |                                |
| `description` | text      |                                |
| `start_date`  | date      | not null                       |
| `end_date`    | date      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* index on `user_id`
* belongs to `user`

## `Posts`
| column_name  | data_type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary_key          |
| `user_id`    | integer   | not null, indexed, foreign_key |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users` 
* index on `user_id`
* belongs to `user`

## `Comments`
| column_name         | data_type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary_key          |
| `user_id`           | integer   | not null, indexed, foreign_key |
| `post_id`           | integer   | not null, indexed, foreign_key |
| `parent_comment_id` | integer   | self-referenced foreign_key    |
| `body`              | text      | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`
* `parent_comment_id` self references `comments`
* index on `user_id, post_id, parent_comment_id`
* has one `parent_comment`

## `Connections`
| column_name  | data_type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary_key          |
| `user1_id`   | integer   | not null, indexed, foreign_key |
| `user2_id`   | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user1_id` references `users`
* `user2_id` references `users`
* index on `user1_id, user2_id`

## `Likes`
| column_name     | data_type | details                                          |
|-----------------|-----------|--------------------------------------------------|
| `id`            | integer   | not null, primary_key                            |
| `user_id`       | integer   | not null, indexed, foreign_key                   |
| `likeable_type` | string    | not null, polymorphic true                       |
| `likeable_id`   | integer   | not null, indexed, polymorphic true, foreign_key |
| `created_at`    | datetime  | not null                                         |
| `updated_at`    | datetime  | not null                                         |

* `user_id` references `users`
* `likeable_id` references `posts` or `comments`
* belongs to `post` and `comment`
* belongs to `user`