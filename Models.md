# Data models
To appropriately describe features the data we store has to be defined first. This 
data will be stored on the server and then retrieved by the client via an api. 

# Data structure
Squad Up data models are designed to confirm to common RDF schema vocabularies. Most models 
will use the `schema.org` namespace as it describes most social objects.  

Squad Up models also have database schema keys. API responses provide both db schema keys and 
common RDF keys (Via json-ld context).

# Models
- [Metadata](/models/Metadata.md)
- [User](/models/User.md)   
- [Location](/models/Location.md)
- [Squad](/models/Squad.md)
- [Car](/models/Car.md)   
- [Event](/models/Event.md)
- [Debt](/models/Debt.md)
- [Polls](/models/Polls.md)