# Software Requirements Specification (SRS)
## Introduction
### Purpose of this Artifact

The purpose of this document is to outline the requirements for the campus navigation and scheduling software system. It serves as a guide for the development team to build a system that meets user needs while aligning with project goals. It is derived from the Campus Guide Features document provided by the project's supervisor, Nikolaos Tsantalis (SOEN 390 course coordinator).


### Scope

This document defines the system's objective to provide comprehensive indoor and outdoor navigation, schedule management, and accessibility features. The software will assist users in navigating campus buildings, finding rooms, and planning inter-campus travel efficiently. The scope includes development/testing overhead, timelines, and ensuring both accessibility and usability for all end users.


### Overview

Navigating a large and complex university campus using a smartphone can be a challenging experience for students, staff, and visitors. Concordia University spans two main campuses (Sir George Williams and Loyola), each with many buildings, facilities, and services, making it potentially difficult for folks to find their way properly. While outdoor navigation solutions exist, there is a lack of a comprehensive tool that integrates both indoor and outdoor navigation tailored to the specific needs of the Concordia community. The absence of features like indoor wayfinding, integration with course schedules, and access to detailed building information further complicates campus navigation. Additionally, people with disabilities face heightened challenges due to limited accessibility-focused navigation tools. 
To address these issues, this project aims to design and develop a mobile application, the Concordia Campus Guide, that provides an all-in-one solution for seamless campus exploration, directions, and planning. An additional Smart Planner may be added to give end users the option to minimize walking time between their tasks.



## General Description

The software system aims to:

* Provide indoor and outdoor navigation across campus locations.
* Support accessible route planning for users with mobility needs.
* Offer inter-campus travel guidance and connections.
* Integrate with user calendars to find and navigate to upcoming events or classes.

The user community includes students, faculty, and visitors who require seamless navigation and schedule management tools on campus.


## Functional Requirements

1. Campus Navigation System:
* Indoor navigation from room to room or floor to floor.
* Outdoor navigation between buildings and off-campus locations.
* Routes include connections like elevators and stairs with accessibility details.

2. Scheduling Integration:
* Identify and navigate to the next calendar event, given location descriptions.
* Provide time-optimized routes to guarantee punctuality.

3. Inter-Campus Transport:
* Display transport schedules, travel times, and waiting times.

4. User Interaction:
* Search for buildings, rooms, and schedules through a user-friendly interface.


## Interface Requirements

**User Interface (UI):**
* Clear map views for indoor and outdoor navigation.
* Search bar for buildings, rooms, and transport schedules.

**API Integration:**
* Integration with calendar services (Google Calendar, etc.).
* Support for third-party mapping APIs (e.g., Google Maps).


## Theoretical Performance Requirements

* Response Time: Route generation within a short, reasonable time.
* Capacity: Support concurrent requests from multiple users.
* Accuracy: Navigation data accuracy within a few meters.


## Design Constraints

* Static Wait Times: Maximum wait times are hard-coded due to a lack of real-time data feeds.
* Real-Time Status: No support for live updates on availability or downtime of transport and connections.
* Integration: Restricted to existing campus infrastructure and API limitations.

Kindly refer to the Bidding Document and Sprint 1 Documentation for a detailed examination on design constraints within this software system.

## Non-Functional Attributes

* Accessibility: Compliance with accessibility standards (e.g. WAI-ARIA design pattern, wheelchair-accessible routes).
* Portability: Compatibility across Android ([version 5.0 and up](https://developers.google.com/maps/flutter-package/config#android),) and iOS ([version 14 and up](https://developers.google.com/maps/flutter-package/config#ios),) platforms.
* Reliability: Minimum 99.9% up-time for navigation services.
* Scalability: Adaptability for multiple campuses and user types.


## Preliminary Schedule and Budget

* **Schedule**: Estimated completion in 4 months, divided into sprints for feature development and testing. Kindly refer to the project's bidding document and each Release documentation for exact details.
* **Budget**: N/A. Due to the nature of this non-commercial university project, this has been omitted.


## Appendices

### References
1. _GeeksForGeeks_, [Software Requirement Specification (SRS) Format](https://www.geeksforgeeks.org/software-requirement-specification-srs-format/#introduction). Accessed on January 24, 2025.

### Definitions

**Types of Geo-spatial Points**

Outdoor Points: These could represent Concordia buildings (without indoor navigation data) or off-campus locations.

Floors: Represent specific levels within a building. Navigation within a floor is limited (e.g., reaching the elevator), as detailed indoor navigation data for floors may not be available.

Rooms: Represent specific locations within a floor. Indoor navigation data is available for movement within floors to specific rooms.

**Connections and Exits**

Connections: These are pathways between floors, such as stairs or elevators. Connections can span multiple floors (e.g., elevators) or just two floors (e.g., staircases).

Exits: Floors can include exits that provide access to the outside, enabling transitions between indoor and outdoor navigation.

**Navigation Types**

The system supports various navigation scenarios:

* Outdoor point to outdoor point.
* Outdoor point to floor, or vice versa.
* Outdoor point to room, or vice versa.
* Floor to room, or vice versa (potentially including exits).
* Room to room (potentially involving exits or outdoor routes).

Each of these navigation paths involves common data points, such as the street address and latitude/longitude for outdoor locations.

**Routing Logic**

The concept of navigating within or between buildings. This process requires:

* Identifying the origin point.
* Finding a route to a connection (e.g., an elevator or staircase) or an exit.
* Transitioning via an outdoor route from one building’s exit to another building’s entrance (if applicable).
* Identifying additional connections to the destination floor (if needed).
* Finalizing the route to the destination point.