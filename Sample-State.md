Sample State

***




    entities: {
        songs: {
            1: {
                id: 1,
                name: "Sonatina in A min",
                url: "http://asdf...",
                artist: 'Federico Torroba',
                playlistId: [34, 32, 4],
                likerIds: [14,32],
                commentIds: []
            },
             2: {
                id: 2,
                name: "Sonatina in B Maj",
                url: "http://bsdf...",
                artist: 'Francis Tortellini',
                playlistId: [4],
                likerIds: [50],
                commentIds: [32, 34, 37, 42, 80]
            },
             3: {
                id: 3,
                name: "Sonatina in C Lyd",
                url: "http://csdf...",
                artistId: 88,
                playlistId: 'Frank Furt',
                likerIds: [5],
                commentIds: [123]
            }, ...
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
                email: 'piamonman@yahool.com',
                songIds: [1,4],
                playlistIds; : [3],
                commentIds: [],
                likedSongIds: [34,202,3,1,55]
            },...
        }

        comments: {
            1: {
                id: 1,
                body: "lorem ip",
                songId: 3,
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
