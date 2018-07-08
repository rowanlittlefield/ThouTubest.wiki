# Database Schema
## `users`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed|
|`email`|string|not null, indexed, unique|
|`image_url`|string|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `videos`
|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`description`|text|not null|
|`video_url`|string|not null|
|`thumbnail_url`|string|not null|
|`views`|integer|default 0|
|`length`|integer|allow null|
|`uploader_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `index` on `uploader_id`
* `uploader_id` references `users`

## `comments`
|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`body`|text|not null|
|`video_id`|integer|not null, indexed, foreign key|
|`parent_comment_id`|integer|indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `video_id` references `videos`
* `parent_comment_id` references `comments`
* index on `user_id`
* index on `video_id`
* index on `parent_comment_id` (can be null)

## Bonus `likes`
|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`likable_id`|integer| not null, indexed, foreign key (polymorphic on comments, videos)|
|`likable_type`|string|not null, indexed, must be included in `['comment', 'video']`|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references users
* `likeable_id` references comments or videos (polymorphic)
* `likable_type` must be either `'comment'` or `'video'`
* index on `[:video_id, :user_id], unique: true`
* index on `[:likable_type, :likable_id]`

## Bonus `dislikes` 
(Same as `likes`)