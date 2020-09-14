


# Songs

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| track       | string    | not null              |
| artist_id   | integer   | not null              |
| uploader_id | integer   | not null              |
| album_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


belongs to uploader_id and artist_id (referencing users)

album_id references albums
has many likes, 
         comments




***

# Albums

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| date        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

has one artist

has many songs,
         likes,
         comments
         

***


# Users

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null, unique true |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

has many authored_songs, 
         uploaded_songs,
         liked_songs,
         comments


***

# Likes

| Column Name | Data Type | Details                                |
|-------------|----------:|----------------------------------------|
| id          | integer   | not null, primary key                  |
| user_id     | int       | not null, unique [user_id, song_id]    |
| song_id     | int       | not null, unique [user_id, song_id]    |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

belongs to user,
           song


***


# Comments

| Column Name | Data Type | Details               |
|-------------|----------:|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| user_id     | int       | not null              |
| song_id     | int       | not null              |
| parent_id   | int       |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

belongs to user,
           song,
           (parent comment)

has many child comments