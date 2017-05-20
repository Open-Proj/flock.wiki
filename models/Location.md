# Location
Locations can be owned by users or squads. Identified by (lat, long). App should offer some helper to 
resolve addresses into lat long format.  

## Model
### Location

- `@type`: `schema:GeoCoordinates`
- `name`, `schema:name`: `string`
- `owner_id`: `int`
    - Either `https://squad-up.com/api/v1/resources/user#id` or `https://squad-up.com/api/v1/resources/squad#id`
    - Where `id` fragment is replaced with owner's `id`.
- `lat`, `schema:latitude`: `long`
    - Latitude of location
- `long`, `schema:longitude`: `long`
    - Longitude of location