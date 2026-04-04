## Professional Ethics and Accountability

Concordia Waze is a campus navigation application built to help students, staff, and visitors navigate Concordia University's SGW and Loyola campuses, both indoors and outdoors. While the app does not operate in a high-risk domain like healthcare or finance, we identified and addressed several ethical concerns throughout development.

### Location Privacy

The app asks for access to the device's GPS to figure out where the user is for route planning. When a user does not grant location access, the app does not flood them with repeated alerts, does not try to show travel time estimates, and instead asks them to manually pick a starting location. We explicitly tested and documented this behavior as part of the regression testing carried out during Sprint 4.

### Responsible Use of Third-Party APIs

The app relies on the Google Places API for building information such as opening hours. During Sprint 3, two code changes combined to create a serious problem: the frontend was making approximately 69 backend calls every time the search bar was opened, while the backend was making one Google Places API call per request to fetch opening hours under the Places Details Enterprise SKU. This led to over 12,800 API calls in six days and more than $239 CAD in consumed free trial credits. We found the root cause using Google Cloud Console's billing dashboards, fixed both the frontend and backend, and put in place IP-based rate limiting middleware as an extra layer of protection against similar problems in the future.

### Credential Security

Early in development, JWT tokens were stored using AsyncStorage, which React Native's own documentation flags as insecure. We changed this to use expo-secure-store instead. We also replaced hard-coded JWT secrets in the backend with environment variables, and removed tokens from query parameters after a bug was reported identifying them as redundant.

### Accessibility and Inclusivity

One thing we felt strongly about was making sure the app works for everyone, not just the average user. We built five personas to guide our design decisions: Sofia (student), Jordan (color-blind visitor), Lara (deaf student), Smith (dyslexic staff member), and Andrew (wheelchair user). For color-blind users, the interface tells routes and buildings apart using high-contrast patterns, shapes, icons, and text labels rather than color alone. For deaf users, all alerts such as shuttle departure reminders are shown on screen and sent through vibration, making sure no important information is passed through sound only. For users with mobility disabilities, an accessibility mode looks for routes with ramps, elevators, automatic doors, and accessible entrances. For users with dyslexia, the app stays away from long blocks of text and instead uses icons, symbols, and short point-form information to make things easier to read. The app also works without an account, so users who do not want to register can still access the core navigation features.

Overall, Concordia Waze is a low-risk application in terms of broader societal harm. That said, we took our responsibilities seriously in the areas of user privacy, secure credential handling, responsible API usage, and inclusive design, to make sure the app works well for everyone in the Concordia community.