This sprint focused on implementing indoor navigation functionality for the Concordia Waze application. The team worked on several user stories related to navigating inside buildings and integrating indoor routing with the existing map features. These included locating rooms on indoor floor maps (US 4.1), generating the shortest indoor paths (US 4.2), providing accessible indoor routes (US 4.3), highlighting indoor points of interest (US 4.4), navigating between floors (US 4.5), and navigating between buildings and campuses both indoors and outdoors (US 4.6). Many of these stories were categorized as extra-large (XL) due to their high complexity, integration requirements, and the uncertainty involved in indoor routing and map data.

During this sprint, the team successfully completed the tasks associated with US 4.1, US 4.2, US 4.3, US 4.4, and US 4.5. These implementations allow users to locate rooms on indoor floor maps, visualize indoor points of interest, and generate routes within buildings. The system now supports navigation between floors and provides accessible routing options, ensuring that paths can accommodate different accessibility needs. However, US 4.6 (Navigate Between Buildings and Campuses Indoors and Outdoors) was not fully completed during this sprint. The remaining work on this story was delayed due to issues with the quality of some submitted tasks, which required additional revisions and slowed overall progress. As a result, time that had been allocated for integration and completion of this story was instead spent addressing these issues.

An important improvement this sprint was the introduction of task deadlines, which had been suggested during the previous retrospective. Establishing deadlines helped the team better manage dependencies and improved the overall organization of work throughout the sprint. Communication between frontend and backend teams also improved, which contributed to smoother integration of the different components required for indoor navigation.

Overall, this sprint represented a significant milestone in the development of the application. While US 4.6 remains incomplete, the team successfully implemented the majority of the indoor navigation infrastructure, including room localization, indoor routing, accessibility-aware paths, and floor navigation. These features establish the foundation required for fully integrated indoor-outdoor navigation across Concordia campuses in upcoming sprints. 

### User Story Tracking Table
| Story ID| Title | Planned USP | Status |
| -------- | ------- | -------- | ------- |
| US-4.1 | Locate Rooms on Indoor Floor Maps | 8 | **DONE** |
| US-4.2 | Generate Shortest Indoor Paths | 8 | **DONE** |
| US-4.3 | Provide Accessible Indoor Routes | 8 | **DONE**|
| US-4.4 | Highlight Indoor Points of Interest | 5 | **DONE**|
| US-4.5 | Navigate Between Floors | 8 | **DONE**|
| US-4.6 | Navigate Between | 5 | **PUSHED TO SPRINT 5**|

### Project Velocity
45 USPs were completed and 5 USPs were pushed to the next sprint.

### Burndown Chart
<img width="2560" height="1303" alt="sprint-4-burndown" src="https://github.com/user-attachments/assets/dbce1571-3ba1-4b74-8079-245d80d7151c" />

## Sprint 4 Retrospective
The following practices and improvement suggestions are generated from the team members in our [GitHub Discussions](https://github.com/works-on-my-machine-390/concordia-waze/discussions/210).

**What we should keep doing**

This sprint showed clear improvements in team organization and communication, particularly between the frontend and backend teams. The workflow between tasks felt smoother, and better coordination helped reduce some of the delays that had occurred in previous sprints. We should continue maintaining this level of communication when working on features that require integration across multiple parts of the system. The improved task flow also contributed to a more predictable development pace, which helped the team stay aligned throughout the sprint.

**What we should start doing**

One improvement the team should begin implementing is the use of a structured sprint planning tool to better track tasks, deadlines, and dependencies. A script was created to automatically collect issues and generate a sprint plan with assigned tasks, deadlines, and dependencies. This approach should be adopted for future sprints to give the team clearer visibility into the development timeline and reduce uncertainty around task sequencing.

We should also start ensuring greater participation in pull request reviews. Currently, a smaller subset of team members is responsible for most reviews. Introducing a minimum number of PR reviews per team member would help distribute the workload more evenly while also ensuring everyone stays familiar with the codebase.

Another practice to introduce is scheduled backend refactoring when necessary. As the backend grows and more files and domain objects are introduced, navigating the codebase becomes more difficult. Periodically planning small refactoring efforts will help maintain code readability and organization.

**What we should stop doing**

We should stop relying on a small number of team members to perform most of the code reviews. This creates unnecessary bottlenecks and increases the workload on those individuals. Encouraging broader participation will ensure that reviews happen more quickly and that the entire team stays engaged with the development process.

We should also avoid letting the codebase structure become difficult to navigate before addressing it. Allowing complexity to accumulate without occasional cleanup can slow down development later.

**What we should do more of**

The team should continue improving communication between frontend and backend developers, as this had a noticeable positive impact during this sprint. Regular updates and early clarification of dependencies can significantly reduce delays and improve development efficiency. We should also do more to ensure visibility into task progress and dependencies, so team members can better understand how their work fits into the broader sprint plan.

**What we should do less of**

We should reduce situations where only a few people are responsible for important collaborative tasks, such as reviewing pull requests or coordinating certain parts of development. Distributing responsibilities more evenly across the team will improve collaboration and reduce delays in approvals.

### Design patterns
The first design pattern worthy of discussion is the facade pattern implemented as the "DirectionsService" which acts as a facade over three independent subsystems that the caller never interacts with directly. When a shuttle route is requested, the facade coordinates these subsystems in sequence: it calculates which campus the user is nearest to via haversine distance, fetches two walkings legs from the Google Directions API (User -> shuttle stop -> next shuttle stop -> destination), queries the shuttle schedule repository for the next available departure after the user could walk to the stop in an appropriate amount of time and it stitches everything together. The handler calls one method and the facade handles everything to send back just one object.

As the requirements evolved, this design pattern allowed us to keep the same function signature throughout and only modify the way the facade orchestrates the different subsystems it calls. Specifically, the DirectionsService facade initially only exposed a single method GetDirections(start, end, mode) that delegated non-shuttle modes straight to the DirectionsFetcher interface (the Google Directions API proxy) and composed shuttle routes by hardcoding the current time as the reference point via pickNextDeparture(times), which internally called time.Now(). The shuttle schedule repository (ShuttleScheduleProvider) was not even a required dependency at first, it was injected optionally through the fluent WithShuttleRepo(repo) builder method so the facade could still serve walking, driving, transit, and bicycling routes without it.

<img width="1324" height="782" alt="image" src="https://github.com/user-attachments/assets/46baadf6-b515-4a64-b279-cd62acf30b55" />

Furthermore, the "PlacesClient" interface serves as a proxy to the Google-Places API because it controls and mediates access to the external service, hides implementation complexity (The HTTP calls and JSON parsing), enables caching to avoid redundant API calls and makes the system testable by allowing fake implementations to stand in the place of the real service that calls the places API. The PlacesClient proxy started as a simple two-method interface for opening hours, and was progressively extended with GetPhotoURLs (for building images) and TextSearchPlaces (for nearby POI). The BuildingService layered a persistent caching proxy on top of it with thread-safe in-memory maps and JSON file persistence. Rate limiting was added at the middleware layer to protect all proxied routes. Each extension was absorbed cleanly because the interface decouples consumers from the real Google API implementation.

<img width="1302" height="924" alt="image" src="https://github.com/user-attachments/assets/a5697e39-d0a3-417a-b0c3-f359e3b300c0" />
