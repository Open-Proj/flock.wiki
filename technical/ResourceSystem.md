# Resource System
The Resource System handles Resource schema definition and data transfer.

# Table Of Contents
- [Functional Requirements](#functional-requirements)
- [Design Overview](#design-overview)
- [Design Specifications](#design-specifications)
    - [Resource](#resource)

# Functional Requirements
This section defines the functional requirements of the Resource System.

- Resource definition
    - Data schema
    - Access control policies
- Access control
    - Per resource type
    - Specified by who can do individual CRUD actions.
- Publish resource data changes
- Client Server resource data transport
- Resource caching
    - Offline client operation
- Convenient Client interface.
    - Retrieve resource programatically
    - Access to resource in UI code
    - Automatically handles everything else
    
# Design Overview
This section details the design of the Resource System.

The Resource System is composed of numerous sub-components which provide the complete set of Resource System features. 
Organized from the top down:

- Client
    - DOM API
        - Enables access to Resources via webcomponents declared in HTML
        - Automatically updated using full power of resource system
    - Resource Store
        - Programatic interface for any Resource actions
        - Uses Cache Manager or Resource API interface to retrieve Resources
    - Cache Manager
        - Queries and updates client side caches
    - In memory cache
    - IndexedDB cache
    - Resource API interface
        - Programmatic interface around Resource HTTP API
- Server
    - Resource HTTP API server
        - Use Cache Middleware Handler to work with clients to cache Resources
        - Server Resource API with Resource Handlers
    - Resource Handlers
        - Generalized HTTP Handler implementation for Resource serving
        - Uses JSON-LD Marshaller to convert Resources
        - Notifies clients of Resource changes with Resource Change Notifier
    - JSON-LD Marshaller
        - Responsible for converting Resources into JSON-LD
        - Uses `json` struct field tag for serialzed key names
        - Uses `rdf` struct field tag for JSON-LD context
        - Uses JSONLDContext embedded inside Resource
            - To resolve shortcuts in rdf struct field tags
    - Resource Change Notifier
        - Responsible for notifying active clients of Resource changes
        - Client server pub / sub
    - Resource Access Controller
        - Resource Access Policies
        - Resource Access checking
    - Resource
        - Programmatic server interface for storing and updating data provided by Resource System
        - Provides CRUD methods
            - Uses Resource Access Controller to check that an operation is allowed
            - Uses GORM Model for database storage and interaction
            - Uses Resource Change Notifier to inform clients of Resource changes
        - Resource schema defined by struct field tags
        - Contains embedded JSONLDContext for JSON-LD context shortcuts
        - Contains schema version field
        - Contains embedded Resource Access Control for access control
        - Implements Hasher interface for Caching System
    - PostgreSQL database

# Design Specifications
This section provides a very detailed overview of each sub-component which makes up the Resource System. Sub-components 
are listed from the bottom up.

## Resource
Server object which represents a specific Resource. Both defines Resource schema and provides methods for storing and 
updating a Resource.

### `Resource` Struct
Base struct which provides full Resource functionality. Includes the following embedded structs in order to provide 
functionality: 

- `ResourceProvider` as defined below
- [`ResourceAccessController`](#resourceaccesscontroller)
- [`JSONLDContextProvider`](#jsonldcontextprovider)
- `SchemaVersionProvider` as defined below
- `Hasher` as defined in [[Cache System|CacheSystem]]

### Resource Schema Definition
A Resource will be represented by a `struct` in the Go programming language. The fields defined in this struct will 
define the Resource's Schema.

A Resource Schema records 3 important things about a Resource:

- Field names
    - Names of properties which will be used to store data
    - Defined by field name as defined in struct
- Field types
    - Type of data stored in field
    - Defined by field type as defined in struct
- RDF Mapping
    - Which common RDF Mapping this field represents
    - Defined by `rdf` struct field tag
    - Each field is required to have an `rdf` tag
    - The value of this tag must be the URI of a valid RDF type. 

### `ResourceProvider` Interface
New `Resource` structs should include an embedded `ResourceProvider` interface. This will provide the Resource struct with 
a variety of Resource manipulation methods.

Each CRUD method uses GORM for database interaction, `ResourceAccessController` to check that requesting user can 
perform action, and Resource Change Notifier to inform subscribed clients of changes.

The `ResourceProvider` Interface is defined as follows:

- `(Resource, Error) Create(Resource resource)`
    - Creates provided Resource
- `(Resource, Error) Get(Resource resource)`
    - Gets Resource which matches fields of provided Resource
- `(Resource, Error) Update(Resource resource)`
    - Updates Resource with provided Id with new field values
- `Error Delete(Resource resource)`
    - Delete Resource with provided Id

### `SchemaVersionProvider` Interface
Every Resource has a manually updated schema version. The schema version should be incremented whenever a change is made 
to how the data is stored.

The `SchemaVersionProvider` interface provides the schema version number via the following method:

`int GetSchemaVersion()`
    - Returns schema version
    
A default implementation of this interface should be created that takes a version number as an argument in its 
constructor, and returns that version number via the `GetSchemaVersion` method.