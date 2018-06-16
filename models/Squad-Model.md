# Squad
A group of users.

## Model
### Squad
Represents a squad. Custom `RDf` type, described by `RDFa` at `@type` `IRI`.  
`@type`: [`schema:Thing`, `foaf:Group`]

- `name`, `schema:name`: `string`
- `logo_url`, `schema:image`: `string`

### Squad Membership
Tracks membership to squads.

- `squad_id`: `int`
    - Id of squad membership refers to
- `user_id`: `int`
    - Id of user membership refers to
 