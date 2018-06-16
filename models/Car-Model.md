# Car
Describes a car, users own cars.

## Model
### Car
- `user_id`: `int`
    - Id of user who owns car
- `seats`: `int`
- `make`: `string`
    - Make of the car
- `model`: `string`
    - Model of the car
- `color`: `string`
- `loc_lat`: `long`
    - If current location is known: Location latitude, if unknown then `-1`.
- `loc_long`: `long`
    - If current location is known: Location longitude, if unknown then `-1`.

### Ride Request
- `requestor_id`: `int`
    - Id of the user who is requesting a ride
- `car_id`: `int`
    - Id of car they are requesting to ride in
- `event_id`: `int`
    - Id of event they wish to be driven to
    - `-1` if no event, can not be `-1` if `location_id` is also `-1`
- `location_id`: `int`
    - Id of location they wish to be driven to
    - `-1` if none, in which case location must be specified via `event_id`
- `status`: `string`
    - Status of request, values are:
        - `requested`
        - `granted`
        - `denied`