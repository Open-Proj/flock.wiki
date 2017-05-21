# Event Planning
The core of Squad Up is its ability to plan events given a set of constraints. This section describes 
how the the event planning algorithm operates.

## Steps
The event planning process is broken down into a series of steps. This allows for a solid data processing 
structure and also happens to mimic the flow in which events are planned by groups.  

The steps are as follows:

- 1. Data Sourcing
    - The first step is to gather data. After all we can't run any fancy filters or algorithms if we don't 
      have any data to run it on.
    - Data is gathered and then stored as rows of the Event Proposal table.
        - Each entry represents a *proposed event schedule*. This schedule include the location and a time block.
        - These entries are filtered later in the second step
- 2. Data Filtering
    - Now that we have data to work with we have to filter it.
    - We do this by assigning each Event Proposal a weight, on a scale of 0 - 100.
    - The weight of each entry is determined by the implementation.
- 3. Commit
    - After the ideal proposal has been chosen and verified by the group the proposal details must be copied to the main 
      Event entry. 
      
## Implementation
A general description of each of the following steps can be found in the [models documentation](/docs/architecture/models.md) 
under the `type` field of the Event model.
      
