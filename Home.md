#MovieQuotes wiki

## Usage

To start using the gem, you should get an API Key (free). Please send an email to `juanroldan1989@gmail.com`

Setup the API Key within an initializer:

```ruby
# movie_quotes_initializer.rb

MovieQuotes.configure do |config|
  config.api_key = "abcd1234"
end
```

Then create a new filter instance like so:

```ruby
filter = MovieQuotes.new
```

and then set filters, for instance, to fetch well known movie quotes from `actors` like `Al Pacino`:

```ruby
filter.by_actor("al pacino")
```

or quotes from `charachters` like `morpheus`:

```ruby
filter.by_character("morpheus")
```

or `chain` filters to get quotes from `movies` like `Die Hard` and `actors` like `Bruce Willis`:

```ruby
filter.by_movie("die hard").by_actor("bruce willis")
```

Once applied all the filters you need, make the API call to get the quotes:

```ruby
filter.results
```

## API Methods
All methods are `chainable`, they can be applied one after another to conform the desired request.

To retrieve well known quotes from movies, API methods available so far are:

Quotes filtered by `actors`:

```ruby
filter.by_actor("bruce willis")
# or use the slug
filter.by_actor("bruce-willis")
```

Quotes filtered by `categories` (genre):

```ruby
filter.by_category("action")

# "OR" behavior when multiple categories are applied
filter.by_category(["action", "crime", "drama"])
```

Quotes filtered by `characters`:

```ruby
filter.by_character("morpheus")
```

Quotes filtered by `content` or pieces of quotes:

```ruby
filter.by_content("no spoon")
```

Quotes filtered by `movies`:

```ruby
filter.by_movie("the matrix")
```

Since results are paginated by **20** items each page, quotes can also be filtered by `page`:

```ruby
filter.by_page(1)
# or
filter.by_page("1")
```

Quotes filtered by `years`:
```ruby
filter.by_year(1999)

# "OR" behavior when multiple years are applied
filter.by_year([1999, 2005])

# "OR" behavior when multiple years are applied
filter.by_year(["1999", "2005"])
```

## Response
The response format is JSON by default. Results are provided as an array of objects with the following structure:

Filtering well known quotes by **movies** like `Die Hard` and **actors** like `Bruce Willis`:

<div align="left">
  <img src="https://i.ytimg.com/vi/YfpDSNNgYhI/hqdefault.jpg" alt="movie_quotes die hard" />
</div>

```ruby
filter = MovieQuotes.new
filter.by_movie("die hard").by_actor("bruce willis")
filter.results
=> [
  {
    "content": "Yippie-ki-yay, motherfucker!",
    "year": 1988,
    "categories": [
      "Thriller",
      "Crime",
      "Action"
    ],
    "image_large_url": "https://i.ytimg.com/vi/YfpDSNNgYhI/hqdefault.jpg",
    "image_thumb_url": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRlniyMNhCV4h8UF9zn6Lka4s-OTU_j7Br43Kp5OR7eGljOAIpDXKystfQ",
    "movie": {
      "title": "Die Hard",
      "slug": "die-hard"
    },
    "character": {
      "name": "John Mc Clane",
      "slug": "john-mc-clane"
    },
    "actor": {
      "name": "Bruce Willis",
      "slug": "bruce-willis"
    }
  }
]
```

Filtering well known quotes by **actors** like `Al Pacino`:

<div align="left">
  <img src="https://i.ytimg.com/vi/a_z4IuxAqpE/maxresdefault.jpg" alt="movie_quotes" />
</div>

