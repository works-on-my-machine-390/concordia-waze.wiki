This sprint focused on delivering User Authentication and the Explore Campus Map features. The User Authentication feature included implementing user registration and login, as well as the option to continue using the application through a guest profile. The Explore Campus Map feature involved displaying different campus maps and clearly distinguishing campus buildings from surrounding city buildings.

Overall, all planned stories for the sprint were completed, and none were pushed back. However, the sprint did present several challenges. One recurring issue was task dependency delays caused by some teammates not completing their work early enough, which resulted in others having to wait before starting their own tasks. To address this, team leads set up regular reminders to developers, emphasizing the importance of meeting internal deadlines to keep the workflow moving.

We also faced difficulties with getting pull requests approved in a timely manner. This was compounded by repeated SonarCloud failures due to insufficient test coverage, which made PRs more complex and time-consuming to resolve. To mitigate these issues, the team focused on maintaining active communication in the PR channel and collaboratively addressing feedback and test coverage concerns.

While the sprint goals were met, we were unable to get a head start on stories for the next sprint. That said, all tasks for the upcoming sprint have already been created, and the task backlog is prepared in advance, which should help improve planning and execution in the next iteration.

### User Story Tracking Table
| Story ID| Title | Planned USP | Status |
| -------- | ------- | -------- | ------- |
| US-0.1 | User Registration | 5 | **DONE** |
| US-0.2 | User Login | 5 | **DONE**|
| US-0.3 | User Logout | 5 | **DONE**|
| ~~US-0.4~~ | Password Reset | 5 | **REMOVED**|
| US-0.5 | Homepage | 3 | **DONE**|
| US-1.1 | View SGW and Loyola Campuses | 8 | **DONE**|
| US-1.2 | Distinguish Campus Buildings from City Buildings | 8 | **DONE**|
| US-1.3 | Switch Between Campuses | 8 | **DONE**|
| US-1.4 | Show Current Building Location | 5 | **DONE**|
| US-1.5 | View Building Information | 5 | **DONE**|

### Project Velocity
52 USPs were completed, 0 USPs were pushed to the next sprint and 5 were removed as it was a feature that was not going to be implemented. 

### Burndown Chart
<img width="1440" height="864" alt="Sprint-2_Burndown" src="https://github.com/user-attachments/assets/d9ef34b3-c786-4e63-b4f6-f2902aeb5d6c" />
<img width="1026" height="612" alt="Screenshot 2026-02-08 205202" src="https://github.com/user-attachments/assets/dd2aa0b7-4142-477d-96ac-d4bef0600329" />

## Sprint 2 Retrospective
The following practices and improvement suggestions are generated from the team members in our [GitHub Discussions](https://github.com/works-on-my-machine-390/concordia-waze/discussions/67).

**What we should keep doing**

The team should continue the strong practices around task tracking and communication. Remaining tasks were consistently monitored and clearly communicated, which made it easier for everyone to stay aligned. Regular progress discussions during meetings, followed by updates in the team Discord server, were especially helpful. Another positive practice is to keep doing the “tests alongside development” approach adopted this sprint. Every person was responsible for writing their own unit tests and for ensuring it had at least 80% coverage. This helped reduce last-minute testing pressure. Additionally, the team leaders’ availability, responsiveness, and willingness to help had a very positive impact on the sprint.

**What we should start doing**

We should start introducing task prioritization and clear deadlines to reduce blocking dependencies between team members. This would allow developers who are waiting on others to better plant their work and avoid idle time. Adding End-to-End acceptance tests to sprint planning, complete with story points, would also help ensure testing effort is properly accounted for and fairly distributed. Another improvement would be establishing a more structured way to capture team agreement or disagreement during full team meetings, such as chat-based voting or reactions, to ensure all voices are heard.

**What we should stop doing**

We should stop allowing pull requests to remain open while in an unstable state. PRs that have merge conflicts or failing CI pipelines slow down reviews and create unnecessary back-and-forth. PR authors should take ownership of keeping their PRs in good standing while awaiting review, asking for help when needed. Additionally, we should avoid proceeding with tasks that heavily depend on unfinished work without clear timelines.

**What we should do more of**

The team should encourage greater backend participation during meetings to ensure technical decisions are well-informed and balanced across the stack. We should also continue and expand our use of active communication in PR discussions, such as screenshots or Swagger test results linked to acceptance criteria. This would further review quality and confidence in completed features.
 
**What we should do less of**

We should aim to do less unstructured decision-making in large group discussions, as it can be difficult to gather input from everyone efficiently. We should also reduce last minute fixed related to CI and test coverage by continuing to integrate testing earlier in development and planning testing work more explicitly during sprint kickoff.
