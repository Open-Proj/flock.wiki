# User Service
Actions for [[User Model]] data.

# Table Of Contents
- [Actions](#actions)
  - [Create](#create)
  - [Get](#get)
  - [Search](#search)
  - [Update](#update)
  - [Auth](#auth)
  - [EmailPasswordResetCode](#emailpasswordresetcode)
  - [ResetPassword](#resetpassword)

# Actions
## Create
Creates a new user.  

Request:

- User Model data fields, except:

Response: New User model

## Get
Retrieves a user.  

Request:

- `id` (`int`)

Response: Requested User model

## Search
Searches for a user.  

Request:

- `first_name` (`string`)
- `last_name` (`string`)

Response:

- `users` (`[]User`): List of users who match search criteria

## Update
Updates a user's information.  

Request:
  - `id` (`int`)
  - User model fields which should be updated

Response: Updated User model

## Auth
Authenticates a user via their password and returns an authentication token.  

Request:  

- `email` (`string`)
- `plaintext_password` (`string`)

Response:

- `token` (`string`)
  - JWT token used to authenticate with the API

## EmailPasswordResetCode
Emails a password reset link with a secure code to a user's email.  
This secure code will only work once.  
Request will fail if the user's email has not been verified.

Request:  

- `email` (`string`)

Response: None

## ResetPassword
Resets a user's password.

Request:

- `email` (`string`)
- `password_reset_code` (`string`)
  - One time use code which was emailed to user. Used to ensure that the 
    person making the request owns the email tied to an account.
- `plaintext_password` (`string`)

Response: None
