Server documentation: [https://docs.tak.gov/api/takserver#tag/file-user-account-management-api](https://docs.tak.gov/api/takserver#tag/file-user-account-management-api)

# API wrappers

## `server.createOrUpdateFileUser()`

**Usage:** `server.createOrUpdateFileUser(username,password,grouplistBoth,grouplistIn,grouplistOut)`

Creates a new user on the server, returns the result of the API call.

## `server.getAllGroupNames()`

**Usage:** `server.getAllGroupNames()`

Returns all groups on the server.

## `server.getAllUsers()`

**Usage:** `server.getAllUsers()`

Returns all users on the server.

# Helper functions

## `server.userExists()`

**Usage:** `server.userExists(user)`

Returns True if user exists, otherwise returns False.

## `server.groupExists()`

**Usage:** `server.groupExists(group)`

Returns True if group exists, otherwise returns False.
