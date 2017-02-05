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

#### API Methods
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

Since results are paginated by 20 items each page, quotes can also be filtered by `page`:

```ruby
filter.by_page(1)
# or
filter.by_page("1")
```

Quotes filtered by `years`:
```ruby
filter.by_year(1999)
# or
filter.by_year([1999, 2005])
# or
filter.by_year(["1999", "2005"])
```

## Response
The response format is JSON by default. Results are provided as an array of objects with the following structure:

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
