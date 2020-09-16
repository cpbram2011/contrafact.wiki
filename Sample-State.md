Sample State

***




    entities: {
        songs: {
            1: {
                id: 1,
                name: "Sonatina in A min",
                url: "http://asdf...",
                artistId: 13,
                playlistId: 42,
                likerIds: [14,32],
                commenterIds: []
            },...
        }

        playlist:{
            42: {
                id: 42,
                name: "Best of Spanish Guitar",
                songsId: [1,123,87]
            },...
        }

        users: {
            13: {
                id: 13,
                username: "billseven8",
                songIds: [1,4],
                commentIds: [],
                likedSongIds: [34,202,3,1,55]
            },...
        }

        comments: {
            1: {
                id: 1,
                body: "lorem ip",
                authorId: 1,
                parentId: 0,
            }

            2: {
                id: 2,
                body: "^^ lol",
                authorId: 3,
                parentId: 1,
            },...
        }
    }
