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

- User model data fields, except:
  - `email_verfied`, starts as `false`
- `plaintext_password` (`string`)

Response: New User model

## Get
Retrieves a user.  

Request:

- `first_name` (`string`)
- `last_name` (`string`)

Response:

- `users` (`[]User`): List of users who match search criteria

## Update
Updates a user's information.  

Request:  

Only the fields which one wants to update should be provided.  

- Any of the User model data fields, except:
  - `emailed_verified`
- `plaintext_password` (`string`)

Response: Updated User model
