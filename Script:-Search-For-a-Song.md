## What/Why
- Our web app will include a search bar where users can search for a Spotify track & use it to seed the Recommendation Engine.
- As the user types into the search bar, it would be nice to show 5(+) possible matches for them to choose from.
  - This would be nicer than making the user type in the *entire* search term & hitting "enter" before they can see any results.

## How
- Spotify has an [API endpoint](https://developer.spotify.com/documentation/web-api/reference/#/operations/search) (GET @ `/search`) that handles searching.
  - Spotipy has [a function](https://spotipy.readthedocs.io/en/2.19.0/#spotipy.client.Spotify.search) (`search()`) that hits this endpoint.
- Spotipy's `search()` function:
  - Input: 
    - **q (REQUIRED)**: the search query, like `q=Radiohead` or `q=roadhouse%20blues`
    - **limit**: the number of items to return (1-50, default: 10)
    - **offset**: the index of the first item to return
    - **type (REQUIRED)**: types of items to return (`artist`, `album`, `track` etc - or multiple types, like `artist,album,track`)
    - **market**: country code, or the string `from_token`
  - Output: 
    - a big giant JSON object - with a nested JSON object for each type of item requested
      - inside each nested object (per item type), there's an array of `items` containing the requested content
    - ex: 
        ```
        { "tracks":
          {
            "items": [
              {...}
            ]
          }
        }
        ```
  
  - Example:
    - `search(q, limit=10, offset=0, type='track', market=None)`

## Proposed Flow
- Every time the user modifies the search string (FE - in the search bar), make a call to `search()` (BE). 
- With each call to `search()`, pass in:
  - the query string (from FE - text entered in the search bar)
  - the constant result limit (like 5)
- Display the fetched results under the search bar
  - BE: return an array of results or whatever
  - FE: use the returned info from BE to visually render the results on the page

## TODO
- [ ] make file for script
- [ ] in file, create a function that calls Spotipy's `search()`, using the auth token from session
- [ ] bonus: make a unit test file to test this script (provide inputs, assert expected outputs)

## Sources
- Spotipy - [`search()`](https://spotipy.readthedocs.io/en/2.19.0/#spotipy.client.Spotify.search)
- Spotify - [`GET /search`](https://developer.spotify.com/documentation/web-api/reference/#/operations/search)