# Tables
### `users`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `username`   | string        | index, not null, unique |
| `user_tag`   | string        | not null, min: 4 |
| `status`   | string        | not null, inclusion: { online, do not disturb, away, offline }|
| `email`   | string        | unique, index, not null, unique |
| `password_digest`   | string        | not null |
| `session_token`   | string        | unique, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* password should have a minimum length of 8, and include at least one uppercase character and a special character 
* password cannot be the same as your username 
* index on `username`, `email`, `session_token`,  `unique: true`
* `has_many`: 
  * `friended_users`
  * `server_memberships`
  * `owned_servers`
  * `authored_messaged`
  * `reacted_messages`
  * `participated_conversations`
  * `blocked_users`
  * `roles_on_servers`
  * `reactions_to_messages`

***

### `conversations`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `title`      | string       | index, not null |
| `creator_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `creator_id`, `title`
* `creator_id` references `users`
* `belongs_to`:
  * `creator`
* `has_many`:
  * `conversants`
  * `messages`
  * `pinned_messages`

***

### `messages` 
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `creator_id`      | integer       | foreign key, index, not null |
| `message_location_id`      | integer       | foreign key, index, not null |
| `replied_messaged_id`      | integer       | foreign key, index, optional |
| `content`      | string       | not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `creator_id`, `message_location_id`
* `creator_id` references `users`, `message_location_id` references either `conversations` or `channels`, `replied_message_id` references `messages`, and is optional
* `belongs_to`
  * `creator`
  * `message_location`
  * `replied_message`, `optional`
* `has_many`
  * `reactions`
  * `pins`

***

### `servers`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `owner_id`   | integer        | foreign key, index , not null |
| `name`   | string        | index, min: 3 |
| `is_public`   | boolean        | unique, index, not null, unique |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `owner_id`, `name`
* `owner_id` references `users`
* `belongs_to`:
  * `owner`
* `has_many`: 
  * `channels`
  * `moderators`
  * `members`
  * `messages` 
  * `roles`
  * `server_reactions`

***

### `channels`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `name`      | string       | index, not null |
| `server_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `server_id`, `name`
* `server_id` references `servers`
* `belongs_to`:
  * `server`
* `has_many`:
  * `messages`
  * `pinned_messages`

***

### `roles`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `name`      | string       | index, not null |
| `color` | string | not null |
| `server_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `server_id`, `name`
* `server_id` references `servers`
* `belongs_to`:
  * `server`
* `has_many`:
  * `enrolled_users`

***

### `reactions`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `name`      | string       | index, not null |
| `image_url` | string | not null |
| `server_id`      | integer       | foreign key, index, optional |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `server_id`, `name`
* `server_id` references `servers`, and is optional
* `belongs_to`:
  * `server` (optional)
* `has_many`:
  * `reacted_messages`

***
# Join Tables
### `conversation_participants`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `participant_id`      | integer       | foreign key, index, not null |
| `conversation_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `participant_id`, `conversation_id`
* `participant_id` references `users`, `conversation_id` references `conversations`
* `belongs_to`:
  * `participant`
  * `conversation`

***

### `friendships`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `user_id`      | integer       | foreign key, index, not null |
| `friend_id`      | integer       | foreign key, index, not null |
| `status`      | string       | not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
*  index on `user_id`, `friend_id`
* `status` indicates if a friendship request is outgoing, incoming, or resolved 
* `user_id` and `friend_id` references `users`
* `belongs_to`: 
  * `friend`
  * `friendee`

***

### `server_memberships`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `user_id`      | integer       | foreign key, index, not null |
| `server_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `user_id` and `server_id`
* `server_id` references `servers`, `user_id` references `users`
* `belongs_to`: 
  * `user`
  * `server`

***

### `blocked_users`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `user_id`      | integer       | foreign key, index, not null |
| `blockee_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* `user_id` and `blockee_id` references `users`
* `belongs_to`: 
  * `blocker`
  * `blockee`

***

### `pinned_messages`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `message_id`      | integer       | foreign key, index, not null |
| `pin_location_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `message_id`, `pin_location_id`
* `message_id` references `messages`, `pin_location_id` is polymorphic and references either `conversations` or `channels`
* `belongs_to`: 
  * `message`
  * `pin_location`

***


### `reactions_on_messages`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `message_id`      | integer       | foreign key, index, not null |
| `reactor_id` | integer | foreign key, index, not null |
| `reaction_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `message_id`, `reactor_id`, `reaction_id`
* `message_id` references `messages`, `reactor_id` references `users`, `reaction_id` references `reactions`
* `belongs_to`: 
  * `message`
  * `reactor`
  * `reaction`

***

