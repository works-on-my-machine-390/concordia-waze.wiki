# Release 1
This release was focused on implementing the campus map as well as the user authentication. 

## Top 5 Pull Requests
1. [Pull Request #77](https://github.com/works-on-my-machine-390/concordia-waze/pull/77)

**Feature Summary**

* The map rendering and switching between different campus maps was implemented.
* It was related to Frontend

**Code Review Focus Areas**

* Clarification on implementation
* Code duplication

**How Issues Were Resolved**

* Removed code duplication
* Renamed variables for clarity
* Removed unused variables
* Fixed formatting

**Review Participation**

Reviewers: Amal, Steven, Copilot 

Author: Mia, Pamela

2. [Pull Request #93](https://github.com/works-on-my-machine-390/concordia-waze/pull/93)

**Feature Summary**
* Backend endpoints for Concordia building and campus polygons

**Code Review Focus Areas**
* JSON & Constants Management
* Router & Test Setup
* Domain Naming Conventions

**How Issues Were Resolved**
* Path to the building JSON file was moved to a centralized constant.
* Unit tests updated to use SetupTestRouter to properly isolate route testing.
* Fields were renamed to match frontend conventions

**Review Participation**

Reviewers: Steven, Alexandre

Authors: Soukayna, Wissem, Alexander

3. [Pull Request #60](https://github.com/works-on-my-machine-390/concordia-waze/pull/60)

**Feature Summary**
* Implementing Authentication for backend

**Code Review Focus Areas**
* JWT Secret Management
* Terminology Consistency
* Swagger documentation

**How Issues Were Resolved**
* Replaced hard coded secret with environment variables
* Replaced all inappropriate references to “student” with “user” in source code and Swagger annotations.
* Added JWT Bearer security definition to Swagger for testing protected routes.

**Review Participation**

Reviewers: Alexandre, Steven

Author: Amal

4. [Pull Request #72](https://github.com/works-on-my-machine-390/concordia-waze/pull/72)

**Feature Summary**
* Root Navigation
* Login/Signup screens
* Reusable authentication components

**Code Review Focus Areas**
* Layout and Styling issues
* Navigation wrapper: QueryClientProvider and queryClient were temporarily removed
* Password Visibility Toggle
* Icon Management: Using Expo Vector Icons wherever possible

**How Issues Were Resolved**
* Removed marginHorizontal and adjusted SafeAreaView padding for proper button alignment.
* Re-added QueryClientProvider and QueryClient to _layout.tsx for consistency with future React Query usage.
* Updated password toggle to reflect current visibility
* Replaced most static image icons with Expo Vector Icons

**Review Participation**

Reviewer: Steven

Authors: Houda and Manel

5. [Pull Request #112](https://github.com/works-on-my-machine-390/concordia-waze/pull/112)

**Feature Summary**
* Implementing the side menu for the application which contains the user’s information as well as other tabs that are going to be implemented in future sprints.
* This is related to frontend.

**Code Review Focus Areas**
* Redundant code
* Discussion on adding a toast notification
* UI issues

**How Issues Were Resolved**
* Author clarified that backend token revocation failures are not critical for user experience.
* Ensured the locally stored token is removed regardless of network errors.
* Removed unnecessary wrapping
* Removed misalignment issue

**Review Participation**

Reviewer: Manel

Author: Steven

# Release 2
This release was focused on implementing the outdoor directions feature which includes the outdoor points of interest. 

## Top 5 Pull Requests
1. [Pull Request #139](https://github.com/works-on-my-machine-390/concordia-waze/pull/139)

**Feature Summary**
* Firebase Firestore Integration for user data
* Guest AsyncStorage 

**Code Review Focus Areas**
* Incorrect use of API
* Frontend Firebase SDK
* User struct modification
* Swagger Security for endpoints

**How Issues Were Resolved**
* Consolidated User structs: now uses domain User with id, name, email, password.
* Reset any API key needed.
* Removed frontend connection to firestore, API calls via backend only
* Added @Security BearerAuth annotation for endpoints requiring JWT.

**Review Participation**

Reviewer: Steven

Author: Amal

2. [Pull Request #155](https://github.com/works-on-my-machine-390/concordia-waze/pull/155)

**Feature Summary**
* Backend support for storing, retrieving, and clearing a user’s recent destination history

**Code Review Focus Areas**
* Input validation
* Adding tests

**How Issues Were Resolved**
* Tests were added to meet the 80% coverage criteria
* Implement a method such as validateHistoryItem()

**Review Participation**

Reviewer: Alexandre

Author: Pamela
