## What/Why
- Our web app will include a search bar where users can search for a Spotify track & use it to seed the Recommendation Engine.
- As the user types into the search bar, it would be nice to show 5(+) possible matches for them to choose from.
  - This would be nicer than making the user type in the *entire* search term & hitting "enter" before they can see any results.

## How
- Spotify has an API endpoint (GET @ `/search`) that handles searching.
  - Spotipy has a function (`search()`) that hits this endpoint.

## Relevant Documentation
- Spotipy - [`search()`](https://spotipy.readthedocs.io/en/2.19.0/#spotipy.client.Spotify.search)
- Spotify - [`GET /search`](https://developer.spotify.com/documentation/web-api/reference/#/operations/search)