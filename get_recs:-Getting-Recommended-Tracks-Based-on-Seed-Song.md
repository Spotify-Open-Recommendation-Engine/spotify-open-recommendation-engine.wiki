## Endpoint: `/recs`

### Interacting with `/recs`
- Input:
  - A query list, `l_genres` for a list of genre(s). Used as seed genres to call Spotify's recommendation function. Encoded in base-64 representation.
  - A query dictionary, `d_features` for a dictionary of target audio features set by the user. Encoded in base-64 representation.
  - A number, `limit` for the maximum number of recommendations to be returned. Default value = 20.
  - Example: `/recs?l_genres=cHVuayByb2Nr&limit=5`
- Output:
  - A list of song names.
  - A list of track IDs.
  - Example: 

### Function: `recs()`

### Function: `get_recs()`
