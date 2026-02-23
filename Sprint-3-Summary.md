This sprint focused primarily on implementing outdoor navigation and routing functionality within the Concordia Waze application. These features included having a school building as a starting and/or ending point, allowing the user to potentially use the shuttle bus, offered by Concordia, as a mode of transportation. Another feature was including searching points of interest and the navigation to get to them. Many of the stories for these features were large or extra-large in complexity due to integration with external services, unknowns in routing logic, and coordination between frontend and backend components.

During this sprint, we faced significant challenges related to planning and communication. The sprint started later than intended, as tasks were not properly planned in advance. Team leads were unable to fully organize and break down the work early in the sprint, and the team did not take sufficient initiative to begin tasks proactively. This resulted in delays, particularly for US 2.3 (Display Outdoor Routes on the Map), US 5.1 (Locate the Nearest Outdoor Points of Interest), and US 5.2 (Get Directions to a Point of Interest), which had to be pushed back.

A key issue was timing between backend and frontend development. Backend endpoints were delivered later in the sprint, which prevented frontend implementation from progressing as planned. As a result, most backend tasks are now largely completed, while several frontend tasks remain unfinished. Although these stories were officially pushed back, the remaining work is expected to be completed by Monday, February 23rd — one day after the sprint deadline — and in time for the Product Owner meeting on February 28th.

Despite the challenges, this sprint provided important lessons. We recognized the critical importance of planning sprints ahead of time, clearly defining tasks early, and establishing internal deadlines to prevent bottlenecks. Moving forward, we aim to improve proactive communication, better coordinate backend–frontend dependencies, and ensure that sprint preparation occurs before the sprint officially begins. These adjustments should help us maintain momentum and avoid similar delays in future iterations.


### User Story Tracking Table
| Story ID| Title | Planned USP | Status |
| -------- | ------- | -------- | ------- |
| US-2.1 | Select Start and Destination Buildings | 2 | **DONE** |
| US-2.2 | Use Current Location as Starting Point | 5 | **DONE**|
| US-2.3 | Display Outdoor Routes on the Map | 5 | **PUSHED TO SPRINT 4**|
| US-2.4 | Navigate between SGW and Loyola Campuses | 3 | **REMOVED**|
| US-2.5 | Choose Transportation Mode (Walk, Car, Transit) | 5 | **DONE**|
| US-2.6 | Navigate Using Concordia Shuttle Service | 8 | **DONE**|
| US-5.1 | Locate nearest outdoor points of interest | 8 | **DONE**|
| US-5.2 | Get directions to a point of interest | 8 | **DONE**|
| US-5.3 | Search for locations | 5 | **DONE**|

### Project Velocity
28 USPs were completed and 20 USPs were pushed to the next sprint.

### Burndown Chart
<img width="1440" height="864" alt="Sprint3_burndown" src="https://github.com/user-attachments/assets/2f62f2db-7bfa-4dbc-a031-9803204ff430" />

### Sprint 3 Retrospective
The following practices and improvement suggestions are generated from the team members in our [GitHub Discussions](https://github.com/works-on-my-machine-390/concordia-waze/discussions/132).

**What we should keep doing**

We should continue encouraging open feedback during retrospectives and actively applying it to improve the next sprint. A strong example of this is the implementation of task deadlines for Sprint 4, which was highly upvoted by the team and already improved organization and workflow. We should also keep fostering a culture where teammates feel comfortable proposing improvements, such as planning poker for more accurate story point estimation. Another positive practice to maintain is the collaborative effort between frontend and backend teams once blockers are identified. When communication does occur, issues tend to get resolved quickly. Maintaining this responsiveness is essential for large, integration-heavy stories.

**What we should start doing**

We should formally adopt clear deadlines for tasks at the beginning of each sprint, defined during the leaders’ planning meeting before the sprint starts. This has already begun in Sprint 4 and should become a consistent practice moving forward. We should also start incorporating planning poker during backend/frontend meetings when assigning story points. Estimation should not rely solely on the person creating the issue, as the developer implementing it may perceive the workload differently. Collaborative estimation will improve accuracy and shared ownership. Additionally, we should begin aligning backend and frontend timelines more intentionally. For stories involving APIs, backend endpoints should have earlier internal deadlines so frontend implementation can begin sooner. Explicitly identifying cross-team dependencies at sprint kickoff would reduce delays. Finally, we should establish clearer internal communication checkpoints mid-sprint to assess progress and adjust if tasks are falling behind.

**What we should stop doing**

We should stop beginning sprints without fully prepared task breakdowns and clear expectations. Starting late due to insufficient planning created unnecessary pressure and bottlenecks.We should also stop relying on informal communication when tasks are blocked. Waiting passively for updates slows down progress. If something is unclear or delayed, it should be addressed immediately rather than assumed.

**What we should do more of**

We should increase communication between backend and frontend, as this was strongly requested by the team. More frequent alignment on endpoint readiness, data structures, and integration expectations will significantly improve efficiency. We should also do more proactive sprint preparation. Preparing issues, refining acceptance criteria, and clarifying dependencies before the sprint begins will help the team start strong.

**What we should do less of**

We should reduce reactive problem-solving caused by late planning or delayed deliverables. Instead of adjusting mid-sprint under pressure, we should aim for stronger preparation upfront.
We should also do less siloed work between backend and frontend teams. The more separated the efforts feel, the more integration friction arises. Reducing this separation will improve overall velocity and reduce last-minute issues.