# User Service
Actions for [[User Model]] data.

# Table Of Contents
- [Actions](#actions)
  - [Create](#create)
  - [SendVerificationEmail](#sendverificationemail)
  - [VerifyEmail](#verifyemail)
  - [Get](#get)
  - [Search](#search)
  - [Update](#update)
  - [Auth](#auth)
  - [EmailPasswordResetCode](#emailpasswordresetcode)
  - [ResetPassword](#resetpassword)
  - [Delete](#delete)

# Actions
## Create
Creates a new user.  

Permissions: [[User Permissions#anyone]]  

Request:

- User Model data fields, except:

Response: New User model

# SendVerificationEmail
Sends an email verification message to a user's email.  

This email will contain a link with a one time use User Email Verification Code.  

Permissions: Self  

Request:

- `user_id` (`int`)

Response: None

# VerifyEmail
Accepts a User Email Verification Code and marks a user's email as verified.  

Permissions: Self  

Request:

- `user_id` (`int`)
- `verification_code` (`string`)

Response: None

## Get
Retrieves a user.  

Permissions: Anyone  

Request:

- `user_id` (`int`)

Response: Requested User model

## Search
Searches for a user.  

Permissions: Anyone  

Request:

- `first_name` (`string`)
- `last_name` (`string`)

Response:

- `users` (`[]User`): List of users who match search criteria

## Update
Updates a user's information.  

If the user's email field is updated their email verified field will be set 
to false again.  

Permissions: Self  

Request:
  - `user_id` (`int`)
  - User model fields which should be updated

Response: Updated User model

## Auth
Authenticates a user via their password and returns an authentication token.  

Permissions: Anyone  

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

Permissions: Anyone  

Request:  

- `email` (`string`)

Response: None

## ResetPassword
Resets a user's password.  

Permissions: Anyone  

Request:

- `user_id` (`int`)
- `password_reset_code` (`string`)
  - One time use code which was emailed to user. Used to ensure that the 
    person making the request owns the email tied to an account.
- `plaintext_password` (`string`)

Response: None

## Delete
Deletes a user.  

Permissions: Self  

Request:

- `user_id` (`int`)

Response: None
