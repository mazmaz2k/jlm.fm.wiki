# SDS - Software Design Specification

## Introduction Document Goals

According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.

This Document will describe the system architecture.

## The goal of this design page are:

1. Preparation for the realization of our software.
2. Help us to split the tasks of the implementation between team members.
3. Checking correctness of software design.
4. Save coding cumbersome
5. Realizing preparation clearly code
6. Focus on the developments we should think about in advance, before we start coding.
7. In this document you will find several diagrams: Deployment diagram, CRC Cards& Class diagram and sequence diagrams.

### Main Product Features & Capabilities

|      | **Capability**  | **Capability Description** | **Risk Level** |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1| Add new rooms | the system's admin will have the capability to add new rooms with detailed capabilities such as room's capacity and location | Critical |
|2| Set schedule system | assign time spans for reservations | Critical |
|3| Initialize constraints  | determine system constraints for rooms and time spans | Critical |
|4| Make a reservation | reserve a room as a client, according to the schedule constraints  | Critical |
|5| Collision prevention  | make sure no two dependent events collide | Critical |
|6| Manage activities  | implementing manageability capabilities for each room's reservation | Medium |
|7| Search/sort activities  | enable complex search functions for ease of use | Low|


## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behaviour : Sequence and/or State Diagrams

### Persistence

### Non-functional Requirements

#### Security

### Initial Test Plan (optional)

### Wireframes