# Release 1
This release was focused on implementing the campus map as well as the user authentication. 

## Top 5 Pull Requests
| PR # | Feature Summary | Code Review Focus Areas | How Issues Were Resolved | Reviewers | Authors |
|------|------------------|--------------------------|----------------------------|------------|-----------|
| [#77](https://github.com/works-on-my-machine-390/concordia-waze/pull/77) | Map rendering and switching between different campus maps (Frontend) | Clarification on implementation <br> Code duplication | Removed code duplication <br> Renamed variables for clarity <br> Removed unused variables <br> Fixed formatting | Amal, Steven, Copilot | Mia, Pamela |
| [#93](https://github.com/works-on-my-machine-390/concordia-waze/pull/93) | Backend endpoints for Concordia building and campus polygons | JSON & Constants Management <br> Router & Test Setup <br> Domain Naming Conventions | Centralized building JSON file path constant <br> Updated unit tests to use SetupTestRouter <br> Renamed fields to match frontend conventions | Steven, Alexandre | Soukayna, Wissem, Alexander |
| [#60](https://github.com/works-on-my-machine-390/concordia-waze/pull/60) | Backend authentication implementation | JWT Secret Management <br> Terminology Consistency <br> Swagger documentation | Replaced hard-coded secret with environment variables <br> Replaced “student” with “user” in code and Swagger <br> Added JWT Bearer security definition to Swagger | Alexandre, Steven | Amal |
| [#72](https://github.com/works-on-my-machine-390/concordia-waze/pull/72) | Root navigation, Login/Signup screens, reusable authentication components (Frontend) | Layout & Styling issues <br> Navigation wrapper (QueryClientProvider) <br> Password Visibility Toggle <br> Icon Management | Adjusted layout padding and alignment <br> Re-added QueryClientProvider and QueryClient to `_layout.tsx` <br> Updated password toggle logic <br> Replaced static icons with Expo Vector Icons | Steven | Houda, Manel |
| [#112](https://github.com/works-on-my-machine-390/concordia-waze/pull/112) | Side menu implementation with user info and future navigation tabs (Frontend) | Redundant code <br> Toast notification discussion <br> UI issues | Clarified token revocation handling <br> Ensured local token removal on errors <br> Removed unnecessary wrapping <br> Fixed UI misalignment | Manel | Steven |
# Release 2
This release was focused on implementing the outdoor directions feature which includes the outdoor points of interest. 

## Top 5 Pull Requests
| PR # | Feature Summary | Code Review Focus Areas | How Issues Were Resolved | Reviewers | Authors |
|------|------------------|--------------------------|----------------------------|------------|-----------|
| [#139](https://github.com/works-on-my-machine-390/concordia-waze/pull/139) | Firebase Firestore integration for user data <br> Guest AsyncStorage implementation | Incorrect API usage <br> Frontend Firebase SDK usage <br> User struct modification <br> Swagger security configuration | Consolidated User structs to use domain `User` (id, name, email, password) <br> Reset required API keys <br> Removed direct frontend Firestore connection (backend-only API calls) <br> Added `@Security BearerAuth` annotation for protected endpoints | Steven | Amal |
| [#155](https://github.com/works-on-my-machine-390/concordia-waze/pull/155) | Backend support for storing, retrieving, and clearing user recent destination history | Input validation <br> Adding tests | Added tests to meet 80% coverage requirement <br> Implemented `validateHistoryItem()` method for input validation | Alexandre | Pamela |
