# Key Technology Decisions
| Technology            | Why                                                                 | Alternative                          |
|----------------------|----------------------------------------------------------------------|--------------------------------------|
| React Native + Expo  | 3 platforms with a single codebase and Expo simplifies deployment + testing | Flutter (Steeper learning curve)     |
| Go + Gin             | Simple development and new language for the team                    | Node.js/Express (Less performant)    |
| JWT                  | Stateless, scalable, no server-side sessions                        | Session-based                        |
| Google Places API    | Rich building imagery and trusted data source                       | Our own images and data              |
| Bun                  | Much faster than npm                                                | npm                                  |
| In-Memory JSON       | Simple deployment and no DB setup for read-only data                | SQLite                               |
| React Native Maps    | Best map library considering React Native                           | Mapbox                               |

# Overview of Architecture

Our system follows a layered architecture to separate concerns, improve maintainability, and make the codebase easier to test and extend. Each layer has a clear responsibility and communicates only with the layers directly above or below it. The main layers in our architecture are: 

* **Presentation Layer:** This layer is responsible for the user interface and user interactions. It displays information and collects user inputs to send and receive from the lower layers.
* **Application Layer:** This layer contains the services that the presentation layer calls to retrieve and send any necessary information to the backend. It is the layer serving as the facade for the deeper layers of our application.
* **Domain Layer:** This layer contains the core business logic and domain models. It processes the user inputs, enforcing business rules and acts as the intermediary layer between the upper layers and lower layers such as those responsible for data persistence.
* **Persistence Layer:** This layer is responsible for persisting and retrieving the data to and from our database(s) and data sources. It provides the data to the upper layers.

<img width="841" height="701" alt="ArchitectureDiagram drawio" src="https://github.com/user-attachments/assets/02c8e0a3-9186-4fa0-9f02-3e92510a5184" />

# Diagrams

