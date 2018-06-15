# Functional Requirements
Specification of what actions Flock will provide.  

# Table Of Contents
- [Requirements Overview](#requirements-overview)
- [User Requirements](#user-requirements)

# Requirements Overview
- [User](#user-requirements)
  - Profile
    - [Get & update profile information](#user-profile)
  - Login
    - Provide credentials to verify identity
    - Reset credentials via email
- Location
  - Identify information
    - Get & update location information
  - Capabilities
    - Get & update information about what is at location (ex., pool, movies, food, house)
  - Owner
    - Get & update optional owners user of location
- Car
  - Information
    - Get & update information about car
  - Owner
    - Get & update owner of car
- Squad
  - Customization
    - Get & update custom information about squad
  - Get & update members of squad
  - Squad events
    - Get & update information about event
    - Help schedule an event
      - Time
        - Poll users about what times they are available
        - Compare poll results to determine a time everyone is available
      - Location
        - Poll users about what they would like to do
        - Match poll results with known locations and their capabilities
      - Rides
        - Poll users about if they need a ride or can offer a ride
        - Match users who need rides with users who offer rides based on proximity 
    - Help run an event
      - Remind users when event will take place
      - Rides
        - Plot optimal route for driver to pickup passengers and arrive at event location
        - Publish car location to passengers
        - Notify passengers when they are about to be picked up
    - Allow members to RSVP to events
    - Allow members to discuss an event

# User Requirements
## User Profile
> Get & update profile information

Profile information:

- First name
- Last name
- Email