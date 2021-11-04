We have **1 endpoint** and **2 functions** related to searching Spotify for a song (via Spotify's API).

## Endpoint: `/sp_search`
*Located in `controllers.py`.*

### Interacting with `/sp_search`
*Given a search query, search Spotify for relevant objects and return (up to) 10 tracks.*
- **Input**: 
  - A query parameter, `q`. Represents the user's search string. (Most likely a song name, but it doesn't have to be.)
  - example: `/sp_search?q=Never+Gonna+Give+You+Up`
- **Output**: 
  - A list of <= 10 JSON objects. Each one contains `track_id`, `track_name`, `artist`, and `album` - parsed from the raw Spotify response.
  - example: 
    ```
    [
      {"track_id": "4cOdK2wGLETKBW3PvgPWqT", "track_name": "Never Gonna Give You Up", "track_artist": "Rick Astley", "track_album": "Whenever You Need Somebody"}, 
      {"track_id": "1oQCO7vLjHfOiSW10Luahl", "track_name": "Never Gonna Give You Up", "track_artist": "Rick Astley", "track_album": "Football Songs"}, 
      {"track_id": "4qjqO5m5e5vebk9upd7xUU", "track_name": "Never Gonna Give You Up", "track_artist": "The Black Keys", "track_album": "Brothers"}, 
      {"track_id": "2N2s2s2w0jmSIPNZcm8Jnr", "track_name": "Hooked", "track_artist": "Why Don't We", "track_album": "8 Letters"}, 
      {"track_id": "4FFsEzul2cilyNLMctY2sP", "track_name": "Never Gonna Give You Up", "track_artist": "Rick Astley", "track_album": "The Best of Me"}, 
      {"track_id": "4dJYjR2lM6SmYfLw2mnHvb", "track_name": "Never Gonna Give You Up", "track_artist": "RadioClub", "track_album": "Never Gonna Give You Up"}, 
      {"track_id": "1pRShUtGOG6ZP5fsnw9G4h", "track_name": "This Is Real (ft. Ella Henderson)", "track_artist": "Jax Jones", "track_album": "Snacks (Supersize)"}, 
      {"track_id": "1xd9f17sbQtux9ibEOAR7Y", "track_name": "Never Gonna Give You Up", "track_artist": "Rick Astley", "track_album": "80s Dance"}, 
      {"track_id": "4TijaNZQchZj9E86WK5jSH", "track_name": "Never Gonna Give You Up (feat. Simply Three)", "track_artist": "Vitamin String Quartet", "track_album": "Our Flashback Wedding"}, 
      {"track_id": "0OBIHrjv88N4SEtf2INos5", "track_name": "Heavy", "track_artist": "POWERS", "track_album": "Heavy"}
    ]
    ```

## Function: `search()`
*Located in `controllers.py`.*

### Interacting with `search()`
- This is the function called when the endpoint (`/sp_search`) is hit. If you hit the endpoint, you're running this function.
- This function includes error handling for null/weird/bad query parameters, delegating a call to `search_for()`, and responding to the client appropriately.

## Function: `search_for()`
*Located in `/scripts/search.py`.*

### Interacting with `search_for()`
- This function is called by `search()`, inside `controllers.py` - when the endpoint (`/sp_search`) is hit. If you're running `search()`, you're using `search_for()`.
- This is where Spotify/Spotipy API call happens. The raw response is passed back to the calling function (`search()`) and dealt with there.



---
## Old notes:

### What/Why
- Our web app will include a search bar where users can search for a Spotify track & use it to seed the Recommendation Engine.
- As the user types into the search bar, it would be nice to show 5(+) possible matches for them to choose from.
  - This would be nicer than making the user type in the *entire* search term & hitting "enter" before they can see any results.

### How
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

### Proposed Flow
- Every time the user modifies the search string (FE - in the search bar), make a call to `search()` (BE). 
- With each call to `search()`, pass in:
  - the query string (from FE - text entered in the search bar)
  - the constant result limit (like 5)
- Display the fetched results under the search bar
  - BE: return an array of results or whatever
  - FE: use the returned info from BE to visually render the results on the page

### TODO
- [x] make file for script
- [x] in file, create a function that calls Spotipy's `search()`, using the auth token from session
- [ ] bonus: make a unit test file to test this script (provide inputs, assert expected outputs)

## Sources
- Spotipy - [`search()`](https://spotipy.readthedocs.io/en/2.19.0/#spotipy.client.Spotify.search)
- Spotify - [`GET /search`](https://developer.spotify.com/documentation/web-api/reference/#/operations/search)