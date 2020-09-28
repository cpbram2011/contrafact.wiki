


# songs

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| artist      | string    | not null, indexed     |
| uploader_id | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


uploader id references users

belongs to uploader_id (referencing users)

has many likes, 
         comments

foreign key: uploader_id

***

# playsongs

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| playlist_id | integer   | not null, indexed     |
| song_id     | integer   | not null, indexed     |

Joins table for songs and playlists
foreign keys: playlist_id, song_id
***

# playlists

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

belongs to author

has many songs,
         likes,
         comments
         
foreign key: author_id
***


# users

| Column Name    | Data Type | Details                        |
|-------------   |----------:|--------------------------------|
| id             | integer   | not null, primary key          |
| username       | string    | not null, indexed, unique true |
| email          | string    | not null, indexed, unique true |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |
| session_token  | string    | not null, indexed, unique true |
| password_digest| string    | not null                       |

has many uploaded_songs,
         liked_songs,
         comments


***
***
# Bonus
# likes

| Column Name | Data Type | Details                                |
|-------------|----------:|----------------------------------------|
| id          | integer   | not null, primary key                  |
| user_id     | int       | not null, unique [user_id, song_id]    |
| song_id     | int       | not null, unique [user_id, song_id]    |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

user_id references users
song_id references songs

belongs to user,
           song,
           

***


# comments

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| user_id     | int       | not null, indexed     |
| song_id     | int       | not null, indexed     |
| parent_id   | int       |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

belongs to user,
           song,
           (parent comment)

has many child comments