All of our diagrams (Domain Model, Class Diagram, Component Diagram, ER model) can be found in this [folder](https://drive.google.com/drive/folders/179ryYjaKwGLIGCcVyU3MzKkNL3k6lV0Q?usp=sharing). We have added the latest version to our wiki. Some of these diagrams are subject to change over the course of this project. 
## Domain Model

<img width="1691" height="1036" alt="Domain_Model drawio" src="https://github.com/user-attachments/assets/b9ef32bb-aa91-4880-b5c5-609060631188" />

## Class Diagram

<img width="1987" height="1509" alt="Class Diagram drawio" src="https://github.com/user-attachments/assets/dbaa7ba4-1f32-447d-b57c-91f460862919" />

## Component Diagram

<img width="512" height="221" alt="component diagram" src="https://github.com/user-attachments/assets/42e734b5-2c14-40fb-9ca7-f3e2f666a600" />

## ER Model

<img width="1431" height="761" alt="ER Diagram drawio" src="https://github.com/user-attachments/assets/cdb80f26-32ce-44da-b9c9-50c296912cf7" />

# Design Patterns
* Strategy Pattern 
> Strategy is a behavioral design pattern that allows us to define a family of algorithms, put each of them into a separate class, and make their objects interchangeable. In this project, it is used to encapsulate different routing algorithms, specifically for routing and accessibility-aware navigation. Our domain model already includes concepts such as routes, indoor maps, nodes, edges, and edge types (corridors, stairs, elevators), as well as an accessibility profile that indicates whether accessible routing is required. These elements imply that different routing behaviors may be needed depending on the user’s needs. This allows the system to dynamically select a routing strategy based on user accessibility preferences without modifying the core map or route classes. This design allows the routing behavior to vary dynamically based on the user’s accessibility profile without requiring changes to the core domain classes. It also makes the system easier to extend in the future, for instance by adding new strategies such as “fastest route”. 
<img width="683" height="318" alt="Screenshot 2026-01-23 091843" src="https://github.com/user-attachments/assets/8a5321a5-8e5b-477e-892f-53c16a45494a" />

* Observer Pattern
> Observer is a behavioral design pattern that allows us to define a one-to-many dependency between a subject and multiple observers, so that all observers are automatically notified when the subject’s state changes. In this project, it is used to propagate real-time navigation updates (e.g., route progress, step changes, building/floor transitions) to the parts of the app that must react, such as the map view, the turn-by-turn directions panel, and the indoor floor/POI display. The project requirements include both outdoor and indoor directions, including between rooms on different floors and between campuses, which implies that multiple UI and navigation components must stay synchronized as the active route evolves. This allows the system to keep navigation state in one central component (the subject) while letting observers update independently, without tightly coupling UI logic to routing logic. This design keeps the core navigation model clean and makes it easier to extend in the future by adding new observers (e.g., accessibility-related UI updates) without changing the subject. 
<img width="782" height="321" alt="Screenshot 2026-01-23 091933" src="https://github.com/user-attachments/assets/503e503d-c6b2-4767-90c5-f6c20b1ae2f1" />

* Facade Pattern
> Facade is a structural design pattern that provides a simplified, high-level interface to a set of complex subsystems. In this project, it is used to encapsulate the full routing workflow behind a single entry point (e.g., NavigationFacade), so that the rest of the application can request routes without dealing with internal details such as indoor vs. outdoor routing, multi-campus navigation, multi-floor indoor graphs, accessibility constraints, or the integration of points of interest. The campus requirements include outdoor directions, indoor directions across floors and buildings, cross-campus navigation, accessible routing, and POI support, which collectively imply a non-trivial routing pipeline. By delegating route computation to an internal RoutingEngine that coordinates the different route graphs and data sources (e.g., indoor/outdoor graphs and POI data), the facade keeps the client code clean and reduces coupling. This design improves maintainability and makes it easier to evolve the routing pipeline over time (for example, by refining indoor pathfinding or adding new routing constraints) without impacting the rest of the application.
<img width="623" height="369" alt="Screenshot 2026-01-23 092056" src="https://github.com/user-attachments/assets/664dd9bd-8215-4ac6-8139-b688a4901e20" />

# External Libraries
## Backend Framework – Gin (Go)
The backend of the application is implemented using Gin, a lightweight and high-performance web framework written in Go. Gin provides a clean and minimal structure for building RESTful APIs, making it well suited for handling routing, middleware, and HTTP requests efficiently. Its strong performance characteristics and low overhead allow the backend to scale well while remaining easy to understand and maintain by the development team.
| Pros | Cons |
| ------------- |:-------------:|
| High performance and low latency due to Go's efficient concurrency model      | Smaller ecosystem compared to JavaScript-based frameworks     |
| Built-in middleware support for logging, authentication, and error handling      | Learning curve for team members     |
| Strong typing in Go reduces runtime errors and improves code reliability      | Less flexibility for rapid prototyping     |
## API Documentation – Swagger (OpenAPI)
To ensure clear communication between frontend and backend teams, Swagger is used to document the REST API following the OpenAPI specification. Swagger provides an interactive interface that allows developers to explore available endpoints, understand request and response formats, and test API calls directly from the browser. This improves collaboration, reduces integration errors, and helps maintain up-to-date technical documentation throughout the development lifecycle.
| Pros  | Cons |
| ------------- |:-------------:|
| Provides a standardized and clear API contract between frontend and backend      | Requires manual effort to maintain annotations and specifications     |
| Interactive UI allows developers to test endpoints directly      | Risk of outdated documentation if not kept in sync with the code     |
| Improves onboarding and reduces integration errors     | Adds additional configuration complexity to the backend     |
## Use of Google Maps API for Outdoor Navigation
Google Maps API is used for outdoor navigation and transit-related features due to its mature routing engine and real-time data support. It enables accurate walking, driving, and public transportation directions, including routes between the SGW and Loyola campuses. Additionally, Google Maps provides access to outdoor points of interest and time-aware routing, which is essential for features such as shuttle service integration and directions based on the user’s current location. Its familiarity and reliability make it well-suited for guiding users across city streets and between campuses.
| Pros  | Cons |
| ------------- |:-------------:|
| Highly reliable outdoor routing and navigation      | Limited support for custom indoor navigation     |
| Supports multiple transportation modes      | Subject to usage quotas and potential pricing costs     |
## Indoor Mapping Support - Mapbox
For indoor navigation, Mapbox’s support for vector layers and custom data sources allows the application to overlay indoor floor plans and highlight rooms, pathways, and points of interest. This approach enables the implementation of shortest-path routing, accessibility-aware navigation, and multi-floor directions without relying on external proprietary indoor mapping services. The flexibility of Mapbox ensures that indoor maps can be adapted to different buildings and accessibility requirements.
| Pros  | Cons |
| ------------- |:-------------:|
| Full control over map styling and custom vector layors      | Increased development effort for routing logic     |
| Supports SVG and vector-based indoor maps      | Requires manual creation and maintenance of indoor map data     |