```ruby
filter = MovieQuotes.new
filter.by_actor("al pacino")
# "slug" can also be used to make searches more accurate
# filter.by_actor("al-pacino")
filter.results
=> [
  {
    "content":"Keep your friends close, but your enemies closer.",
    "year":1974,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/DfHJDLoGInM/hqdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQHyFYb7t8Qoniyea8IlFDvte0hvB8wzPBQWenC8hV_oMUudfiWlAzDEXgW",
    "movie":{
      "title":"The Godfather Part Ii",
      "slug":"the-godfather-part-ii"
    },
    "character":{
      "name":"Michael Corleone",
      "slug":"michael-corleone"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  },
  {
    "content":"Say 'hello' to my little friend!",
    "year":1983,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/a_z4IuxAqpE/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiQEnHHPSvib02Te1fLCBaEyzMlkpK1Fomc7wFwu0lt6FZxv-gUavr6XeA",
    "movie":{
      "title":"Scarface",
      "slug":"scarface"
    },
    "character":{
      "name":"Tony Montana",
      "slug":"tony-montana"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  },
  {
    "content":"Attica! Attica!",
    "year":1975,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/3Bw1a_O2m48/hqdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_KsKyBtUFczLtAAQ3FbI3r6GeZcJNRQwyzIhADEBCU641nS5mKSvb7Uc7",
    "movie":{
      "title":"Dog Day Afternoon",
      "slug":"dog-day-afternoon"
    },
    "character":{
      "name":"Sonny Wortzik",
      "slug":"sonny-wortzik"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  },
  {
    "content":"I know it was you, Fredo. You broke my heart. You broke my heart.",
    "year":1974,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/DjUOBVAbGhQ/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcTmMdvXj_n5yv35xvfK1HniKaYEK6b0QE9HUxMjKmrRc2qp0GOy22OcZq8",
    "movie":{
      "title":"The Godfather: Part Ii",
      "slug":"the-godfather-part-ii-1b8f0ac8-2fee-4b93-9db7-41b101fbd6bc"
    },
    "character":{
      "name":"Michael Corleone",
      "slug":"michael-corleone"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  },
  {
    "content":"Keep your friends close, but your enemies closer.",
    "year":1974,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/DfHJDLoGInM/hqdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQHyFYb7t8Qoniyea8IlFDvte0hvB8wzPBQWenC8hV_oMUudfiWlAzDEXgW",
    "movie":{
      "title":"The Godfather: Part Ii",
      "slug":"the-godfather-part-ii-1b8f0ac8-2fee-4b93-9db7-41b101fbd6bc"
    },
    "character":{
      "name":"Michael Corleone",
      "slug":"michael-corleone"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  },
  {
    "content":"Hoo-ah!",
    "year":1992,
    "categories":[
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/7oXtISrMwVc/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRRZNSQQDNYBTI5-0m_dayn1FWFu3_zlJd4_kNKkq48yiQ62vlWUH9Nl8G7",
    "movie":{
      "title":"Scent Of A Woman",
      "slug":"scent-of-a-woman"
    },
    "character":{
      "name":"Lt. Col. Frank Slade",
      "slug":"lt-col-frank-slade"
    },
    "actor":{
      "name":"Al Pacino",
      "slug":"al-pacino"
    }
  }
]
```

Filtering well known quotes by movie **categories** like `crime` and `drama` and **years** `1976` and `1991`:

<div align="left">
  <img src="https://i.ytimg.com/vi/-QWL-FwX4t4/maxresdefault.jpg" alt="movie_quotes" />
</div>

