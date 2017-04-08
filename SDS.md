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

<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/classDiagram.png" alt="Deployment diagram" width="500" height="350">

### Behaviour : State Diagrams
<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/StatechartDiagram.png" alt="Deployment diagram" width="1000" height="400">

### Persistence
<img src="https://github.com/mazmaz2k/jlm.fm/blob/master/Persistence.png" alt="Deployment diagram" width="1000" height="400">

### Non-functional Requirements
* All system’s components are based on angular2, as required.
* AngularFire2 provides simple management interface which does not require any knowledge in software development or programming languages.
* Security

### Initial Test Plan (optional)

### Wireframes