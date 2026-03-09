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

# Design patterns
The first design pattern worthy of discussion is the facade pattern implemented as the "DirectionsService" which acts as a facade over three independent subsystems that the caller never interacts with directly. When a shuttle route is requested, the facade coordinates these subsystems in sequence: it calculates which campus the user is nearest to via haversine distance, fetches two walkings legs from the Google Directions API (User -> shuttle stop -> next shuttle stop -> destination), queries the shuttle schedule repository for the next available departure after the user could walk to the stop in an appropriate amount of time and it stitches everything together. The handler calls one method and the facade handles everything to send back just one object.

As the requirements evolved, this design pattern allowed us to keep the same function signature throughout and only modify the way the facade orchestrates the different subsystems it calls. Specifically, the DirectionsService facade initially only exposed a single method GetDirections(start, end, mode) that delegated non-shuttle modes straight to the DirectionsFetcher interface (the Google Directions API proxy) and composed shuttle routes by hardcoding the current time as the reference point via pickNextDeparture(times), which internally called time.Now(). The shuttle schedule repository (ShuttleScheduleProvider) was not even a required dependency at first, it was injected optionally through the fluent WithShuttleRepo(repo) builder method so the facade could still serve walking, driving, transit, and bicycling routes without it.

<img width="1324" height="782" alt="image" src="https://github.com/user-attachments/assets/46baadf6-b515-4a64-b279-cd62acf30b55" />

Furthermore, the "PlacesClient" interface serves as a proxy to the Google-Places API because it controls and mediates access to the external service, hides implementation complexity (The HTTP calls and JSON parsing), enables caching to avoid redundant API calls and makes the system testable by allowing fake implementations to stand in the place of the real service that calls the places API. The PlacesClient proxy started as a simple two-method interface for opening hours, and was progressively extended with GetPhotoURLs (for building images) and TextSearchPlaces (for nearby POI). The BuildingService layered a persistent caching proxy on top of it with thread-safe in-memory maps and JSON file persistence. Rate limiting was added at the middleware layer to protect all proxied routes. Each extension was absorbed cleanly because the interface decouples consumers from the real Google API implementation.

<img width="1302" height="924" alt="image" src="https://github.com/user-attachments/assets/a5697e39-d0a3-417a-b0c3-f359e3b300c0" />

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

## Key Technology Decisions
| Technology            | Why                                                                 | Alternative                          |
|----------------------|----------------------------------------------------------------------|--------------------------------------|
| React Native + Expo  | 3 platforms with a single codebase and Expo simplifies deployment + testing | Flutter (Steeper learning curve)     |
| Go + Gin             | Simple development and new language for the team                    | Node.js/Express (Less performant)    |
| JWT                  | Stateless, scalable, no server-side sessions                        | Session-based                        |
| Google Places API    | Rich building imagery and trusted data source                       | Our own images and data              |
| Bun                  | Much faster than npm                                                | npm                                  |
| In-Memory JSON       | Simple deployment and no DB setup for read-only data                | SQLite                               |
| React Native Maps    | Best map library considering React Native                           | Mapbox                               |

