# Unit Testing
The testing tools & frameworks used are Go's built-in testing package and Jest. The backend has comprehensive unit tests covering the application, domain, persistence, and presentation layers. 

**Relevant Units We Test**
* Utility functions (validators, formatters, calculations)
* Custom hooks (React)
* Service methods (API calls - mocked)
* Business logic functions

**Components that Cannot be Unit Tested**

| Component | Why | Alternative Testing |
|---|---|---|
| UI Components (rendering, interactions) | Too dependent on visual output | E2E Tests |
| Database operations | External dependency | Integration tests with test database |
| Real API calls | External dependency | Mock dependencies |

## Sprint 3
We have a total of 345 unit tests in frontend and 192 in backend. 

<img width="277" height="77" alt="Screenshot 2026-02-22 235955" src="https://github.com/user-attachments/assets/ebe742b3-5405-48cc-91b0-1eb77d6e497f" />

<img width="860" height="74" alt="image" src="https://github.com/user-attachments/assets/18fd0358-3225-4c9a-a797-d7aba120ddfd" />

## Sprint 4
We have a total of 779 unit tests in frontend and 332 in backend.

<img width="329" height="113" alt="image" src="https://github.com/user-attachments/assets/8d07a7ef-7f9e-4e0a-a825-224adbf15169" />

<img width="990" height="88" alt="image" src="https://github.com/user-attachments/assets/b5d6011e-58cf-4b8d-89f9-6cc1422be10a" />

## Sprint 5
We have a total of 887 unit tests in frontend and 509 in backend.

<img width="290" height="92" alt="image" src="https://github.com/user-attachments/assets/e04183f3-61fa-4a49-9934-49c26fe561f7" />
<br>
<img width="910" height="69" alt="image" src="https://github.com/user-attachments/assets/530e95b4-345b-42ca-8ee0-181ba5fc2ab5" />

## Sprint 6
We have a total of 1009 unit tests in frontend and 542 in backend.

<img width="416" height="143" alt="image" src="https://github.com/user-attachments/assets/29dd7a37-a940-4737-ad8f-147aa880d5a6" />

<img width="982" height="91" alt="image" src="https://github.com/user-attachments/assets/33a164e0-25fd-4072-8b76-9d0c928d7e3d" />

# Test Code Coverage

> try right click + opening images in new tab if GitHub wiki shows them as compressed)

## Sprint 3 Coverage 
<img width="1909" height="399" alt="Screenshot 2026-02-22 235800" src="https://github.com/user-attachments/assets/d759b3d1-5e81-4cb0-a43c-3efe47c999fb" />
<img width="946" height="359" alt="Screenshot 2026-02-23 000349" src="https://github.com/user-attachments/assets/750e32c7-ead6-4b84-992c-3eab64d0e18a" />

## Sprint 4 Coverage
<img width="2560" height="1272" alt="image" src="https://github.com/user-attachments/assets/d0cb2902-8bd0-48dd-9b80-ec3205dc4a35" />
<img width="1222" height="334" alt="image" src="https://github.com/user-attachments/assets/7434cbf6-e2ff-46eb-95a5-8af7840b0504" />

## Sprint 5 Coverage
<img width="1914" height="846" alt="image" src="https://github.com/user-attachments/assets/850dd1f5-b0a2-4da7-a471-e02a46e7da76" />
<img width="961" height="563" alt="image" src="https://github.com/user-attachments/assets/9a5d562a-35d3-477a-9b7e-dd4db3a5367b" />

## Sprint 6 Coverage
<img width="2560" height="1272" alt="image" src="https://github.com/user-attachments/assets/308d560d-b677-4d7a-be3b-684f4c92338c" />
<img width="1222" height="355" alt="image" src="https://github.com/user-attachments/assets/87f91fe3-20d3-457b-b8b6-88777f487cc2" />