```ruby
filter = MovieQuotes.new
filter.by_category(["crime", "drama"]).by_year([1976, 1991])
filter.results
=> [
  {
    "content":"You talkin' to me?",
    "year":1976,
    "categories":[
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/-QWL-FwX4t4/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQsrFYpPUa_qLZqvjL53JrBsWSLlfYBaC5qiXdNhDSTZZysA2U_IaK03HG3",
    "movie":{
      "title":"Taxi Driver",
      "slug":"taxi-driver"
    },
    "character":{
      "name":"Travis Bickle",
      "slug":"travis-bickle"
    },
    "actor":{
      "name":"Robert De Niro",
      "slug":"robert-de-niro"
    }
  },
  {
    "content":"A census taker once tried to test me. I ate his liver with some fava beans and a nice Chianti.",
    "year":1991,
    "categories":[
      "Thriller",
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/M1b2v_Lls3A/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQO6iO860KO8e6Qmuv_ogCKdHXdo5CgWpPioU6CF9g5FSoqbQNoXPccQJo",
    "movie":{
      "title":"The Silence Of The Lambs",
      "slug":"the-silence-of-the-lambs"
    },
    "character":{
      "name":"Dr. Hannibal Lecter",
      "slug":"dr-hannibal-lecter"
    },
    "actor":{
      "name":"Anthony Hopkins",
      "slug":"anthony-hopkins"
    }
  },
  {
    "content":"I do wish we could chat longer, but I'm having an old friend for dinner.",
    "year":1991,
    "categories":[
      "Thriller",
      "Crime",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/sbJ89LFheTs/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcRnGtsUwpoCc-5nw_zznRS2615ZafAiESSebcMbC9NoT83Mh5XvnEI0ohg",
    "movie":{
      "title":"The Silence Of The Lambs",
      "slug":"the-silence-of-the-lambs"
    },
    "character":{
      "name":"Dr. Hannibal Lecter",
      "slug":"dr-hannibal-lecter"
    },
    "actor":{
      "name":"Anthony Hopkins",
      "slug":"anthony-hopkins"
    }
  },
  {
    "content":"I'm as mad as hell, and I'm not going to take this anymore!",
    "year":1976,
    "categories":[
      "Biography",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/ZwMVMbmQBug/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcTsFCb5V4pS0taLWJwiZTDhZXD_qzzVgtmALirHoHLbicudOGFuZew-ujhH",
    "movie":{
      "title":"Network",
      "slug":"network"
    },
    "character":{
      "name":"Howard Beale",
      "slug":"howard-beale"
    },
    "actor":{
      "name":"Peter Finch",
      "slug":"peter-finch"
    }
  },
  {
    "content":"Yo, Adrian!",
    "year":1976,
    "categories":[
      "Sport",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/WgScBiXkO9Y/hqdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQF_Rd6Z3208kVy83_1LvvJsXUme4XMVQkejNadWsF4DzbIbgcyL-Z0rP4",
    "movie":{
      "title":"Rocky",
      "slug":"rocky"
    },
    "character":{
      "name":"Rocky Balboa",
      "slug":"rocky-balboa"
    },
    "actor":{
      "name":"Sylvester Stallone",
      "slug":"sylvester-stallone"
    }
  },
  {
    "content":"Follow the money.",
    "year":1976,
    "categories":[
      "History",
      "Mystery",
      "Drama"
    ],
    "image_large_url":"https://i.ytimg.com/vi/vETxuL7Ij3Q/maxresdefault.jpg",
    "image_thumb_url":"https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRc2vS39RMwLOy9tAZ7N7wih6sQ23vGcu0Q-OE2zTKworLmbANxDIG6sxo",
    "movie":{
      "title":"All The President's Men",
      "slug":"all-the-president-s-men"
    },
    "character":{
      "name":"Deep Throat",
      "slug":"deep-throat"
    },
    "actor":{
      "name":"Hal Holbrook",
      "slug":"hal-holbrook"
    }
  },
  {
    "content":"Why don't you go outside and jerk yourself a soda?",
    "year":1991,
    "categories":[
      "Family",
      "Comedy",
      "Crime"
    ],
    "image_large_url":"https://s-media-cache-ak0.pinimg.com/236x/80/3c/85/803c85322a9d28826ed645e8fb9d63d3.jpg",
    "image_thumb_url":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4Fuuxe4sCVr4kgW4AioE69z39i60EYh6Pf7AQuANWZ98mFOlM7ITy7w",
    "movie":{
      "title":"Bugsy",
      "slug":"bugsy"
    },
    "character":{
      "name":"Virginia Hill",
      "slug":"virginia-hill"
    },
    "actor":{
      "name":"Annette Bening",
      "slug":"annette-bening"
    }
  },
  {
    "content":"Does your dog bite?",
    "year":1976,
    "categories":[
      "Comedy",
      "Crime"
    ],
    "image_large_url":"https://cinemafanatic.files.wordpress.com/2010/08/pinkpantherstrikesagain.jpg",
    "image_thumb_url":"https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQFNBT4DfEJJKSfDUouaQhWWJjuoi1KmuKYFOQNFz413z5-rEwsY1acAuI",
    "movie":{
      "title":"The Pink Panther Strikes Again",
      "slug":"the-pink-panther-strikes-again"
    },
    "character":{
      "name":"Chief Insp. Jacques Clouseau",
      "slug":"chief-insp-jacques-clouseau"
    },
    "actor":{
      "name":"Peter Sellers",
      "slug":"peter-sellers"
    }
  }
]
```

