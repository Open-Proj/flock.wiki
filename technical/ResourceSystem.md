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
        - Automatically updated using full power of Resource Store
    - Resource Store
        - Programmatic interface for any Resource actions
        - Uses Cache Manager or Resource API interface to retrieve Resources
    - Cache Manager
        - Queries and updates client side caches
        - Short term in memory cache
        - Long term IndexedDB cache
    - Resource API interface
        - Programmatic interface around Resource HTTP API
- Server
    - Resource HTTP API server
        - Use Cache Middleware Handler to work with clients to cache Resources
        - Serve Resource API with Resource Handlers
    - Cache Middleware Handler
        - Work with clients to cache all resources served by Server
            - Static assets (HTML, CSS, JS, ect)
            - Resource data (JSON, JSON-LD Context)
        - Use ETags to designate which version of a resource one has
        - Stores latest Resource ETag values in Redis server
    - Resource Handlers
        - Generalized HTTP Handler implementation for Resource serving
        - Uses JSON-LD Marshaller to convert Resources
        - Notifies clients of Resource changes with Resource Change Notifier
    - JSON-LD Marshaller
        - Responsible for converting Resources into JSON-LD
        - Uses `json` struct field tag for key names during serialization
        - Uses `rdf` struct field tag for JSON-LD context
        - Uses JSONLDContext embedded inside Resource
            - To resolve shortcuts in rdf struct field tags
    - Resource Change Notifier
        - Responsible for notifying active clients of Resource changes
        - Client server pub / sub with NChan
    - Resource Access Controller
        - Resource Access Policies
        - Resource Access checking
            - Based on provided context (HTTP Request or API Token, Based on User)
    - Resource
        - Programmatic server interface for storing and updating data provided by Resource System
        - Provides CRUD methods
            - Uses Resource Access Controller to check that an operation is allowed
            - Uses GORM Model for database storage and interaction
            - Uses Resource Change Notifier to inform clients of Resource changes
        - Resource schema defined by struct field tags
        - Some schema metadata defined in embedded SchemaProvider
            - For JSON-LD context shortcuts
            - Contains schema version field
        - Contains embedded Resource Access Control for access control
        - Implements Hasher interface for Caching System
    - NChan
        - For pub / sub
        - Uses Redis as pub / sub backend
    - Redis server
        - Stores information for Cache Middleware Handler
        - Provides pub / sub backend for Resource Change Notifier
    - PostgreSQL database

# Design Specifications
This section provides a very detailed overview of each sub-component which makes up the Resource System. Sub-components 
are listed from the bottom up (Opposite of Design Overview section).

## PostgreSQL database
Common state store which Resource System will use to store all persistent data. 

Database migrations will be written for any change to any Resource's schema. They will create and modify the database's 
schema to keep in sync with changes to Resource schemas defined in the Golang code.

Database migrations will be written in SQL and managed and deployed with [Sqitch](https://github.com/theory/sqitch).

## Redis server
Redis will be used to store Resource cache data that is acceptable to loose. Additionally Redis will be used as a 
publish / subscribe backend for real time Resource updates.

## NChan
NChan is a Nginx module which provides a simple interface for client subscriptions and server publications. 

Clients can easily subscribe to channels with web sockets. And servers can HTTP POST messages to these channels via 
REST endpoints.

NChan uses Redis as a backend to facilitate message broadcasting between client and server behind the scenes.

## Resource
Server object which represents a specific Resource. Defines both Resource schema and provides methods for storing and 
updating a Resource.

### `Resource` Struct
Base struct which provides full Resource functionality. Includes the following embedded structs in order to provide 
functionality: 

- `ResourceProvider` as defined below
- [`ResourceAccessController`](#resourceaccesscontroller)
- [`SchemaProvider`](#schemaprovider)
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

### `SchemaProvider` Interface
The Schema Provider will contain related schema version and JSON-LD context information and methods. 

Each Resource type has a manually updated schema version. This schema version should be 

The Schema Provider interface requires one method be implemented:

- `int GetSchemaVersion()`
    - Returns schema version
   
The version number this method returns should be manually incremented in code whenever a change is made to how the data 
is stored.

Additionally the Schema Provider will contain JSON-LD context information and methods:

- `(interface{}, Error) BuildContext()`
    - Builds a JSON-LD context based on the implementing struct field's `rdf` tags
- `interface{} ProvideSchemaAliases()`
    - Provides an interface mapping external schema vocabularies (Such as `schema.org`) to short names (Like `schema`) 
    - For easier usage in struct field's `rdf` tag
