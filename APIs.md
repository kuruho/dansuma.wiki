Frontend (per ora sono abbozzate cosi poi eventualmente le porto su swagger)
```
/// Return the state, current song (and the id of the winner for later use)
// GET /state

{
    "song": {
        "title": "Il cielo in una stanza",
        "author": "albano",
        "id": 123
    },
    "winner_user_id": 42315,
    "ts": 123455432
}
// to do merge with {current_user: 54321}

/// Return 4 or 5 songs to choose
// GET /songlist

[
    {
        "title": "Il cielo in una stanza",
        "author": "Albano",
        "id": 123
    },
    {
        "title": "Ero io forse",
        "author": "Mina",
        "id": 123
    }
]

/// It sends the voted song and the user_is which voted the song
// POST /vote

{
    "song_id": 1234,
    "user_id": 4321
}

// response

200
```



Backend

Volumio