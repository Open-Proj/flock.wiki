# User Password Reset Code
One time code sent to a user's email during the password reset process. Used to 
ensure the API caller resetting an account's password owns that account's 
email.  

Should be deleted after 24 hours.

## Data

- `user_id` (`string`)
- `code` (`string`)
