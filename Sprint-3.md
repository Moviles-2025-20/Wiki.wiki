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
![Scenario1](https://github.com/user-attachments/assets/6d6b0ded-75c6-49cd-b7b8-736ad1aa3e8e)

### 4 & 9e. Concurrency or Multi-Threading
#### Swift
#### Flutter

## <a id="4"></a> 5 & 9d. Local Storage
#### Swift
## Event Storage - SQLite Database with Background Threading
*Implemented by Carol Florido*

The `EventStorageService` manages the persistence of public events fetched from the backend API, serving as the primary cache layer for community-wide event information. Public events are stored in a SQLite database rather than `UserDefaults` due to the volume and complexity of event data. SQLite provides better performance for querying and filtering large datasets, and its relational structure allows for efficient storage of events with multiple attributes such as title, description, date, location, and participants. This decision ensures the app can handle hundreds of events without performance degradation, making it scalable as the user community grows.

All database operations execute on background threads to maintain UI responsiveness. Since event data can be substantial, synchronous storage operations would cause noticeable lag during app launch or data refresh. The asynchronous architecture allows users to continue interacting with the app while events are being saved or loaded in the background, providing a smooth user experience even when processing large amounts of data. A simple timestamp stored in `UserDefaults` tracks when event data was last refreshed. This lightweight approach allows the app to quickly determine if a full refresh is needed without querying the entire database. When events are older than the defined threshold, the app fetches fresh data from the API, ensuring users see current information while avoiding unnecessary network requests that would drain battery and consume data.

---

## User Event Storage - UserDefaults with JSON Serialization
*Implemented by Carol Florido*

The `UserEventStorageService` handles user-specific data including personal calendar events and available time slots, implementing a privacy-focused, user-isolated storage model. Each user's events and free time slots are stored with unique identifiers to prevent data leakage between accounts. This design decision supports multi-user scenarios and ensures that when users log out or switch accounts, their personal schedule information remains private and isolated. The scoping strategy also simplifies data cleanup when a user logs out, as all user-specific keys can be removed in a single operation without affecting other users' cached data.

User events are stored in `UserDefaults` using JSON encoding, which was chosen for its simplicity and speed. Unlike public events that require database querying capabilities, user-specific data volumes are relatively small, typically containing dozens of events rather than hundreds. `UserDefaults` provides instant synchronous access to this data, making it immediately available when the app launches or when the user navigates to their schedule. The JSON format also simplifies debugging and data inspection during development, allowing developers to easily view and modify stored data during testing phases without requiring database tools.

User event data expires after 12 hours, significantly shorter than public events. This aggressive expiration policy reflects the dynamic nature of personal schedules—users frequently add, modify, or cancel appointments throughout the day. By enforcing a 12-hour refresh cycle, the app ensures that recommendations and availability calculations are based on current user preferences rather than stale calendar data. This is particularly important for the app's core functionality of finding mutual free time between users, where outdated availability information could lead to incorrect suggestions and missed opportunities for coordination.

Personal events and free time slots are stored together but as separate JSON arrays within the same storage operation. This separation allows the app to independently access calendar commitments without recalculating free time, and vice versa. However, when both need updating, they're saved atomically to maintain consistency—ensuring free time slots always reflect the current event schedule. This dual structure also supports the app's logic for distinguishing between blocked time (events) and available time (free slots) when coordinating meetups. The lightweight nature of `UserDefaults` makes these read operations extremely fast, enabling real-time schedule updates as users interact with the app.

---

## Weekly Challenge Storage - Realm Database with Object Relationships
*Implemented by Carol Florido*

The `WeeklyChallengeStorageService` uses Realm as its persistence layer, leveraging Realm's object-oriented database capabilities to handle the complex relationships inherent in challenge data. Weekly challenges involve multiple interconnected entities: the challenge itself, participant lists, individual user progress, completion status, and time-bound metadata. Realm's native support for object relationships and automatic updates makes it ideal for modeling this interconnected data, allowing the app to efficiently query challenges by status, filter by participant, and track real-time progress without complex SQL joins or manual data synchronization.

Challenge data is cached for up to 7 days, matching the natural lifecycle of weekly challenges. This design prevents users from seeing expired challenges while maximizing cache hit rates during the active challenge period. The weekly boundary also simplifies cache invalidation logic—when a new week begins, all challenge data is automatically considered stale and is refreshed on the next app launch, ensuring users always start fresh weeks with current challenge information. Realm's built-in query capabilities make it easy to filter out expired challenges based on date ranges, providing clean separation between current and historical challenge data.

Unlike the all-or-nothing approach used for public events, weekly challenge storage implements granular invalidation through Realm's flexible update mechanisms. When a user joins or completes a specific challenge, only that challenge object is updated in the Realm database while preserving other cached challenge data. This selective strategy reduces redundant API calls while ensuring users see their latest participation status immediately. For example, if a user completes one challenge, the app updates only that challenge's progress object in Realm without re-fetching all other challenges they're monitoring. Realm's live objects feature means that any UI displaying challenge data automatically reflects these updates without manual refresh logic.

Realm was chosen over SQLite or `UserDefaults` for challenges because of the data's complexity and mutation frequency. Challenges are not simply read and displayed—they're actively updated as users progress, with participant lists growing, completion percentages changing, and status flags toggling. Realm's object-oriented approach means these updates can be performed on individual properties without serializing and deserializing entire objects, significantly reducing storage I/O overhead. Additionally, Realm's thread-safe architecture allows background synchronization with the API while users continue viewing and interacting with challenge data on the main thread, providing a seamless experience even during network updates.


#### Flutter

## <a id="5"></a> 7 & 9f. Caching


## <a id="6"></a> 10. Ethics Video


