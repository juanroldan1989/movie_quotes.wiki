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
filter.by_movie("bruce willis")
```

Quotes filtered by `categories` (genre):

```ruby
filter.by_category("action")

# "OR" behavior when multiple categories are applied
filter.by_category(["action", "crime", "drama"])
```

Quotes filtered by `characters`:

```ruby
filter.by_character("bruce willis")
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

Filtering well known quotes from movies like `Die Hard` and actors like `Bruce Willis`:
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

Filtering well known quotes from actors like `Al Pacino`:
```ruby
filter = MovieQuotes.new
filter.by_actor("al pacino")
filter.results
=> [
  {
    "id": 59,
    "content": "Keep your friends close, but your enemies closer.",
    "year": 1974,
    "categories": [
      "Crime",
      "Drama"
      ],
    "movie": {
      "title": "The Godfather Part Ii",
      "slug": "the-godfather-part-ii"
    },
    "character": {
      "name": "Michael Corleone",
      "slug": "michael-corleone"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  },
  {
    "content": "Say 'hello' to my little friend!",
    "year": 1983,
    "categories": [
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "Scarface",
      "slug": "scarface"
    },
    "character": {
      "name": "Tony Montana",
      "slug": "tony-montana"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  },
  {
    "content": "Attica! Attica!",
    "year": 1975,
    "categories": [
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "Dog Day Afternoon",
      "slug": "dog-day-afternoon"
    },
    "character": {
      "name": "Sonny Wortzik",
      "slug": "sonny-wortzik"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  },
  {
    "content": "I know it was you, Fredo. You broke my heart. You broke my heart.",
    "year": 1974,
    "categories": [
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "The Godfather: Part II",
      "slug": "the-godfather-part-ii"
    },
    "character": {
      "name": "Michael Corleone",
      "slug": "michael-corleone"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  },
  {
    "content": "Keep your friends close, but your enemies closer.",
    "year": 1974,
    "categories": [
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "The Godfather: Part II",
      "slug": "the-godfather-part-ii"
    },
    "character": {
      "name": "Michael Corleone",
      "slug": "michael-corleone"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  },
  {
    "content": "Hoo-ah!",
    "year": 1992,
    "categories": [
      "Drama"
    ],
    "movie": {
      "title": "Scent Of A Woman",
      "slug": "scent-of-a-woman"
    },
    "character": {
      "name": "Lt. Col. Frank Slade",
      "slug": "lt-col-frank-slade"
    },
    "actor": {
      "name": "Al Pacino",
      "slug": "al-pacino"
    }
  }
]
```

Filtering well known quotes from movie categories like `crime` and `drama` and years `1976` and `1991`:
```ruby
filter = MovieQuotes.new
filter.by_category(["crime", "drama"]).by_year([1976, 1991])
filter.results
=> [
  {
    "content": "You talkin' to me?",
    "year": 1976,
    "categories": [
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "Taxi Driver",
      "slug": "taxi-driver"
    },
    "character": {
      "name": "Travis Bickle",
      "slug": "travis-bickle"
    },
    "actor": {
      "name": "Robert De Niro",
      "slug": "robert-de-niro"
    }
  },
  {
    "content": "A census taker once tried to test me. I ate his liver with some fava beans and a nice Chianti.",
    "year": 1991,
    "categories": [
      "Thriller",
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "The Silence Of The Lambs",
      "slug": "the-silence-of-the-lambs"
    },
    "character": {
      "name": "Dr. Hannibal Lecter",
      "slug": "dr-hannibal-lecter"
    },
    "actor": {
      "name": "Anthony Hopkins",
      "slug": "anthony-hopkins"
    }
  },
  {
    "content": "I do wish we could chat longer, but I'm having an old friend for dinner.",
    "year": 1991,
    "categories": [
      "Thriller",
      "Crime",
      "Drama"
    ],
    "movie": {
      "title": "The Silence Of The Lambs",
      "slug": "the-silence-of-the-lambs"
    },
    "character": {
      "name": "Dr. Hannibal Lecter",
      "slug": "dr-hannibal-lecter"
    },
    "actor": {
      "name": "Anthony Hopkins",
      "slug": "anthony-hopkins"
    }
  },
  {
    "content": "I'm as mad as hell, and I'm not going to take this anymore!",
    "year": 1976,
    "categories": [
      "Biography",
      "Drama"
    ],
    "movie": {
      "title": "Network",
      "slug": "network"
    },
    "character": {
      "name": "Howard Beale",
      "slug": "howard-beale"
    },
    "actor": {
      "name": "Peter Finch",
      "slug": "peter-finch"
    }
  },
  {
    "content": "Yo, Adrian!",
    "year": 1976,
    "categories": [
      "Sport",
      "Drama"
    ],
    "movie": {
      "title": "Rocky",
      "slug": "rocky"
    },
    "character": {
      "name": "Rocky Balboa",
      "slug": "rocky-balboa"
    },
    "actor": {
      "name": "Sylvester Stallone",
      "slug": "sylvester-stallone"
    }
  },
  {
    "content": "Follow the money.",
    "year": 1976,
    "categories": [
      "History",
      "Mystery",
      "Drama"
    ],
    "movie": {
      "title": "All The President's Men",
      "slug": "all-the-president-s-men"
    },
    "character": {
      "name": "Deep Throat",
      "slug": "deep-throat"
    },
    "actor": {
      "name": "Hal Holbrook",
      "slug": "hal-holbrook"
    }
  },
  {
    "content": "Why don't you go outside and jerk yourself a soda?",
    "year": 1991,
    "categories": [
      "Family",
      "Comedy",
      "Crime"
    ],
    "movie": {
      "title": "Bugsy",
      "slug": "bugsy"
    },
    "character": {
      "name": "Virginia Hill",
      "slug": "virginia-hill"
    },
    "actor": {
      "name": "Annette Bening",
      "slug": "annette-bening"
    }
  },
  {
    "content": "Does your dog bite?",
    "year": 1976,
    "categories": [
      "Comedy",
      "Crime"
    ],
    "movie": {
      "title": "The Pink Panther Strikes Again",
      "slug": "the-pink-panther-strikes-again"
    },
    "character": {
      "name": "Chief Insp. Jacques Clouseau",
      "slug": "chief-insp-jacques-clouseau"
    },
    "actor": {
      "name": "Peter Sellers",
      "slug": "peter-sellers"
    }
  }
]
```