# User Service
Actions on [[User Model]] data.

# Table Of Contents
- [Actions](#actions)
  - [Create](#create)
  - [Get](#get)
  - [Update](#update)

# Actions
## Create
Creates a new user.  

Request:

  - User model data fields, except :
    - `password_hash`, created from plaintext password
    - `email_verfied`, starts as `false`
  - `plaintext_password` (`string`)

Response: New user model

## Get
Retrieves a user.

Request:

- `first_name` (`string`)
- `last_name` (`string`)

Response:

- 
