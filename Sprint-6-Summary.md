This sprint was the final iteration of the Concordia Waze project, with the primary goal of bringing the application to a polished, release-ready state. Rather than introducing large new features, the team focused on completing remaining work, addressing user feedback, and ensuring the application was stable and well-documented for the final submission.

A major part of the sprint involved conducting a full-scale usability test. Based on the feedback gathered, the team implemented improvements such as adding a side menu button to the directory page and fixing the insert time behavior when adding a class to the schedule. The team also completed the final pieces of the next class feature, allowing users to fetch their upcoming class and get directions to it with their preferred transport mode. Several navigation improvements were made as well, such as better outdoor step detection, clearer transit directions, a recenter button, and entrance and exit markers for buildings. A number of bugs were resolved throughout the sprint, including issues with stale data in the next class banner, the keyboard covering input fields on certain Android devices, and incorrect building display on the map. Code quality was addressed by resolving cognitive complexity violations in the indoor routing service, and documentation was updated across the project. The sprint concluded with the preparation of the Release 3 presentation.

Overall, Sprint 6 served as a stabilization and refinement sprint that tied together the work of all previous iterations. The team remained responsive to feedback and maintained a focus on quality, resulting in a complete and functional application by the final deadline.


### User Story Tracking Table

No user stories were planned or committed for Sprint 6, as the sprint focused exclusively on bug fixes, navigation improvements, usability testing feedback, and release preparation. Consequently, no user stories were implemented during this sprint, and a user story tracking table is not applicable.

### Project Velocity
Not applicable.

### Burndown Chart

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/4dcda4e5-2a1d-4373-a55d-5678b1126dd4" />

# Sprint 6 Retrospective

> [!NOTE]
> This retrospective includes discussion about both Sprint 6, but also the project as a whole.

The following practices and improvement suggestions are generated from the team members in our [GitHub Discussions](https://github.com/works-on-my-machine-390/concordia-waze/discussions/343).

**What we should keep doing**

Sprint 6 and the whole project demonstrated the value of maintaining frequent team meetings. As members noted, regular check-ins kept everyone aligned, ensured support was available when needed, and struck a good balance, present enough to stay informed without being unnecessarily time-consuming. The Discord organization, such as dedicated channels for .env, new tasks, frontend and backend improved the team’s communication.

**What we should start doing**

If a task is on a larger scope, where other teams will build upon the task then you make decisions collectively and not as one person. As one member pointed out, some tasks have downstream consequences that affect the whole team. A collaborative decision would allow better analysis before definite decisions. This would prevent frustration and wasted effort from different team members. Additionally, early dependency-mapping sessions would help the whole team understand how their work affects the rest of the project, reduce last-minute work and pressure, and improve communication between the team members.

**What we should stop doing**

We should stop assigning large frontend or backend workloads to a single sub-group without reassessing the distribution as the project evolves. The frontend load was way heavier than the backend load in earlier sprints created unnecessary bottlenecks and stress on only a couple of team members that could have been avoided sooner by a better analysis of tasks and workload. We should also stop making decisions on major tasks unilaterally. When choosing the tech stack for the implementation, we should stop going with languages and frameworks that team members don't know well already, in order to be able to keep a good pace with sprint-based delivery. We should of chosen Java instead of Go to increase work velocity because all team members know Java. Choosing a familiar stack from the outset would allow the team to focus on building features rather than simultaneously learning new tools under time pressure.

**What we should do more of**

The team should do more rigorous PR reviewing from the start of a project. As one team member noted, stricter PR reviews in Sprint 5 directly improved code quality and made Sprint 6 enhancements much smoother to work on. More cross-functional involvement such as backend members contributing to frontend tasks should also be practiced earlier, as it was shown to reduce workload imbalance in sprints 5 and 6.


**What we should do less of**
We should do less siloed, individual scoping of complex tasks. When only one person makes architectural or design decisions on a task with wide impact, it risks misalignment and rework in the case of low quality code. The team should also do less late redistribution of workload. If an imbalance is identified, it should be corrected as soon as possible in order to not impact future sprints negatively.

