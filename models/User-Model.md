# User
A Squad Up user. Only one user per email.

## Data
- `first_name` (`string`)
- `last_name` (`string`)
- `email` (`string`)
  - Can not be set via the API, must be set internally via the email 
    verification system
  - Starts as `false`
- `email_verified` (`bool`)
- `profile_picture_url` (`string`)
- `password_hash` (`string`)
  - Private, never exposed via the API
