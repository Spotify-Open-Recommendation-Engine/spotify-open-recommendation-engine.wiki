## Endpoint: `/recs`

### Interacting with `/recs`
- Input:
  - A query list, `sgenres` for a list of genre(s). Used as seed genres to call Spotify's recommendation function. // Encoded in base-64 representation.
  - A query dictionary, `target_attributes` for a dictionary of target audio feature values (min, max) set by the user. // Encoded in base-64 representation.
  - A number, `limit` for the maximum number of recommendations to be returned. Default value = 10.
  - Example: `/recs?sgenres=classical&popularity=30,80`
- Output:
  - A list of recommended tracks for the seed genre(s).

### Function: `recs()`

### Function: `get_recs()`
