# Approach

## Backend

- search endpoint
    > P0 do a LIKE search, compose the query for multi-field search
    > minimum characters?  trim whitespace?
    > P0 hardcode results limit
    > P1 add pagination
- unit tests
    > use pytest with in-memoty SQLite database
    > without search parameters, use "unordered" or "set" comparisons

- P1 review and add indices to sqlite database
- P3 parser for fuzzy searches (consider using parsimonious)
  - this is only valueable for the int column.
- P2 Link sharing
    > P2 also support GET request (query parameters)
    > P3 create a hash of the query dictionary and store in cache
        > cache can start with separate sqlite table
        > add redis (best to test with Docker)
- API design
    POST request
    > P0 dictionary of search terms
    > P1 pagination parameters
    > list or ordered sort keys, with enum to determine ASC vs. DESCENDING

## Frontend

Questions:

- how does the user specify
    > the keys for the search in the UI?
    > how does the user specify the sort order?

> uncertainty with example: “Japan, 100000”
    - all string values would have to be queried at once

Implementation:

> React dumb components
    > text control for search, button
    > table of results (headers and rows)

> Smart components
    >

> Other
    > API client
    > state
        - search string
        - column sort orders
        - page size and current token

## Need clarification

> "Dynamically update the table as the user updates the search query"
    Update with what exactly?  A query doesn't insert a new city
    Is this an issue of locking?  If so, the DB search should already be running in a transaction?

## References

Add reference links for:

- Backend
  - Python
  - sqlite
  - SQLAlchemy
  - Flask
  - Parsimonious (parser)
  - Pytest

- Frontend
    -

  - React
  - Vite
