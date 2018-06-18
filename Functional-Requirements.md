# Functional Requirements
Specification of what actions Flock will provide.  

# Table Of Contents
- [Requirements Overview](#requirements-overview)

# Requirements Overview
- [User](#user-requirements)
- [Location](#location-requirements)
- [Car](#car-requirements)
- [Squad](#squad-requirements)

# User Requirements
Fulfilled by the [[User Service]].  

- Profile
  - Create user: [[User Service#create]]
  - Get & update profile information: [[User Service#get]], [[User Service#update]]
- Login
  - Provide credentials to verify identity: [[User Service#auth]]
  - Reset credentials via email: [[User Service#emailpasswordresetcode]], 
    [[User Service#resetpassword]]

# Location Requirements
Fulfilled by the [[Location Service]].  

- Identify information
  - Create location: [[Location Service#create]]
  - Get & update location information [[Location Service#get]],
    [[Location service#update]]
- Features
  - Get & update information about what is at location (ex., pool, movies,
    food, house)
- Owner
  - Get & update optional owners user of location

# Car Requirements
Fulfilled by the [[Car Service]].  

- Information
  - Get & update information about car
- Owner
  - Get & update owner of car

# Squad Requirements
Fulfilled by the [[Squad Service]].  

- Customization
  - Get & update custom information about squad
- Get & update members of squad
- Posts
  - Create a post for a squad
  - Get & update information about post
  - Post text responses to post
- Events
  - Create an event for a squad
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

