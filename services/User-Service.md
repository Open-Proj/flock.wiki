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

- [[User Model]] data fields, except:

Response: New User model

## Get
Retrieves a user.  

Request:

- `first_name` (`string`)
- `last_name` (`string`)

Response:

- `users` ([[`[]User`|User Model]]): List of users who match search criteria

## Update
Updates a user's information.  

Request:  

Only the fields which one wants to update should be provided.  

- Any of the [[User Model]] data fields, except:
  - `emailed_verified`
- `plaintext_password` (`string`)

Response: Updated User model
