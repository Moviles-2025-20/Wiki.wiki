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

## Event Storage (Public Events)
*Implemented by Carol Florido*

The `EventStorageService` manages the persistence of public events fetched from the backend API using SQLite database storage with multithreaded operations.

### SQLite Database with Background Threading
The service leverages `EventDatabaseManager` to perform all database operations on background threads, preventing UI blocking during save/load operations. When events are fetched from the API, they're stored asynchronously using the `saveEventsToStorage(_:completion:)` method, which encodes event objects and writes them to the SQLite database. A timestamp is saved to `UserDefaults` to track when the data was last updated, enabling cache validation strategies.

### Asynchronous Loading Pattern
Event retrieval is handled through the `loadEventsFromStorage(completion:)` method, which executes database queries on a background thread and returns results via a completion handler. This pattern ensures the main thread remains responsive while potentially large datasets are being decoded from SQLite. The service includes a deprecated synchronous version for backward compatibility, though it uses semaphores which can cause performance issues.

### Cache Invalidation Strategy
The storage includes built-in cache management through timestamp tracking. The `getLastUpdateTimestamp(completion:)` method allows the app to determine if cached data is stale based on business logic requirements. The `clearStorage(completion:)` method provides a way to purge all cached events when refresh is needed, removing both the SQLite records and the associated timestamp from `UserDefaults`.

---

## User Event Storage (Personal Calendar & Free Time)
*Implemented by Carol Florido*

The `UserEventStorageService` handles user-specific data including personal calendar events and free time slots, implementing a user-scoped storage approach with automatic expiration.

### User-Scoped Key Management
All data is stored in `UserDefaults` with user-specific key prefixes (e.g., `user_events_userId`, `user_free_time_slots_userId`). This isolation strategy ensures that when multiple users interact with the app or when users switch accounts, their personal data remains separated. The `saveUserEventsToStorage(_:freeTimeSlots:userId:)` method encodes both events and free time slots using `JSONEncoder` with ISO8601 date formatting, then persists them under unique keys for each user.

### Time-Based Expiration (12-Hour Window)
User event storage implements a shorter expiration window compared to public events, set at 12 hours. This is because user preferences and calendar availability change more frequently than public events. When loading data via `loadUserEventsFromStorage(userId:)`, the service first checks the stored timestamp and calculates hours elapsed. If data has expired, it automatically triggers `clearStorage(userId:)` and returns `nil`, forcing a fresh fetch from the backend.

### Dual Data Structure Persistence
The service manages two related but distinct data types: `Event` objects (user's calendar commitments) and `FreeTimeSlot` objects (available time windows). Both are converted to `Codable` representations (`CodableEvent` and `CodableFreeTimeSlot`) before encoding, ensuring clean JSON serialization. The `loadUserEventsFromStorage(userId:)` method returns a tuple containing both decoded arrays, maintaining the relationship between scheduled events and calculated free time.

### Storage Monitoring & Debugging
The service provides comprehensive monitoring through `getStorageInfo(userId:)`, which returns a `UserEventStorageInfo` struct containing the last update timestamp, expiration status, and calculated age in hours. The `debugStorage(userId:)` method prints detailed information about data size, record counts, and storage age, facilitating troubleshooting during development. Additionally, `getStorageSize(userId:)` calculates total bytes consumed by user data in `UserDefaults`.

---

## Weekly Challenge Storage
*Implemented by Carol Florido*

Weekly challenges represent time-sensitive content that requires careful cache management to balance freshness with performance.

### Weekly Refresh Cycle
Weekly challenges are stored with a 7-day validity period, aligning with their content lifecycle. The storage service (pattern similar to `EventStorageService`) saves challenge data when fetched from the backend and associates a timestamp. Before displaying cached challenges, the app validates that the timestamp is within the current week, ensuring users don't see outdated challenge information.

### Challenge-Specific Data Structures
Challenge objects include metadata like start dates, end dates, participant lists, and progress tracking. When encoding for storage, all related data is serialized together using `JSONEncoder`, maintaining referential integrity. Upon loading, the service reconstructs complete challenge objects with all associated data, ready for immediate display without additional API calls.

### Conditional Cache Invalidation
The challenge storage implements smart invalidation logic. If a user completes a challenge or new participants join, the cache is selectively cleared for that specific challenge while preserving other cached challenge data. This granular approach reduces unnecessary data loss and minimizes redundant API requests. The `clearStorage()` method can target specific challenge IDs or clear all challenges when a weekly rollover occurs.

---

## Cross-Component Storage Strategy

### Unified Threading Model
All three storage components leverage the `ThreadManager` singleton to coordinate background operations, ensuring database and file I/O never blocks the UI thread. This centralized approach prevents race conditions and provides consistent performance characteristics across the app.

### Memory-Efficient Encoding
By using `Codable` protocols and `JSONEncoder`/`JSONDecoder`, the storage services minimize memory footprint while maintaining type safety. Large event collections are never kept entirely in memory during encoding; instead, they're streamed directly to storage, reducing peak memory usage during save operations.

### Defensive Error Handling
All storage operations include comprehensive error handling with fallback behaviors. If decoding fails due to data corruption or schema changes, the service automatically clears corrupted data and logs the error, preventing app crashes. Methods return optionals or use completion handlers with `nil` results to signal failures, allowing calling code to gracefully handle storage issues.

#### Flutter

## <a id="5"></a> 7 & 9f. Caching


## <a id="6"></a> 10. Ethics Video


