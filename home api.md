Server documentation: [https://docs.tak.gov/api/takserver#tag/home-api](https://docs.tak.gov/api/takserver#tag/home-api)

# API wrappers

## `server.isAdmin()`

**Usage:** `server.isAdmin()`

Returns True if the configured certificate has admin rights on the server, otherwise returns False.
Should probably be the first thing to call before anything else to prevent errors.
