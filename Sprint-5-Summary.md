The main goal of this sprint was to add schedule-related features and other planned features to the Concordia Waze app. The group worked on user stories related to course schedule creation and persistence, schedule management, calendar synchronization, next-class support, and favorite locations. Usability testing was also addressed during the sprint.

The team was able to finish US 3.1, US 3.2, US 3.4, and US 3.6 during this sprint. These user stories covered local schedule creation, account-based schedule persistence, Google Calendar synchronization, and favorite locations. Significant progress was also made on the remaining planned stories. Most of US 3.3 was completed, with only one remaining task related to editing and deleting class entries in the user interface. US 3.5 was only partially completed, as the remaining work related to fetching the next class, triggering directions, and supporting transport mode selection could not be finalized during this iteration.

During this sprint, the team also faced several challenges that affected the overall pace of progress. Multiple blockers delayed tasks throughout the sprint, and several items depended on the completion of other issues before related work could move forward. In some cases, changes that were ready were not merged early enough, which reduced visibility and contributed to delays, especially when branches accumulated conflicts over time. Some technical issues and bugs from previous work also had to be resolved before newer tasks could be completed. At the same time, task distribution improved compared to previous sprints, particularly on the frontend side, where support from members usually working on backend tasks helped reduce some of the pressure and improved collaboration across the team.

Overall, Sprint 5 resulted in the completion of several major user stories and made significant progress toward the remaining planned work. While not everything was fully completed during this sprint, the work that was done helped get the project ready for the final sprint, which will focus on the last bits of implementation work, usability testing, and making final refinements before closing the project.

### User Story Tracking Table
| Story ID | Title | Planned USP | Status |
| -------- | ----- | ----------- | ------ |
| US-3.1 | Add Course Schedule Locally | 7 | **DONE** |
| US-3.2 | Add Course Schedule to Account | 6 | **DONE** |
| US-3.3 | Manage Schedule | TBD | **PARTIALLY COMPLETED / PUSHED TO SPRINT 6** |
| US-3.4 | Sync Calendar | 30 | **DONE** |
| US-3.5 | View Directions to Next Class | TBD | **PARTIALLY COMPLETED / PUSHED TO SPRINT 6** |
| US-3.6 | Favorite Locations | 9 | **DONE** |

### Project Velocity
- USPs were completed and - USPs were pushed to the next sprint.

### Burndown Chart
<img width="2560" height="1303" alt="image" src="https://github.com/user-attachments/assets/be56821c-ba6b-40c8-aa15-67577673b3d4" />

# Sprint 5 Retrospective

The following practices and improvement suggestions are generated from the team members in our [GitHub Discussions](https://github.com/works-on-my-machine-390/concordia-waze/discussions/301).

**What we should keep doing**

This sprint has demonstrated the need to continue showing appreciation and support within the team. This is because, as team members pointed out, the team leads have been a source of help to the team, and this should be continued moving forward.

**What we should start doing**

Our team needs to be more proactive in communication and escalate blockers as soon as noticed. As team members pointed out during the Sprint 5 Retrospective, there have been multiple blockers during this sprint. They have all contributed to the delays and have caused a ripple effect. It would be better to address these issues early so that they do not cause even more delays.

**What we should stop doing**

Stop leaving work until the last minute. This is because, as team members pointed out, only the people involved in the final submission should be working until the very end. The rest should be done in good time, leaving some time to catch errors and problems. We must respect initial deadlines to allow a buffer between task completion and submission.

**What we should do more of**

Our team needs to merge ready changes as soon as possible. We should also open pull requests to make sure the changes are visible to all team members as soon as they are ready. As discussed in the retrospective, changes should not be left pending, as this leads to multiple merge conflicts between branches, therefore slowing down the entire team's velocity. Cross-functional help from the frontend and backend teams. In fact, the backend members helping with the frontend tasks made a difference as the understaffing issue of the frontend team was a problem the team was facing in all previous sprints.

**What we should do less of**

Changes should not be left pending because this leads to an increase in conflicts. We shouldn’t look at deadlines as a suggested date of completion, but as a mandatory date of completion.