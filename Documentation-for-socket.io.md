## Client to server
`votes_changed`: sends a `voteDeltas` **object**, e.g.
```json
{
  "movie_id_1": 1,
  "movie_id_2": 3,
  "movie_id_3": -1,
}
```
`voteDeltas` contains the votes for all of the movies that the **client user has just voted for** as part of this vote.

## Server to client
`setup`: sends a `nightInfo` **object**, e.g.
```json
{
  "votingSystem": "multi-vote",
  "movies": [
    {
      "id": "movie_id_1",
      "name": "movie_name_1",
      "votes": {
        "user_id_2": 3,
        "user_id_1": 1
      }
    },
    {
      "id": "movie_id_2",
      "name": "movie_name_2",
      "votes": {
        "user_id_3": 2
      }
    },
    {
      "id": "movie_id_3",
      "name": "movie_name_3",
      "votes": {}
    }
  ]
}
```

`votes_changed`: sends a `newVotes` **object**, e.g.
```json
{
  "movie_id_1": {
    "user_id_2": 3,
    "user_id_1": 1
  },
  "movie_id_2": {
    "user_id_3": 2
  },
  "movie_id_3": {}
}
```
`newVotes` contains the votes for **all** of the movies for **all** users.