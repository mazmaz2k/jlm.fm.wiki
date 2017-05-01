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
|1| Play internet radio streamer | the main feature that allow to listers listen to the radio programs of radio jim.fm  | Critical |
|2|The Streamer supports multithreading             | The Streamer supports playing, also when we accessing to other apps                   |Low |
|3| Collision prevention  | make sure no two dependent events collide | Critical |
|4|DB Access            | When needed to insert/update/select/delete Data                                |Medium|
|5|Security             | Access from outside to private information                   |Critical |


## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/deploymentDiagram.png" alt="Deployment diagram" width="650" height="300">

### CRC Cards & Class Diagrams

<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/class%20diagram.jpg" alt="Deployment diagram" width="500" height="350">

### Behaviour : State Diagrams
<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/StatechartDiagram.png" alt="Deployment diagram" width="1000" height="400">

### Persistence
<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/Persistence.png" alt="Deployment diagram" width="1000" height="400">

### Non-functional Requirements
* All system’s components are based on angular2, as required.
* AngularFire2 provides simple management interface which does not require any knowledge in software development or programming languages.
* Security

### Initial Test Plan

|   | Task | Time To Complete (Days) |
|---|------|-------------------------|
| 1 | Meeting with the client |  1  |
| 2 | Think about the sketch of the application | 3 |
| 3 | Build prototype sketch and present it to the client | 14 |
| 4 | Think about all the functions for the application | 7 |
| 5 | Start building the application with Angular2 | 21 |
| 6 | Testing the application with the client framework | 4 |
| 7 | Bug Fix | 2 |
| 8 | Present the final project to the client | 1 | 

### Risk Management

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | New Technology | Medium | Take an online Mean course<br/> Build Prototype |
| 2 | New Team | Low | Diversity will help us overcome problems |
| 3 | One of the team members will be unreachable  | Medium |Explain the significance <br/>of the project and one can cover the other |
| 4 | Lack of punctuality| Low |Meeting with the client once a week to check the progress |
| 5 | Lack of experience with the framework | High | Get assistance from the lecturer and from the Internet.  |
| 6 | The client expectation will be very high | Medium | We will reach a compromise with the client |
| 7 | The client is not sure about his final product  | High | We will suggest him few ideas about the application. |


### User Menual
[[user manual]]