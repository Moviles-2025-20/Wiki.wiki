[Sprint 3 - Home](#0)
+ [1.  List of implemented features (IF)](#1)


## <a id="1"></a> 9.a List of implemented features (IF) Sprint 2 and 3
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

## <a id="2"></a> 3 & 9b. Business Questions
The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented.

Because our team is split across two implementation languages, each member implemented one Business Question (BQ) in both languages. We have three members, so we produced three unique BQs, each delivered twice (once per language), which satisfies the rule “X = number of group members” while aligning with the bilingual scope of the project. All three BQs are different from the Sprint 2 deliverable and were derived from the Sprint 1 definition, staying within the allowed cap per question type. This approach ensures fair individual contribution, language parity, and clear traceability for the Viva voce.

|№|Business question|Type|Rationale| View in which it was implemented|
|--|----|----|---|---|
|1| How many times has the user requested directions to an event location through the map?| Type 3 |  | Analytics Dashboard |
|2| Which are the best and worst rated events in a month?| Type 4 |  |Analytics Dashboard |
|3| How often does the user open the campus map feature per week?| Type * (Type 1 & 3) | This question tracks raw, system-level behavior so it functions as a Type 1 telemetry KPI. At the same time, because it focuses on a single feature (the campus map), the results directly guide product decisions (Type 3): whether to surface the map more prominently, fix UX friction or performance regressions, target specific segments of user, or even deprecate it (if is not frequently use) and pre/post-release comparisons. |Analytics Dashboard |


## <a id="3"></a> 1, 6 & 9c. Eventual Connectivity
### Eventual Connectivity Scenarios
| ID | Title                    |                                                   Event Description                                                  |                                                 System Response                                                 |                     Possible Antipatterns                     | Caching and Retrieving Strategy | Stored Data Type |
|----|--------------------------|:--------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------:|:-------------------------------:|:----------------:|
| 1  | No connectivity on login | The user is trying to log in with any third-party method in the app but has no internet connection (Wi-Fi or mobile) | Network only: The system does not allow login and informs the user to try again when a connection is available. | Anti-pattern #6 & #10: Redirection without connectivity check | Doesn't apply | Doesn't apply|
|    |                          |                                                                                                                      |                                                                                                                 |                                                               |                                 |                  |
|    |                          |                                                                                                                      |                                                                                                                 |                                                               |                                 |                  |

### Eventual Connectivity Diagrams
The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.

#### Scenario 1
![Scenario1](https://github.com/user-attachments/assets/1c736931-456e-4c11-bb2b-04106461de02)

### 4 & 9e. Concurrency or Multi-Threading
#### Swift
#### Flutter

## <a id="4"></a> 5 & 9d. Local Storage
#### Swift
#### Flutter

## <a id="5"></a> 7 & 9f. Caching


## <a id="6"></a> 10. Ethics Video


