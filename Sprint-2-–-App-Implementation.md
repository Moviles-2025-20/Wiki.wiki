[Sprint 2 - Home](#0)
+ [1. Business questions (BQs)](#1)
+ [2. Analytics pipeline (AP)](#2)
  - [Data Source](#21)
  - [Data Ingestion](#22)
  - [Data Integration](#23)
  - [Data Storage](#24)
  - [Data Computation](#25)
  - [Data Visualization](#26)
  - [Business Questions (BQ) Visualization in Analytics Pipeline](#27)
+ [3. Architectural design (AD)](#3)
  - [Technology Stack Overview](#31)
  - [High-Level Architecture Diagram](#32)
  - [UML Component Diagram](#33)
  - [Design patterns](#36)
    * [Design patterns on Swift](#361)
      - [Singleton](#3611)
      - [Observer](#3612)
      - [Strategy](#3613)
    * [Design patterns on Flutter](#362)
      - [Singleton](#3621)
      - [Observer](#3622)
      - [Factory](#3623)
+ [4.  List of implemented features (IF)](#4)
+ [5.  Repository links](#5)
+ [6.  Ethics video](#6)
+ [7.  Contribution Table](#7)

## <a id="1"></a> 1. Business questions (BQs)
The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. 

|№|Business question|Type|Rationale| View in which it was implemented|
|--|----|----|---|---|
|1| What is the device type and operating system that causes the most app crashes in the last month?| Type 1 | Monitoring app stability helps prioritize fixes and optimize performance without involving the end user, reducing user frustration.  |Analytics Dashboard |
|2| How many days have passed since the user last interacted with the "Wish Me Luck" roulette feature?| Type 2 | Identifying how long it has been since the user used this feature, to enhance the user experience and let them know the last time they tried something new. | Wish me Luck Page/ Analytics Dashboard |
|3| How many activities from the weekly challenge has the user completed in the last 30 days?| Type 2 |This question allows the app to motivate the user with progress tracking, encouraging consistent participation.  |Weekly challenge Page / Analytics Dashboard |
|4| Does the user usually prefer indoor or outdoor activities?| Type 2 | Understanding this preference helps the app filter or prioritize event suggestions that match the user’s comfort or lifestyle.  | Profile Page / Analytics Dashboard |
|5| What percentage of users use the “Whish me Luck” feature compared to browsing the activity list manually?| Type 3 | It evaluates user behavior when searching for an event, this can inform feature improvements or removals and optimize both the event search for the user and the recommendation algorithm.  | Analytics Dashboard |
|6| Which are the most common activity types preferred among unique users in the past month?| Type * (2 and 4)| By considering each user’s unique preferences while avoiding bias from repeated participation, the app can use collective/popular trends to refine individual recommendations (Type 2). At the same time, these aggregated insights provide third parties (e.g., organizers, sponsors) with a clear view of popular activity types to better plan future events (Type 4).  | Home Page / Analytics Dashboard |

## <a id="2"></a> 2.  Analytics Pipeline 

The analytics pipeline is designed to clearly define each stage that contributes to the visualization of key business questions. To achieve this, the pipeline is structured into the following six distinct steps (up until 2.6.): 

### <a id="21"></a> 2.1. Data Source  

This stage of the pipeline is related to the sources where the data comes from. Having two principal sources, which can complement each other seamlessly:

* **Users Data:** Data collected from the user interactions and profiles to gain further intel on how the app is being used by users and which features are especially liked. It also aids in being a very appealing selling point for analytics personas which may desire to understand the population of a specific place even better. Clearly this information has to go through a very rigid privacy securement and solve concerns regarding its usage from the very appearance of its privacy policy.

* **Listings Data:** Data on items or listings when they're uploaded, including information relevant to events, food stalls or restaurants, and even activities to do on the daily located around the city. This data can help us understand trending sites, activities, or even overall visits and user retention based on descriptions.

### <a id="22"></a> 2.2. Data Ingestion  

This stage is in charge of receiving all the data from the sources, be that from user databases where we've collected the information previously; or be that from databases regarding feature utilization, events or even user habits. 

### <a id="23"></a> 2.3. Data Integration  

Once the data is ingested, it is formatted and organized to in a JSON format according to the structure of our Firebase database for collections (a NoSQL way of saving the raw data), which is the platform that manages the data storage in our case specifically. This formatting allows the data to be used by the Firebase services and managed by us to make queries and retrieve information relevant to the case we're in currently. 

### <a id="24"></a> 2.4. Data Storage 

The pipeline utilizes two core Firebase services for data storage, both located in its main platform (Firebase Console): 

* **Cloud Firestore (NoSQL):** This database stores users and listings data in a NoSQL structure, specifically in collections based on MongoDB. 

* **Cloud Storage Firebase:** Referring to buckets. This service is used for storing larger objects like the images of the products that are associated with the data, then referenced in our collections to be used later in the app. 

### <a id="25"></a> 2.5. Data Computation  

This phase of the pipeline is where the specific queries are made using the Firebase REST API. These queries use the data from Cloud Firestore and extract the most relevant things, based on the business questions and the analytical requirements. This stage involves extracting, filtering, and aggregating data nodes to derive insights and prepare it so it can be presented later on. This includes everything that has to do with turning raw data into information, using insights and structures that can help us identify patterns, behavioral practices and overall application usage to solve various questions that are important for the business per se.

### <a id="26"></a> 2.6. Data Visualization  

The final layer of the pipeline is for visualization of the data, this is made in **Firebase Analytics**, where we will present our data finalized for delivery, including graphs, charts and other methods of showing data in a digestible manner to be better comprehended and managed for its proper usage.

### <a id="27"></a> 2.7. Business Questions (BQ) Visualization in Analytics Pipeline
The following diagram shows the analytics pipeline we've contemplated in its design for it to be better understood. It includes the steps we've discussed above and expands on its connections.
![Analytics Pipeline](https://github.com/user-attachments/assets/2dd9101c-c2c8-468f-936f-3d343cfdb993)


| # | Business Question (BQ) | Type | Transformation/Queries | Implemented Visualization (Type and Details) |
|---|-------------------------|------|------------------------|----------------------------------------------|
| 1 | What is the device type and operating system that causes the most app crashes in the last month? | Type 1 | Filter last 30 days from crash logs (Crashlytics export) | Horizontal bar chart with the number of crashes by OS types and devices |
| 2 | How many days have passed since the user last interacted with the “Wish Me Luck” roulette feature? | Type 2 | Save the date when the user last used the functionality (shaking the phone or clicking the button), then compare with today’s date | Show the user the number of days since they last used it, in an interactive and attractive way |
| 3 | How many activities from the weekly challenge has the user completed in the last 30 days? | Type 2 | Count completions in the database, based on user input confirming attendance | Calendar view highlighting the days attended with color |
| 4 | Does the user usually prefer indoor or outdoor activities? | Type 2 | Collect preference during onboarding questionnaire, update dynamically with event attendance data | “Heat bar” visualization, with indoor/outdoor preference on opposite ends |
| 5 | What percentage of users use the “Wish Me Luck” feature compared to browsing the activity list manually? | Type 3 | Compute distinct users who used roulette vs. browsing in the last 30 days; show share and overlap | Bar chart comparing the proportions, in the analytics dashboard |
| 6 | Which are the most common activity types preferred among unique users in the past month? | Type (2 and 4) | Count distinct users engaging with each activity_type in the last 30 days (avoiding repeated participation bias) | Horizontal bar chart of top 5–10 activity types, segmented by preference |


<head></head>
# | Business Question (BQ) | Type | Transformation/Queries | Implemented Visualization (Type and Details)
-- | -- | -- | -- | --
1 | What is the device type and operating system that causes the most app crashes in the last month? | Type 1 | Filter last 30 days from crash logs (Crashlytics export) | Horizontal Barnhart, with the number of chrases and the OS Types and devices.
2 | How many days have passed since the user last interacted with the “Wish Me Luck” roulette feature? | Type 2 | Save the data when was the last time the user used the functionality (either shaking the phone or clicking the button), and for showing, compare the date today (at the moment) and that saved date. | Show the user the number of days since they last used it, making it interactive and attractive. 
3 | How many activities from the weekly challenge has the user completed in the last 30 days? | Type 2 | Count competition on the database, according to the interaction with the challenges (where the user gave as an input that they had attended). | Shows in the calendar the number of days the user has gone, marking with color the day that they attended.
4 | Does the user usually prefer indoor or outdoor activities? | Type 2 | During the onboarding questionaire the user inputs the preference (in each corner the indoor or outdoor), according to this they get recommendations, and also with the data collected of the events they have gone, this percentage can change | "Heat bar", in each corner the opposite types (and according to which one they prefer is closer to each extremity.
5 | What percentage of users use the “Wish Me Luck” feature compared to browsing the activity list manually? | Type 3 | Compute distinct users who did roulette vs browse in last 30 days; show share of each and overlap.| Bar chart where the time is compared, in the analytics dashboard.
6 | Which are the most common activity types preferred among unique users in the past month? | Type *(2 and 4) | Count distinct users engaging with each activity_type in last 30 days (avoiding repeated participation bias). | Horizontal barchart with the top 5–10 types, separating the segments.


## <a id="3"></a> 3. Architectural design (AD)
A complete architectural design of the system is provided using multiple diagrams, most of them following to the UML standard. The diagrams comprehensively display the architectural styles and patterns that were used, as well as the design patterns leveraged. Each diagram has an explanation that details the rationale behind the design choices.

The chosen diagrams are:

* Technology Stack Overview
* High-Level Architecture Diagram
* UML Component Diagram
* UML Class Diagrams (Swift)
* Widget/Component Diagrams (Flutter)

### <a id="31"></a> 3.1 Technology Stack Overview

Our stack targets a smooth, cross-platform experience with Firebase as the backbone and a small auxiliary API for ML/automation tasks. The diagram below summarizes the layers and integrations.

![TechStackOverview](https://github.com/user-attachments/assets/9d62393c-07bb-4635-a04d-2e54319d4b81)

#### Frontend

* **Flutter (Android-specific):** The Android client is built with Flutter (Dart), using its widget-based architecture for a reactive, fast UI and easy iteration. FlutterFire integrates core Firebase features directly into the app.

* **Swift (iOS-specific):** The iOS client is implemented in Swift (SwiftUI + platform SDKs) to provide native performance and platform-specific capabilities, integrating Firebase SDKs for auth, data, and storage.

#### Backend Services

**Firebase:** Core Firebase services power the app:
 - **Firebase Authentication:** Unified sign-in with the following **enabled providers**: Email & Password, **Google**, **Facebook**, **Twitter**, and **GitHub**. This setup supports secure login, account linking, and consistent identities across platforms.
 - **Cloud Firestore (NoSQL):** Primary data store for users, events, preferences, and app state. It provides real-time listeners, offline caching, and granular security via Firebase Rules.
 - **Cloud Storage:** Stores media assets (e.g., avatars, event images) referenced from Firestore and protected with Storage Rules.

**RESTful API (FastAPI):** A complementary Python microservice exposes endpoints for tasks that benefit from server execution (e.g., classification/pre-processing, scheduled jobs). This keeps complex logic modular, scalable, and independent of the clients.

#### Analytics

**Custom Analytics Pipeline:** The analytics pipeline tracks key user metrics, crashes, and engagement data, providing valuable insights that help answer business questions. These insights drive data-informed improvements, feature optimizations, and enhance decision-making processes for future development.


### <a id="31"></a> 3.1 High-Level Architecture Diagram
![HighLevelArchiteture](https://github.com/user-attachments/assets/035aaf63-b8e3-4ac4-8f6e-621f6bd83ddb)

The previous diagram represents a high-level architecture that we will implement this sprint in both applications, following the MVVM (Model–View–ViewModel) pattern. The solution is organized into three sections: View, ViewModel, and Model. The View is the user interface where people interact with the app. It captures UI events (for example, button taps and text input) and forwards them to the ViewModel. It also listens for property-change notifications coming from the ViewModel so the UI stays in sync with the current state.

The ViewModel acts as an intermediary between the View and the Model. It processes the UI events, applies validation and navigation decisions, and requests data or actions from the Model. When the Model updates, the ViewModel publishes the new state so the View can refresh automatically without tight coupling.

The Model encapsulates the business logic and is responsible for data access. In our case, it integrates with Firebase services: Authentication (user sign-up/sign-in), Cloud Firestore (primary store for users, events, and preferences), and Cloud Storage (media such as avatars and event images). When a task benefits from server execution, the Model can also call our FastAPI service for ML inference (e.g., classification or scoring) while using the current Firebase identity for secure access.

In addition, the architecture includes an Analytics lane. The ViewModel emits standardized events and user properties to an Analytics service, which forwards them to Firebase Analytics for engagement metrics and to Crashlytics for stability tracking. These signals feed the analytics pipeline described in previously, enabling the BQ to be answered without coupling the UI to reporting tools.

### <a id="32"></a> 3.2 UML Component Diagram
![ComponentDiagram-Swift](https://github.com/user-attachments/assets/4097fd94-98e6-4d49-be08-9e91a9540889)

The diagram above is a UML components diagram for both mobile applications. A component is a self-contained unit that exposes clear interfaces and fulfills a specific role. In our architecture, the Flutter Mobile Application and the Swift Mobile Application act as client components that depend on two provider families:

1. **Firebase SDK (decomposed into sub-components)**

* Cloud Firestore (Database): stores users, events, preferences, and app state.
* Firebase Storage: keeps media assets (e.g., event images, avatars) referenced from Firestore.
* Firebase Authentication: manages identities and secure sign-in across providers.
* Firebase Analytics: collects engagement and stability signals used by our analytics pipeline.

2. **Event Recommendation API (Web Service)**

* Encapsulates our recommendation model behind an HTTP endpoint.
* Each client sends user/context features (e.g., preferences, free-time slots, location/time) and receives a ranked list of events with scores and metadata.
* Centralizing the model here lets both apps reuse the same logic, scale it independently, and improve recommendation quality without changing the clients.

**Interfaces & connectors:** The lollipop symbols on Firebase and the API denote provided interfaces (their public SDK/HTTP contracts). The socket symbols on the client apps denote required interfaces. The connectors show each client binding to the same provider interfaces, ensuring consistent behavior and parity across platforms.

**Justification:** This componentization cleanly separates concerns: clients handle UI, Firebase handles identity/data/media/analytics, and the Recommendation API handles ML inference. The result is better maintainability, consistent cross-platform behavior, and operational scalability.

### <a id="33"></a> 3.3 Design patterns
To keep both apps easy to maintain and consistent, we used the same high-level approach (MVVM + reactive state) and then picked platform-friendly patterns where they fit best. We split the work by platform—iOS (Swift/SwiftUI) and Android (Flutter)—and aimed for feature parity (auth, data, recommendations, analytics). Where the ecosystems differ, we chose patterns that reduce coupling, improve testability, and make future changes safer: Singleton for shared services, Observer for UI reactivity, and Factory/Strategy when we need interchangeable behaviors.

We also rely on third-party managed services to move faster and increase reliability:

* Firebase Authentication, Firestore, Storage, and Analytics handle identity, data, media, and telemetry through battle-tested SDKs.
* When helpful, we consult external APIs (e.g., location/maps or similar) to power context-aware features.

In addition, we moved the heavy recommendation logic to a separate web service that the apps call over HTTP. Practically speaking, the apps keep the UI and light orchestration, while the server runs the recommendation model. This setup—together with our third-party services—lets us:

* Update the model without shipping a new app
* Scale each piece independently (Firebase scales auth/data; our service scales ML)
* Reuse the same endpoint from both iOS and Android
* Keep secrets and model weights on the server, improving security and compliance

Each diagram below includes its rationale to show how the pattern and the third-party services work together: the clients focus on UI, Firebase handles identity/data/media/analytics, and the recommendation service focuses on ML, giving us cleaner boundaries, consistent behavior across platforms, and space to grow.

#### <a id="331"></a> 3.3.1 Design patterns on Swift

##### Class Diagram: Singleton pattern
![Singleton-Swift](https://github.com/user-attachments/assets/a150934c-2f7d-46b7-b544-557a8f7e741a)

The previous diagram represents the Singleton pattern implemented for the authentication layer through the AuthService class, which wraps the Firebase Authentication SDK. This pattern guarantees consistent access to the same instance across the application. By restricting construction to a single instance, the app avoids the overhead and risks of creating multiple auth clients that could lead to resource waste or inconsistent state.

In our case, the AuthService singleton ensures that all modules—LoginView, RegisterView, HomeView, and their view models—reference the same authentication service, centralizing sign-in, sign-out, password reset, and provider login logic. This centralization simplifies maintenance: changes to auth logic are made once in AuthService and immediately apply everywhere, lowering the chance of divergent behavior or bugs.

Moreover, the singleton improves accessibility of critical functionality. Any part of the app (typically through AuthViewModel) can call AuthService.shared without instantiating new objects or passing dependencies around manually. This promotes code reuse and consistency, and it keeps global state (the signed-in user and auth state stream) in one place, contributing to cleaner, more maintainable code over time

##### Class Diagram: Observer pattern
![Observer-Swift](https://github.com/user-attachments/assets/fde3a0da-5ea7-4a7e-851a-a2009e3439d0)

This previous diagram represents the Observer pattern in the login view specifically, where the View is constantly reviewing the state of AuthViewModel, where most of the logic is presented. In this case, we have a diagram going all the way to the model, where the structure is taken from, and the AuthService, which is in charge of communicating with Firebase to emit the authorizations. This pattern shows up in a lot of other places in the code, but this was one of the easiest to show because of how early in the app it shows up. Let's break down how the flow works at runtime:

- AuthService subscribes to Firebase’s auth state listener and emits values through AsyncStream.
- AuthViewModel consumes the AsyncStream via for await, updates its @Published properties (user, isFirstTimeUser, etc.).
- SwiftUI automatically observes AuthViewModel (via @EnvironmentObject/@ObservedObject) and re-renders dependent views when @Published values change.
- LoginView additionally observes changes to isAuthenticated with .onChange to trigger navigation.
- CountdownView observes a Timer publisher with .onReceive to time the auto-redirect.

This provides us with a pattern where the view is able to update itself by looking for changes in the viewModel, who's responsible for the logic itself. Now, this is useful in many ways, but it has to be well-maintained. We have to create closures of the observables to prevent leaks, as well as avoiding the use of resources even when it is not necessary.



##### Class Diagram: Factory pattern

![Factory pattern](https://github.com/user-attachments/assets/a540e82a-0666-4b1b-9afd-3b419947e331)

The Factory Pattern implemented in this project addresses a critical code duplication issue where five different ViewModels (WeeklyChallengeViewModel, UserInfoViewModel, EventListViewModel, HomeViewModel, and WishMeLuckViewModel) contained identical 80+ line methods for parsing Firestore documents into Event objects. The EventFactory class centralizes this complex object creation logic by providing static factory methods that accept either QueryDocumentSnapshot or DocumentSnapshot inputs and return fully-constructed Event instances with all nested components (EventLocation, EventSchedule, EventMetadata, EventStats, and EventCost). This design decision was made to improve maintainability, eliminate redundancy, and establish a single source of truth for Event creation logic. The factory employs method overloading to handle different Firestore document types and delegates parsing of nested components to specialized private methods, ensuring separation of concerns. By implementing this pattern, we reduced the codebase by approximately 240 lines of duplicated code while making future modifications to Event parsing significantly easier, as changes now only need to be made in one location rather than across five separate ViewModels.

#### <a id="332"></a> 3.3.2 Design patterns on Flutter

##### Class Diagram: Singleton pattern

##### Class Diagram: Observer pattern
![Observer pattern](https://github.com/user-attachments/assets/08f581c3-00b1-4a25-a3fe-b7724624b5c4)

The previous diagram represents the implementation of the Observer pattern in the Flutter application for managing state changes in the FreeTime feature. In this case, the Observer pattern is used to establish a one-to-many relationship between the ⁠ FreeTimeViewModel ⁠ (the subject) and multiple UI components (the observers), such as ⁠ FreeTimeView ⁠ and ⁠ EventCard ⁠. This pattern allows the ViewModel to automatically notify all dependent views when the state changes, keeping the UI synchronized without manual updates.

The ⁠ FreeTimeViewModel ⁠ extends ⁠ ChangeNotifier ⁠ and maintains state like available events and free time slots. When data is loaded from Firestore, the ViewModel calls ⁠ notifyListeners() ⁠, which triggers all subscribed widgets to rebuild automatically. The ⁠ Provider ⁠ package acts as an intermediary, managing subscriptions and ensuring only listening widgets are updated. Additionally, this pattern makes the system easier to extend, which means that if you need to add another view that depends on the same data, you simply use ⁠ context.watch<FreeTimeViewModel>() ⁠ without modifying existing code.

In practice, this provides a consistent and maintainable approach to managing reactive state throughout the application, while keeping UI components decoupled from each other and focused solely on presentation. This same architectural pattern has been applied to other features in the system, such as event management, user profiles, and notification handling.

##### Class Diagram: Factory pattern
![Factory pattern on swift](https://github.com/user-attachments/assets/874da899-3d32-4c1b-bcec-b3a29a0b1d7c)

The previous diagram represents the implementation of the factory pattern in the Flutter application for handling Firebase Authentication. In this case, the Factory pattern is used to encapsulate the creation of different authentication providers such as Google, GitHub, and another form. This pattern allows to centralize the entry point of the authentication process, keeping the code decoupled from the specific authentication implementations. Additionally, it makes the service easier to extend, which means that if you need to add another type of authentication you only update the factory, not the entire application logic.  

In practice, this provides a consistent and maintainable approach to managing multiple authentication flows within Firebase, while keeping the rest of the app independent of provider-specific details. 

## <a id="4"></a> 4. List of implemented features (IF)
| id | Feature | View | Description | Requirements met |
|----|---------|------|-------------|-----------------|
| 1 | User Authentication | Found as soon as a login option is selected (LoginView) | Allows users to authenticate via different authentication providers. The app supports three OAuth providers: Google, GitHub, and Facebook/Microsoft, giving users flexibility in how they access the platform securely | e. User authentication (3 providers EACH APP) |
| 2 | Event Listing | Found on the Event List page (EventListView) accessible via the second tab in the bottom navigation bar | Displays a comprehensive list of all available events in the platform. Users can browse through events and search to find activities what match their interests. The list view provides a quick overview of multiple events simultaneously | f. Functionality that uses external services (Database)|
| 3 | Event Detail | After selecting any event from the list of events (EventDetailView), the complete information is displayed | Shows all detailed information about a selected event, including description, location, time, category, and other relevant details. This view provides users with everything they need to know about an activity before deciding to participate | f. Functionality that uses external services (Database) |
| 4 | Event Recommendations | Recommendations are shown on the Home Screen (List de eventos view) | The application displays a curated list of recommended events tailored to each user. Using ML algorithms, the app analyzes user preferences, past behavior, and activity patterns to suggest the top 5 most relevant activities for the user on that day | d. Smart feature functionality (ML Model - we implement the model and exposed the API) |
| 5 | Wish Me Luck Roulette | Found in its own dedicated page, accessible via tab 3 (WishMeLuckView) | A one-tap "Try Something New" feature (also if the user shakes the phone) that recommends events from categories the user hasn't explored recently. Uses the device's accelerometer for an interactive roulette-style selection experience. The system maintains a rolling history of recently completed categories per user and samples from unexplored options, encouraging users to diversify their activities. | a. Sensor-using functionality (Accelerometer)<br>d. Smart feature functionality |
| 6 | Days Since Last Wish Me Luck | Found in the Wish Me Luck page, tab 3 (WishMeLuckView) | Tracks and displays how many days have passed since the user last interacted with the "Wish Me Luck" roulette feature. This type 2 question provides users with insights about their engagement patterns and encourages them to regularly explore new activities | b. Type 2 question functionality<br>f. Functionality that uses external services (Database) |
| 7 | Weekly Challenge Tracker | Found in the Weekly Challenge view, accessible from the main navigation | Tracks and displays how many activities from the weekly challenge the user has completed. This gamification feature encourages users to try different events regularly and provides quantitative feedback on their participation. | b. Type 2 question functionality<br>f. Functionality that uses external services (Database) |
| 8 | User Profile Display | Found in the Profile screen (ProfileView), accessible via the 4th tab in the bottom navigation bar | Displays the user's profile information including their personal details, and preferences. This centralized view allows users to see and manage their account information | f. Functionality that uses external services (Database) |
| 9 | Indoor/Outdoor Preference Analysis | Found in the Profile screen (ProfileView), the 4th tab in the bottom navigation bar | Displays whether the user typically prefers indoor or outdoor activities based on their participation. This type 2 question provides users with insights about their activity preferences, helping them understand their behavioral tendencies and discover events that match their natural inclinations | b. Type 2 question functionality<br>f. Functionality that uses external services |
| 10 | Map View with Location-Based Recommendations | Accessible by toggling the map feature in the Event List view (MapView) | Displays events visually on an interactive map interface, showing where activities take place geographically. The map recommends 5 events near the user's current location, leveraging context-awareness to help users discover nearby activities. Users can calculate distances and understand the spatial distribution of available events | a. Sensor-using functionality (GPS)<br>c. Context-aware functionality |
| 11 | Comment Upload with Camera | Found when leaving a comment on an event, accessible inside EventDetail after pressing the "Leave a review" button (AddCommentView) | Allows users to upload comments and reviews about events they've attended, with the ability to attach photos using the device's camera or photo library. This sensor-using functionality makes reviews more interactive and visual, enabling users to share their experiences more richly with the community | a. Sensor-using functionality (Camera)<br>f. Functionality that uses external services (Database) |
| 12 | Event Recommendations Based on User's Free Time | Recommendations are shown on the Home Screen (List de eventos view) | The application displays a curated list of recommended events tailored to each user's available schedule. Using context-aware algorithms, the app analyzes the user's free time slots and calendar availability, then suggests the most relevant activities that fit within their schedule. | c. Context-aware functionality |

## <a id="5"></a> 5. Repositories link
* [Swift Implementation](https://github.com/Moviles-2025-20/Swifties)
* [Flutter Implementation](https://github.com/Moviles-2025-20/Flutter)
* [Back]()
* [Analytics]()

## <a id="6"></a> 6. Ethics Video
[Ethics video](https://youtu.be/t5FiuvFhYY0)

## <a id="7"></a> 7. Contribution table
Our team intentionally divided the work equitably across all members. Because many deliverables were co-created, raw activity metrics (such as number of: commits, pull requests, and issues) are not reliable indicators of individual contribution. Working styles varied: some teammates made fewer, larger commits while others preferred many small commits; some split tasks into granular bug-fix issues, while others addressed multiple items in a single PR. We also paired on tasks and invested time in reviews and coordination, which those metrics don’t fully capture.

To provide a fair, transparent view, we compiled the contribution matrix in the linked Excel file. It itemizes deliverables and ownership, and shows that responsibilities were planned and executed evenly. Every teammate contributed meaningfully across research, design, implementation, and documentation.

[Work Distribution](https://uniandes-my.sharepoint.com/:x:/g/personal/n_villegasc_uniandes_edu_co/ER9Vfrz4ePdCsCVoxzeOBIoBrZWI1Fwkbgh0DI3KSihIwg?e=shpmXV)
