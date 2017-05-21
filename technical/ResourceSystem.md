# Resource System
The Resource System handles Resource schema definition and data transfer.

# Table Of Contents
- [Functional Requirements](#functional-requirements)
- [Design Overview](#design-overview)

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