# Acceptance Testing
Acceptance testing ensures that each implemented feature meets the defined acceptance criteria and satisfies the Product Owner. We create an issue of type acceptance test for each user story. The description includes a link to the user story issue as well as the acceptance criteria. We created a [template](https://github.com/works-on-my-machine-390/concordia-waze/blob/main/.github/ISSUE_TEMPLATE/acceptance-test.md) to simplify its creation. 

### Sprint 2 Acceptance Summary

[Acceptance Test Issues](https://github.com/works-on-my-machine-390/concordia-waze/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3Asprint-2%20type%3A%22Acceptance%20Testing%22)

- Total Acceptance Tests: 9
- Fully Accepted: 8
- Partially Accepted: 1
- Rejected: 0

The partially accepted test requires minor improvements:
- Some building information was missing for [US 1.5](https://github.com/works-on-my-machine-390/concordia-waze/issues/108)
- Add [opening hours](https://github.com/works-on-my-machine-390/concordia-waze/issues/151) and [icons for metro access](https://github.com/works-on-my-machine-390/concordia-waze/issues/152) and [shuttle bus stop](https://github.com/works-on-my-machine-390/concordia-waze/issues/154)

### Sprint 3 Acceptance Summary

[Acceptance Test Issues](https://github.com/works-on-my-machine-390/concordia-waze/issues?q=is%3Aissue%20state%3Aopen%20type%3A%22Acceptance%20Testing%22%20milestone%3Asprint-3)

- Total Acceptance Tests: 9
- Fully Accepted: 9
- Partially Accepted: 0
- Rejected: 0

The partially accepted test was reviewed this sprint and is now fully accepted as the minor improvements were properly implemented.

### Sprint 4 Acceptance Summary

[Acceptance Test Issues](https://github.com/works-on-my-machine-390/concordia-waze/issues?q=is%3Aissue%20state%3Aopen%20milestone%3Asprint-4%20type%3A%22Acceptance%20Testing%22)

- Total Acceptance Tests: 6
- Fully Accepted: 5
- Partially Accepted: 1
- Rejected: 0

### Sprint 5 Acceptance Summary

[Acceptance Test Issues](https://github.com/works-on-my-machine-390/concordia-waze/issues?q=is%3Aissue%20state%3Aopen%20type%3A%22Acceptance%20Testing%22%20milestone%3Asprint-5)

- Total Acceptance Tests: 6
- Fully Accepted: 6
- Partially Accepted: 0
- Rejected: 0

# E2E Tests
End-to-End (E2E) testing validates the complete application flow from the user's perspective. These tests simulate real user interactions. We screen record the tests and include them in our acceptance tests as comments to demonstrate to the Product Owner that they do in fact work. 

We chose Maestro as our end-to-end (E2E) automation framework because it is lightweight, easy to configure, and specifically designed for testing user flows in mobile and cross-platform applications. Maestro allows us to define test scenarios in a clear YAML format, making the tests readable, maintainable, and easy for all team members to understand. Additionally, Maestro does not require complex setup, browser drivers, or heavy dependencies, which simplifies integration into our development workflow.

We considered other automation tools such as Cypress. However, it is more suited for web-based browser automation and often requires more configuration and maintenance. Since our goal is to test full user interactions at the system level with minimal overhead, Maestro provides a more streamlined solution. Its simplicity, fast execution, and suitability for our application architecture made it the most appropriate choice for our project.

## Setup - iOS
1. `java -version` \
It needs to be version 17 or higher
2. [Install Maestro](https://docs.maestro.dev/getting-started/installing-maestro)
  * Option A: `curl -fsSL "https://get.maestro.mobile.dev" | bash`
  * Option B:
`brew tap mobile-dev-inc/tap`
`brew install mobile-dev-inc/tap/maestro`
3. Run E2E tests
run: `maestro test .maestro/flows/`
## Setup - Windows
1. `java -version`
It needs to be version 17 or higher
2. [Install Android Studio](https://developer.android.com/studio)
During install, must check Android SDK, Android Virtual Device (AVD), Android Emulator
3. Create an Emulator 
 * Go on Android Studio to More Actions -> Virtual Device Manager
 * Click Create Device
 * Choose Pixel 9
 * Choose Android 16, x86_64
 * Finish and Launch 
 * You can check if ADB sees it by running adb devices in your PowerShell
4. [Install Maestro](https://docs.maestro.dev/getting-started/installing-maestro) Follow the instructions on the website to download Maestro.
5. To run E2E tests, in the frontend directory,
run: `maestro test .maestro/flows/`

## E2E Test Coverage
| Test Name            | Objective                                                | E2E Test Link | Related Acceptance Test |
|----------------------|----------------------------------------------------------|--------------|--------------------------|
| Registration    | Verify that a new user can successfully create an account | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/61) | [Acceptance Test 0.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/83) |
| Login           | Verify that an existing user can authenticate | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/61) | [Acceptance Test 0.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/92) |
| Campus View           | Verify which campus is being displayed | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 1.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/89) |
| Distinguish Campus Buildings from City Buildings           | Verify visual distinction between campus and city buildings | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 1.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/106) |
| Switch Between Campuses           | Verify the switch between the two campuses with a toggle | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 1.3](https://github.com/works-on-my-machine-390/concordia-waze/issues/88) |
| View Building Information           | Verify that selecting a building shows its details and transit icons | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 1.5](https://github.com/works-on-my-machine-390/concordia-waze/issues/108) |
| Select Start and Destination Buildings          | Verify that a user can select a start and destination building | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/162) | [Acceptance Test 2.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/113) |
| Use Current Location as Starting Point           | Verify that starting a trip uses the user’s location for directions | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 2.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/114) |
| Display Outdoor Routes on the Map           | Verify that the outdoor map shows the user’s position, route, and trip duration clearly | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 2.3](https://github.com/works-on-my-machine-390/concordia-waze/issues/115) |
| Navigate Between SGW and Loyola Campuses           | Verify directions to reach the other campus are provided | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 2.4](https://github.com/works-on-my-machine-390/concordia-waze/issues/116) |
| Choose Transportation Mode (Walk, Car, Transit)           | Verify that trip options can be viewed, selected, and used for planning. | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 2.5](https://github.com/works-on-my-machine-390/concordia-waze/issues/117) |
| Navigate Using the Concordia Shuttle Service           | Verify that shuttle departures are shown, can be hidden, and are considered in inter-campus trip planning. | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 2.6](https://github.com/works-on-my-machine-390/concordia-waze/issues/118) |
| Add course schedule locally | Verify that the user can add courses to the locally persisted schedule | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/blob/dev/frontend/.maestro/flows/US3.1-AddCourseScheduleLocally.yaml) | [Acceptance Test 3.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/274) |
| Add course schedule to a registered account | Verify that the user can add courses to the cloud-persisted schedule, for a registered account | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/blob/dev/frontend/.maestro/flows/US3.2-AddCourseScheduleToAccount.yaml) | [Acceptance Test 3.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/275) |
| Manage course schedule (edit) | Verify that the user can edit an existing course in the saved schedule | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/blob/dev/frontend/.maestro/flows/US3.3-ManageSchedule.yaml) | [Acceptance Test 3.3](https://github.com/works-on-my-machine-390/concordia-waze/issues/276) |
| View directions to next class | Verify that the user gets prompted for the upcoming class and receives directions to it | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/blob/dev/frontend/.maestro/flows/US3.5-ViewDirectionsToNextClass.yaml)  | [Acceptance Test 3.5](https://github.com/works-on-my-machine-390/concordia-waze/issues/278) |
| Favorite Locations | Verify that the user can add an indoor location as a favorite, and view it in the side-menu short list | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/blob/dev/frontend/.maestro/flows/US3.6-FavoriteLocations.yaml) | [Acceptance Test 3.6](https://github.com/works-on-my-machine-390/concordia-waze/issues/279) |
| Locate Rooms on Indoor Floor Maps           | Verify that a user can select a building and floor, search for a room, and see the result highlighted or an error shown. | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/200) | [Acceptance Test 4.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/142) |
| Generate Shortest Indoor Paths          | Verify that the indoor map shows the shortest path between valid selected rooms | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 4.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/143) |
| Provide Accessible Indoor Routes           | Verify that accessibility mode provides a clearly marked route that avoids stairs and uses elevators | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 4.3](https://github.com/works-on-my-machine-390/concordia-waze/issues/144) |
| Highlight Indoor Points of Interest         | Verify that indoor points of interest are displayed with distinct icons | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 4.4](https://github.com/works-on-my-machine-390/concordia-waze/issues/145) |
| Navigate Between Floors           | Verify that routes between rooms on different floors include clear transitions and marked stairs or elevators | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 4.5](https://github.com/works-on-my-machine-390/concordia-waze/issues/146) |
| Navigate Between Buildings and Campuses Indoors and Outdoors           | Verify that users can select rooms in different buildings and follow clearly indicated indoor and outdoor transitions | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 4.6](https://github.com/works-on-my-machine-390/concordia-waze/issues/147) |
| Locate the Nearest Outdoor POIs           | Verify that the 10 nearest points are shown with icons and can be sorted and focused on. | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 5.1](https://github.com/works-on-my-machine-390/concordia-waze/issues/119) |
| Get directions to a point of interest           | Verify that a user can select a point of interest and view directions to it | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/273) | [Acceptance Test 5.2](https://github.com/works-on-my-machine-390/concordia-waze/issues/120) |
| Search for locations           | Verify that the map search opens an overlay, shows building results first, displays recent searches, and returns POI results. | [View Test](https://github.com/works-on-my-machine-390/concordia-waze/issues/206) | [Acceptance Test 5.3](https://github.com/works-on-my-machine-390/concordia-waze/issues/121) |

## Note
Writing an E2E test for User Story 1.4 was not possible, since the user’s current GPS location can only be changed manually and could not be automated via Maestro.

# Usability Testing

## Metrics

The following usability metrics will be collected using LogRocket:

1. **Session Duration & User Flow**
> Definition: LogRocket tracks session length and the sequence of screens/features users visit. <br> Purpose: Reveals how users navigate the app, identifies drop-off points, and shows the typical user journey through the application.

3. **Task Completion Rate**
> Definition: Screen recordings provided by LogRocket allow us to determine whether users successfully complete intended task sequences. <br> Purpose: Measures overall usability and identifies if critical features are discoverable and functional.

4. **Task Completion Time**
> Definition: Session recordings from LogRocket allow calculation of the time required for users to complete tasks. <br>Purpose: Identifies tasks that require excessive time due to interface complexity or unclear UX patterns.

## Tools

| Option | Pros | Cons |
|--------|------|------|
| **Lyssna (Free Version)** | • Provides quantitative data (heatmaps, click maps, response metrics) <br> • Structured and professional test format <br> • Automated data collection and export <br> • Efficient for validating first impressions and navigation clarity <br> • Easy to set up | • Limited to 1 case study on free plan <br> • Limited number of responses <br> • No live interaction or follow-up probing <br> • Limited qualitative depth <br> • Less flexibility once test is launched <br> • Limited number of team members can access the test |
| **Live Moderated Testing (Live/Zoom + FigJam)** | • Rich qualitative insights <br> • Ability to ask follow-up questions <br> • Observe hesitation, confusion, and behavior <br> • Flexible task flow <br> • No platform limitations <br> • Stronger depth for academic analysis | • Time-intensive (scheduling + analysis) <br> • Smaller sample size <br> • Requires careful moderation to avoid bias <br> • Manual note-taking and synthesis required |
| **Maze** | • Fast, unmoderated remote testing at scale <br> • Seamless integration with Figma <br> • Auto-generated reports with heatmaps, success rates, and misclick tracking <br> • Mixed methods approach (quantitative tasks + qualitative surveys) <br> • No-code setup, easy to use for non-technical stakeholders | • Limited moderated testing capabilities <br> • Complex user flows and branching logic harder to implement <br> • Requires mockups to be clickable, which ours are not <br> • Browser-dependent, potential tech issues with participants <br> • Better for prototype/design validation than production apps |
| **Microsoft Clarity** | • Completely free with unlimited sessions and heatmaps <br> • Session recording provides detailed playback of user interactions <br> • Easy setup with simple JavaScript snippet <br> • Real-time heatmaps and insights dashboard <br> • No traffic limits or sampling | • Limited advanced analytics and custom event tracking <br> • Limited survey and feedback collection features <br> • Not purpose-built for mobile app analytics |
| **Deployed Mobile Application (Expo + Expo Go + LogRocket + Survey)** | • Participants interact with fully functional mobile app in real environment <br> • Supports asynchronous remote testing at scale <br> • Comprehensive interaction metrics via LogRocket <br> • Session tracking via LogRocket <br> • Captures authentic user behavior and environmental conditions <br> • Free deployment and hosting options <br> • Better represents real-world usage patterns | • Requires participants to install the APK file (additional friction) <br> • Significant implementation effort to instrument analytics and event logging <br> • Harder to control testing environment and conditions <br> • Requires ongoing app maintenance and monitoring <br> • Depends on participant willingness to engage independently |

The team selected **Deployed Mobile Application with LogRocket** as the primary usability testing approach. This decision was made to address the professor's feedback that the initial Lyssna-based test did not meet project requirements.

This approach offers several key advantages:

1. **Authentic Interaction Testing:** Rather than evaluating usability on static prototypes or wireframes, the deployed app allows us to test actual system behavior and real user interactions with a fully functional mobile application.

2. **Comprehensive Metrics:** LogRocket provides rich, quantitative data on user flows, interaction patterns, errors, and performance—data that is difficult to obtain through traditional moderated or survey-based testing methods.

3. **Independent Participation:** Asynchronous testing allows participants to complete the usability test on their own schedule and devices, reducing scheduling friction while capturing behavior in more naturalistic conditions.

4. **Iterative Insights:** Real-time analytics dashboards enable the team to identify usability issues quickly and iterate on the product based on evidence of how actual users interact with the application.

We will also be sharing the results from the usability test conducted on Lyssna as we find them to be pertinent to our improvements. 

## User Group Characteristics / Load Characteristics

**Intended End-Users:**

1. University Students
> Age range 18-30. Includes undergraduate and graduate students. Multi-campus commuters. Moderate to high digital literacy.
2. Visitors
> Age range 18-60. Unfamiliar with campus. Moderate smartphone proficiency.
3. Administrative Staff
> Age range 25-60. Familiar with campus. Comfortable with technology but require efficient interfaces.
4. Users with Accessibility Needs
> Includes color blindness, hearing impairments, and dyslexia.

**Test User Group:**

The usability testing group consists of:
- Undergraduate and graduate students (18-30 years old)
- Visitors aged between 18 and 25 years old
- Mixed gender representation

Where possible, participants with accessibility considerations will be included to better reflect the intended inclusive user base.

**Similarity to Intended Users:**

The selected test participants closely match the primary target users (students navigating between SGW and Loyola campuses) in terms of:
- Age group
- Academic environment
- Technical proficiency
- Frequency of campus navigation
- Smartphone usage patterns

Although the majority of test participants are students, their behaviors and needs align with those of staff and visitors in terms of route planning, time management, and navigation clarity. Therefore, the usability findings are considered representative and relevant to the broader intended user population.

## Initial Approach

### Pilot Test

During Sprint 4, a [pilot test](https://app.lyssna.com/do/lvzjckxkscg3/juxwlm) of the usability study was conducted with members of the project team to identify any confusing elements or missing components in the test design. In addition, a small number of potential users were asked to complete the test and provide feedback on its clarity and usability. We received [6 responses](https://app.lyssna.com/tests/lvzjckxkscg3/results/e0k23kyykbyp) on the test. Based on the verbal feedback received from both the team and the recruited participants, several modifications were made to improve the quality of the test. The images used in the tasks were resized to ensure proper display and compatibility with mobile devices. The order of the questions was also adjusted to create a more coherent and logical flow throughout the test. Finally, additional questions were introduced to capture insights that were identified as relevant during the pilot phase.

### Lyssna Results

The direct results to the Lyssna test can be found at this [link](https://app.lyssna.com/tests/ktcf1yij7npd/results/vzunznuggvxk). We got a total of 15 responses. While this approach was not favored, the heatmaps obtained are still valuable. They show where the users have the instinct to click given a scenario or a task to complete. Below are the pertinent heatmaps and what they indicate.

| Task | Heatmap | What it shows |
|------|--------|---------------|
| Find room H-110 at SGW campus | <img width="400" height="370" alt="home_page jpg" src="https://github.com/user-attachments/assets/57f0d307-9cc9-4ed5-8b7e-8bceb9f003d0" /> | The goal of this task was to see if users would be more likely to press on the building itself (green square) to find a room indoors. From this heatmap, we see that users have the instinct to press on the search bar. Only 7% of the users pressed on the building to proceed to the indoor map. |
| Checking the shuttle schedule | <img width="400" height="370" alt="loyola jpg (1)" src="https://github.com/user-attachments/assets/a711b47a-dd0c-40ad-97bc-2573dc1dce39" /> | The goal of this task was to see if users would know where to look for the shuttle schedule as there is no direct button. From this click map, it is shown that 80% of the users knew where to click. |
| Enabling accessibility mode for navigation | <img width="400" height="370" alt="home_page jpg (1)" src="https://github.com/user-attachments/assets/1255b7d3-0af3-4a98-a7c3-d6ab5bc9bb02" /> | The goal was to see if it would be known where to click to enable accessibility mode for navigation. 20% of the testers pressed on the sidebar menu, but the other 80% pressed the right button. It also took an average of 14s for users to complete this task. While there was some confusion, the majority were still able to complete this task. |

## Final Approach

The final approach used was deploying the app, tracking data with LogRocket and getting some feedback on a Google Forms survey. The users were sent a link to a [Google Doc](https://docs.google.com/document/d/1As53QNHKiTR6_C616Ax4Cu8L-p2ekQR4PM7HVR8hsyc/edit?usp=sharing) that contained the instructions on how to download the app, the link to the APK file, instructions on what they needed. 

### User Sessions

Only a recording of each task being completed were saved onto our [Drive](https://drive.google.com/drive/folders/1wL21k2Vgem6kR_bFqyYU8fAC9p1xZ9Gm?usp=drive_link), due to storage restrictions. The rest of the user sessions are saved on LogRocket. As for the raw data, it was gathered, documented, and aggregated into a [sheet](https://docs.google.com/spreadsheets/d/1tSjpvj64VgZiSvopO_ObUpNg4mkf-ogW9rxKvWvODCg/edit?usp=sharing). 

### Task Completion Time

| Task | Average Time (seconds) |
|------|------------------------|
| Enable accessibility mode | 6.13 |
| Check Concordia shuttle schedule | 9.05 |
| Search for a room and start navigation to it | 33.40 |
| EXTRA - Log in | 10.50 |
| EXTRA - Sign up | 46.50 |
| EXTRA - Manually add a class | 88.00 |
| EXTRA - Add a favorite location | 5.14 |

Most tasks were completed in a reasonable amount of time. Among the three main tasks, enabling accessibility mode (6.13 sec.) and checking the shuttle schedule (9.05 sec.) were completed quickly. Searching for a room and starting navigation took the longest at 33.40 seconds, which is expected given that it requires multiple steps. Some users initially attempted to type the room number directly in the outdoor search bar (without first clicking on the “Looking for a room?” button), which added to their time. However, this is a one time learning curve; once users understand the flow, the completion time drops significantly. For example, one user attempted navigation to a room four times and his times went from 30 seconds down to 15, then 12 and finally 10 seconds, showing that the navigation flow becomes intuitive with use.

As for the extra tasks, simpler single-step tasks such as adding a favorite location (5.14 sec.) were fast to complete. Sign up (46.50 sec.) and log in (10.50 sec.) took longer, though it is worth noting that authentication is optional; users can skip both and use the app as a guest (with the downside of their data not being persisted across devices). Manually adding a class (88 sec.) took considerably longer due to the amount of steps and input required. If users find this option too time-consuming, they always have the option to sync their Google calendar instead. 

Overall, the completion times are proportionate to the complexity of each task, showing that the app flow is intuitive. 

### Task Completion Rate

Task completion rate was calculated for the three main tasks only, as those were the ones that users were required to complete. Extra tasks were optional, and since not all users attempted them, calculating a completion rate for them is not feasible. The completion rate was calculated by taking the total number of users that completed the task divided by the total number of users that completed the test. The resultant value was multiplied by 100% to obtain the percentage. 

| Task | Completion rate |
|------|-----------------|
| Enable accessibility mode | 100% |
| Check Concordia shuttle schedule | 100% |
| Search for a room and start navigation to it | 80% |

Both enabling accessibility mode and checking the Concordia shuttle schedule have a perfect completion rate of 100%. Searching for a room and starting navigation to it had a lower completion rate of 80%. The users who did not complete it were unable to locate the room because they searched for it directly in the outdoor map search bar rather than clicking the “Looking for a room?” button, which would have directed them to the indoor search page. This is consistent with the average task completion time results and again points to a one time discoverability issue. Once users are aware of the button, the flow becomes straightforward. The specific users who were not able to complete that task addressed the issue in their response in the survey. Otherwise, the other tasks were fully completed. This indicates that the app is intuitive and functional for users.

### Survey Responses

[Link to the survey](https://forms.gle/GeJwr26deSZU15Hg9)

[Link to the survey results](https://docs.google.com/spreadsheets/d/1JhF27YzDxTvvEqTYPz0ULYxCOhUFnh5j3bLKMaJ6pZ4/edit?usp=sharing)

The survey contained questions that obtained user feedback. Based on the user feedback, we were able to implement fixes and/or enhancement features. From the results below, we can see that the users thought the app was intuitive and the test instructions were clear. 

<img width="600" height="400" alt="intuitive" src="https://github.com/user-attachments/assets/3d0371b7-45c1-4bd9-87ce-de58bc99d507" />

<img width="600" height="400" alt="clear" src="https://github.com/user-attachments/assets/721be3b7-51b8-47eb-bbe2-f7ee5748d792" />

The table below summarizes the actions taken during Sprint 6 based on the results obtained in the survey.

| User feedback | Screenshot (before resolution) | Resolved (with reason if unresolved) | Resolution Github issue | Screenshot (after resolution) |
|---------------|-------------------------------|--------------------------------------|--------------------------|-------------------------------|
| The accessibility mode is hard to discover |  | No. Due to time constraints, this was not prioritized. Most users who flagged it said they didn’t know where to look for it simply because they don’t need it. Users who rely on accessibility features are usually familiar with where to find them and wouldn’t have as much difficulty finding it. |  |  |
| There is no hamburger menu in the Directory page (inconsistent with all other pages that have it) | <img width="640" height="300" src="https://github.com/user-attachments/assets/87c567cc-dc75-4d30-ab93-4a2f55b7bc72" /> | Yes | [Issue #351](https://github.com/works-on-my-machine-390/concordia-waze/issues/351) | <img width="586" height="300" src="https://github.com/user-attachments/assets/fd417f3b-aa01-465c-ae4b-bd59576764fe" /> |
| More buildings should have indoor maps |  | No. Not implemented due to time constraints. Mapping the five buildings we currently have was already time and effort intensive (with floor plans provided). Expanding to more buildings (with no floor plans provided) would not be feasible in the time remaining. |  |  |
| Building exits should be shown in the indoor maps | <img width="570" height="300" src="https://github.com/user-attachments/assets/18407fcb-6d2c-41fb-bf44-1d06497cb5fe" /> | Yes | [Issue #333](https://github.com/works-on-my-machine-390/concordia-waze/issues/333) | Added the exit marker on the map <br> ![WITH EXIT](https://github.com/user-attachments/assets/2ce96170-189d-4fc7-bf11-4a32ad79f878); Added an exit POI filter <br> <img width="500" height="300" src="https://github.com/user-attachments/assets/0de23194-1ca8-4d0a-8d3a-a98cee1fba13" /> |
| The current step and current location should be shown during navigation | Original behavior demonstrated in video in PR [#319](https://github.com/works-on-my-machine-390/concordia-waze/pull/319) | Yes | [Issue #332](https://github.com/works-on-my-machine-390/concordia-waze/issues/332) | Demonstrated through videos in PRs [#366](https://github.com/works-on-my-machine-390/concordia-waze/pull/366) and [#363](https://github.com/works-on-my-machine-390/concordia-waze/pull/363) |
| Having a wheel for the time in adding a class instead of entering the class time with the colon | <img width="570" height="300"  src="https://github.com/user-attachments/assets/c8798f1e-c06a-4040-8585-a5db80074545" /> | Yes | [Issue #350](https://github.com/works-on-my-machine-390/concordia-waze/issues/350) | <img width="570" height="300" src="https://github.com/user-attachments/assets/4a13e723-f534-44ca-ab34-08967900043c" /> |
| Next shuttle bug |  | No. We were not able to reproduce the reported behavior on our end, and no other users encountered the same issue. The shuttle timing and routing worked as expected in all our tests. |  |  |
| The directions header is missing transit details such as the bus to take | <img width="570" height="300" src="https://github.com/user-attachments/assets/12c89c05-5263-4acd-886f-ac81e2bccebd" /> | Yes | [Issue #331](https://github.com/works-on-my-machine-390/concordia-waze/issues/331) | <img width="500" height="300" src="https://github.com/user-attachments/assets/b0e20bce-3775-4a07-b6bb-57491c3f1197" /> |
| The search bar should be more intuitive/user-friendly and allow users to quickly find a building or classroom using simple keywords |  | No. The proposed solution was to combine indoor and outdoor search so users could directly enter a room number. However, due to time constraints and implementation complexity, this was not completed. |  |  |
| The indoor maps bugs when zooming in |  | No. We were not able to reproduce the reported behavior on our end. |  |  |

# Regression Testing
Regression testing ensures that existing functionality continues to work correctly after code changes, such as new features, bug fixes, or refactoring. It involves retesting previously implemented features to confirm that recent updates have not introduced new issues or broken existing behavior.

## Testing results - Bottom sheet update ([#230](https://github.com/works-on-my-machine-390/concordia-waze/pull/230))

**1. Logged In – Location Enabled**
All features below were tested and behaved as expected:

Map Interaction
* Locate the user on the map.
* Switch between campus maps (SGW and LOY).
* Display building polygons on both campuses.
* Select a building directly from the map (click on polygon).
  * Polygon is highlighted.
  * Building bottom sheet appears.

Building Search
* Search for buildings.
* Search for a building on SGW while LOY is selected on the map, and vice versa.
* Select a building from the search results.
  * Map navigates to the selected building.
  * Building polygon is highlighted.
  * Bottom sheet appears.

Navigation
* Navigate to a building (when the user is and is not currently located inside a Concordia building).
* Navigation options appear when the Directions icon is selected.
* User can select a custom start and end location.

Search History
* View recent search history.
* Select a building from recent searches and navigate to it.
* Clear search history.

Points of Interest (POIs)
* Search for POIs.
* Filter results by distance and relevance.

Map Settings
* Toggle Show Shuttle Stops.
* Toggle Show Building Polygons.

Directory
* Search for a building in the directory.
* Select a building and navigate to it.

***

**2. Logged Out – Location Enabled**
Results are the same as Logged In – Location Enabled.

***

**3. Logged In – Location Disabled**
All features below were tested and behaved as expected:

Map Interaction
* Attempt to locate user on the map: No action occurs (expected behavior when location is disabled).
* Switch between campus maps (SGW and LOY).
* Display building polygons on both campuses.
* Select a building directly from the map (click on polygon).
  * Polygon is highlighted.
  * Building bottom sheet appears.

Building Search
* Search for buildings.
* Search for a building on SGW while LOY is selected on the map, and vice versa.
* Select a building from the search results.
  * Map navigates to the selected building.
  * Building polygon is highlighted.
  * Bottom sheet appears.

Navigation
* Navigation options appear when the Directions icon is selected.
* User must manually select a starting location since location is disabled.

Search History
* View recent search history.
* Select a building from recent searches and navigate to it.
* Clear search history.

Points of Interest (POIs)
* Search for POIs.
* Filter results by distance and relevance.
  * Distances are not displayed when location is disabled.

Map Settings
* Toggle Show Shuttle Stops.
* Toggle Show Building Polygons.

Directory
* Search for a building in the directory.
* Navigate to the selected building.
  * User must manually select a starting location.

***

**4. Logged Out – Location Disabled**
Results are the same as Logged In – Location Enabled.

***

### Issues/Bugs Identified
1. Directory Navigation Issue (resolved in [#230](https://github.com/works-on-my-machine-390/concordia-waze/pull/230))
When selecting a building from the Directory:
* The bottom sheet appears, but the map does not navigate to the building location if the user is currently viewing the other campus.
* If the user closes the bottom sheet, returns to the directory, and selects the same building again, the bottom sheet does not reappear.

2. Polygon Highlighting Issue ([#234](https://github.com/works-on-my-machine-390/concordia-waze/issues/234))
When searching for and selecting Hingston Hall, Wing HB (HB), the building polygon does not highlight in blue like other buildings.
Instead, it changes to a different shade of pink.
