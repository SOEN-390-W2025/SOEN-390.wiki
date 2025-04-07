# Diagram and Support Cases

This section includes a visual representation of conceptual classes and real-situation objects in the project’s domain. It intends to support the following cases, derived from the [SRS artifact](https://github.com/SOEN-390-W2025/SOEN-390/wiki/Software-Requirement-Specification-(SRS)):
* Complete indoor and outdoor navigation, a functional requirement.
* Finding specific resources or amenities, a functional requirement.
* The Smart planner, a non-functional requirement.
Together, these cases contributed to the design rationale behind the domain model. Below is the diagram showcasing the real-situation conceptual classes for navigation and planning:

![domain-model-390](https://github.com/user-attachments/assets/9d70e487-d531-4f30-a969-b0965e8c6f01)

It was designed with [draw.io](https://app.diagrams.net/) and [Mermaid UML](https://mermaid.js.org/). The model organizes the entities necessary to support features like navigation, accessibility, and inter-campus transport while allowing room for potential enhancements like resource discovery or task optimization. There were multiple types of points and navigation scenarios relevant to campus navigation that needed to be considered:

## Geospatial Point Types
- **Base Location Class**  
  The base `Location` class encapsulates essential geospatial data (e.g., latitude, longitude, street address) that is common to all spatial entities.
- **Campus Hierarchy**  
  `ConcordiaCampus`, `ConcordiaBuilding`, `ConcordiaFloor`, and `ConcordiaRoom` represent the hierarchical structure of the campus. They are all subclasses of `Location`.
- **Connections**  
  Pathways between floors, such as stairs or elevators. Connections can span multiple floors (e.g., elevators) or just two floors (e.g., staircases).
- **Points of Interest and External Places**  
  - The `POI` class and its enumerable category entity serve to cover specific points for indoor navigation and accessibility.  
  - The `Place` entity represents external resources that interface with Google Maps’ classes from the Places API.

## Navigation Types
- The system supports various navigation scenarios, each of which involve common data points (such as the street address and latitude/longitude for outdoor locations):
  - Outdoor point to outdoor point.
  - Outdoor point to floor, or vice versa.
  - Outdoor point to room, or vice versa.
  - Floor to room, or vice versa (potentially including exits).
  - Room to room (potentially involving exits or outdoor routes).
- **Shuttle Routing**  
  The `ShuttleRouteDetails`, `ShuttleRouteDirection`, and `RouteSegment` entities capture the nuances of detailing shuttle information and the intermediate routing segments between campuses.
- **Indoor Routing**  
  The `IndoorRoute` entity aggregates multiple navigation segments between connections and floors and allows for the calculation of travel time.

## Route Optimization and Scheduling (Smart Planner)
- For advanced route planning and optimization, the domain model includes a `TravelingSalesmanRequest` class along with supporting types `ToDoLocation` and `Event`.

Additional isolated entities like `NavigationDecision` and `PageSpec` served to shape the design of the _Directions to Next Class_ feature. Further considerations and design decisions were described in the next subsection.

# Design Rationale (Based on Data Availability and System Constraints)

Since the domain model is evidently derived from the requirements, a crucial factor that influenced design decisions is the availability of data and system constraints.

- **Fixed Attributes:**  
  Attributes like `maxWaitTimeInMin` are assigned a fixed, hardcoded value rather than a dynamic variable because the system lacks access to real-time data and historical averages necessary to power an algorithm. A dynamic approach would have required integrating live feeds and historical datasets to dynamically calculate wait times based on current conditions, which is not feasible within the current scope of the project. As a result, this value is set to a predetermined estimate that reflects typical scenarios.

- **Omission of Real-Time Status:**  
  While it would have been ideal to include a `status` variable to represent the availability or downtime of connections and inter-campus transport schedules, this feature was omitted due to the lack of any available, real-time data. Such a variable would require continuous updates from live data sources to accurately reflect the current operational status, which is not supported by the system's current infrastructure. Instead, the model assumes all connections and transport schedules are always operational. This unfortunately will not reflect real-time data, but it will simplify indoor campus routing.

- **Graph Data Structures and Algorithms:**  
  In the context of this project, graph data structures representing campus routes are small in scale. This allows the system to rely on simple and efficient algorithms like Breadth-First Search (BFS) for most navigation tasks. Additionally, the system can leverage pre-computed paths for commonly used or known routes, minimizing the need for complex on-the-fly calculations.

- **Simplified User Schedule Handling:**  
  Persisting the user's class schedule within the system is unnecessary for the intended functionality of routing between classes. According to the SRS artifact, the focus is on answering the question, "Where is my next class?" when the user presses a corresponding control on the View. At that moment, the system will identify the next calendar event with a location description that matches a supported format and then launch navigation to that location. This approach simplifies the system design while still meeting user needs.

