Welcome to the AA-fullstackProject1 wiki!

Database Schema: ![](https://github.com/manyuanhuahua/AA-fullstackProject1/blob/main/schema.png)

Redux State Shape
`store = {
    session: {},
    songDetail: {
        songId: {
                songData,
                user: {userData of author},
                album: {
                    albumData,
                    user: {userData of author}
                }
                comments: {
                    commentId: {
                            commentData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allAlbums: {
        albumId: {
            albumData,
            user: {userData of author}
        },
        optionalOrderedList: []
    }
}`

Feature List:
* Feature: Songs CRUD - Required 1st feature with Full CRUD
* Feature: Playlists