Filtering well known quotes having the word **gun** in their `content`:
```ruby
filter = MovieQuotes.new
filter.by_content("gun")
filter.results
=> [
  {
    "content": "Yes, it used to be beautiful -- what with the rackets, whoring, guns.",
    "year": 1980,
    "categories":[
      "Romance",
      "Crime",
      "Drama"
    ],
    "movie":{
      "title": "Atlantic City",
      "slug": "atlantic-city"
    },
    "character":{
      "name": "Lou Pascal",
      "slug": "lou-pascal"
    },
    "actor":{
      "name": "Burt Lancaster",
      "slug": "burt-lancaster"
    }
  },
  {
    "content": "Leave the gun. Take the cannolis.",
    "year": 1972,
    "categories":[
      "Crime",
      "Drama"
    ],
    "movie":{
      "title": "The Godfather",
      "slug": "the-godfather"
    },
    "character":{
      "name": "Pete Clemenza",
      "slug": "pete-clemenza"
    },
    "actor":{
      "name": "Richard S. Castellano",
      "slug": "richard-s-castellano"
    }
  },
  {
    "content": "There are only two things more beautiful than a good gun -- a Swiss watch and a woman from anywhere.",
    "year": 1948,
    "categories":[
      "Horror"
    ],
    "movie":{
      "title": "Red River",
      "slug": "red-river"
    },
    "character":{
      "name": "Cherry Valance",
      "slug": "cherry-valance"
    },
    "actor":{
      "name": "John Ireland",
      "slug": "john-ireland"
    }
  },
  {
    "content": "Government probably bred those things to kill black boys. First they sent in drugs, then they sent guns and now they're sending monsters in to kill us. They don't care man. We ain't killing each other fast enough. So they decided to speed up the process.",
    "year": 2011,
    "categories":[
      "Comedy",
      "Action",
      "Sci-Fi"
    ],
    "movie":{
      "title": "Attack The Block ",
      "slug": "attack-the-block"
    },
    "character":{
      "name": "Moses",
      "slug": "moses"
    },
    "actor":{
      "name": "John Boyega",
      "slug": "john-boyega"
    }
  },
  {
    "content": "What came first, the music or the misery? People worry about kids playing with guns, or watching violent videos, that some sort of culture of violence will take them over. Nobody worries about kids listening to thousands, literally thousands of songs about heartbreak, rejection, pain, misery and loss. Did I listen to pop music because I was miserable? Or was I miserable because I listened to pop music?",
    "year": 2000,
    "categories":[
      "Comedy",
      "Drama",
      "Musical"
    ],
    "movie":{
      "title": "High Fidelity ",
      "slug": "high-fidelity"
    },
    "character":{
      "name": "Rob Gordon",
      "slug": "rob-gordon"
    },
    "actor":{
      "name": "John Cusack",
      "slug": "john-cusack"
    }
  },
  {
    "content": "I don't really like guns. You shoot someone in the head three times and some pinche doctor will keep them alive.",
    "year": 2000,
    "categories":[
      "Thriller",
      "Crime",
      "Drama"
    ],
    "movie":{
      "title": "Traffic ",
      "slug": "traffic"
    },
    "character":{
      "name": "Francisco Flores",
      "slug": "francisco-flores"
    },
    "actor":{
      "name": "Clifton Collins Jr.",
      "slug": "clifton-collins-jr"
    }
  }
]
```

## Development

Questions or problems? Please post them on the [issue tracker](https://github.com/juanroldan1989/movie_quotes/issues). You can contribute changes by forking the project and submitting a pull request. You can ensure the tests are passing by running `bundle` and `rake`.

## Copyright

Copyright © 2017 Juan Roldan. See [LICENSE.txt](https://github.com/juanroldan1989/movie_quotes/blob/master/LICENSE.txt) for further details.