


# songs

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| track_url   | string    | not null              |
| artist      | string    | not null, indexed     |
| uploader_id | integer   | not null, indexed     |
| playlist_id | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

playlist_id references playlists
uploader id references users

belongs to uploader_id and artist_id (referencing users
has many likes, 
         comments




***

# playlists

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

has one author

has many songs,
         likes,
         comments
         

***


# users

| Column Name    | Data Type | Details               |
|-------------   |----------:|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique true |
| email          | string    | not null, unique true |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
| session_token  | string    | not null, unique true |
| password_digest| string    | not null              |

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
           song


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