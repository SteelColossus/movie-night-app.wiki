## Client to server
`user_token`: sends a `userToken` **int**, e.g. `151417843`

`new_user`: sends a `nightInfo` **object**, e.g.
```json
{
  "token":151417843,
  "username":"Will"
}
```

`host_night`: sends a `nightInfo` **object**, e.g.
```json
{
  "name":"Our Movie Night",
  "votingSystem":"Multi Vote"
}
```

`movie_search`: sends a `suggestion` **string**, e.g. `"Movie"`

`movie_chosen`: sends a `movieId` **string**, e.g. `"tt0057413"`  
Note this ID is currently directly from IMDB via the OMDB API.

`votes_changed`: sends a `voteDeltas` **object**, e.g.
```json
{
  "tt0057413":1,
  "tt2557478":-1
}
```
`voteDeltas` contains the votes for all of the movies that the **client user has just voted for** as part of this vote.

`close_suggestions`: sends no data

`close_voting`: sends no data

`new_round`: sends no data

`end_night`: sends no data

## Server to client
`request_user_token`: sends no data

`request_new_user`: sends no data

`request_new_username`: sends no data

Some of these requests use parts of the `nightInfo` object, e.g. which looks like
```json
{
  "name":"Our Movie Night",
  "votingSystem":"Multi Vote",
  "movies":[
    {
      "id":"tt0057413",
      "title":"The Pink Panther",
      "year":"1963",
      "runtime":"115 min",
      "genre":"Comedy, Crime, Romance",
      "plot":"The bumbling Inspector Clouseau travels to Rome to catch a notorious jewel thief known as \"The Phantom\" before he conducts his most daring heist yet: a princess' priceless diamond with one slight imperfection, known as \"The Pink Panther\".",
      "rating":"7.2",
      "awards":"Nominated for 1 Oscar. Another 2 wins & 6 nominations.",
      "suggester":151417843,
      "votes":{
        "151417843":1,
        "2540052311":1
      }
    },
    {
      "id":"tt2557478",
      "title":"Pacific Rim: Uprising",
      "year":"2018",
      "runtime":"111 min",
      "genre":"Action, Adventure, Sci-Fi",
      "plot":"Jake Pentecost, son of Stacker Pentecost, reunites with Mako Mori to lead a new generation of Jaeger pilots, including rival Lambert and 15-year-old hacker Amara, against a new Kaiju threat.",
      "rating":"5.6",
      "awards":"N/A",
      "suggester":2540052311,
      "votes":{
        "2540052311":1
      }
    }
  ],
  "winner":{
    "title":"The Pink Panther",
    "votes":2
  }
}
```

`new_phase`: sends a `phaseInfo` **object**, e.g. 
```json
{
  "name":"results",
  "isHost":true,
  "username":"Will",
  "data":{}
}
```
What `data` contains depends on the phase that is being moved to (TBC)

`movie_search_results`: sends a `movieResults` **object**, e.g.
```json
{
  "success":true,
  "results":[
    {
      "id":"tt1490017",
      "title":"The Lego Movie",
      "year":"2014"
    },
    {
      "id":"tt0462538",
      "title":"The Simpsons Movie",
      "year":"2007"
    },
    {
      "id":"tt0175142",
      "title":"Scary Movie",
      "year":"2000"
    },
    {
      "id":"tt0257106",
      "title":"Scary Movie 2",
      "year":"2001"
    },
    {
      "id":"tt0306047",
      "title":"Scary Movie 3",
      "year":"2003"
    },
    {
      "id":"tt0389790",
      "title":"Bee Movie",
      "year":"2007"
    },
    {
      "id":"tt4116284",
      "title":"The Lego Batman Movie",
      "year":"2017"
    },
    {
      "id":"tt0362120",
      "title":"Scary Movie 4",
      "year":"2006"
    },
    {
      "id":"tt0799949",
      "title":"Epic Movie",
      "year":"2007"
    },
    {
      "id":"tt1333125",
      "title":"Movie 43",
      "year":"2013"
    }
  ]
}
```

`movie_suggestions`: sends a `setupInfo` **object**, e.g.
```json
{
  "isHost":false,
  "movies":[
    {
      "id":"tt0057413",
      "title":"The Pink Panther",
      "year":"1963",
      "runtime":"115 min",
      "genre":"Comedy, Crime, Romance",
      "plot":"The bumbling Inspector Clouseau travels to Rome to catch a notorious jewel thief known as \"The Phantom\" before he conducts his most daring heist yet: a princess' priceless diamond with one slight imperfection, known as \"The Pink Panther\".",
      "rating":"7.2",
      "awards":"Nominated for 1 Oscar. Another 2 wins & 6 nominations.",
      "suggester":151417843,
      "votes":{
        "151417843":1,
        "2540052311":1
      }
    },
    {
      "id":"tt2557478",
      "title":"Pacific Rim: Uprising",
      "year":"2018",
      "runtime":"111 min",
      "genre":"Action, Adventure, Sci-Fi",
      "plot":"Jake Pentecost, son of Stacker Pentecost, reunites with Mako Mori to lead a new generation of Jaeger pilots, including rival Lambert and 15-year-old hacker Amara, against a new Kaiju threat.",
      "rating":"5.6",
      "awards":"N/A",
      "suggester":2540052311,
      "votes":{
        "2540052311":1
      }
    }
  ]
}
```

`new_movie`: sends a `movie` **object**, e.g.
```json
{
  "id":"tt0057413",
  "title":"The Pink Panther",
  "year":"1963",
  "runtime":"115 min",
  "genre":"Comedy, Crime, Romance",
  "plot":"The bumbling Inspector Clouseau travels to Rome to catch a notorious jewel thief known as \"The Phantom\" before he conducts his most daring heist yet: a princess' priceless diamond with one slight imperfection, known as \"The Pink Panther\".",
  "rating":"7.2",
  "awards":"Nominated for 1 Oscar. Another 2 wins & 6 nominations.",
  "suggester":151417843,
  "votes":{
    "151417843":1,
    "2540052311":1
  }
}
```

`votes_changed`: sends a `newVotes` **object**, e.g.
```json
{
  "tt0057413":{
    "151417843":1,
    "2540052311":1
  },
  "tt2557478":{
    "2540052311":1
  }
}
```
`newVotes` contains the votes for **all** of the movies for **all** users.