Sprint 3 Wiki – Index
[Sprint 3 Home](#0)
* [1. List of Implemented Features (IF)](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#1)
* [2. Business Questions (BQ)](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#2)
* [3. Eventual Connectivity](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#3)
* [4. Concurrency or Multi-Threading](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#4)
* [5. Local Storage](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#5)
* [6. Caching](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#6)
* [7. Ethics Video](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#7)
* [8. Repository Links](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#8)
* [9. Work Distribution](https://github.com/Moviles-2025-20/Wiki/wiki/Sprint-3/_edit#9)


# <a id="1"></a> 9.a List of implemented features (IF) Sprint 2 and 3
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

# <a id="2"></a> 3 & 9b. Business Questions
The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented.

Because our team is split across two implementation languages, each member implemented one Business Question (BQ) in both languages. We have three members, so we produced three unique BQs, each delivered twice (once per language), which satisfies the rule “X = number of group members” while aligning with the bilingual scope of the project. All three BQs are different from the Sprint 2 deliverable and were derived from the Sprint 1 definition, staying within the allowed cap per question type. This approach ensures fair individual contribution, language parity, and clear traceability for the Viva voce.

|№|Business question|Type|Rationale| View in which it was implemented|
|--|----|----|---|---|
|1| How many times has the user requested directions to an event location through the map?| Type 3 | he map’s navigation feature to assess engagement with real-world event locations. Tracking these requests helps identify how users rely on in-app navigation, which events generate more on-site interest, and potential usability or accessibility issues in the map integration. Insights guide product decisions, such as improving map performance, refining event details, or optimizing the route-request experience. | Analytics Dashboard |
|2| Which are the best and worst rated events in a month?| Type 4 | By analyzing monthly event ratings, the organization can identify which events consistently receive high engagement and satisfaction, as well as those that perform poorly. These insights can be monetized or strategically leveraged in several ways: For example, attract sponsors, featured in premium recommendations, or used to negotiate partnerships with third-party event organizers. Conversely, identifying low-rated events helps refine the event curation process, improve quality standards, and provide feedback to partners or vendors. This insights can be used to improve user experiences, attract sponsors or experts, apply marketing strategies, target specific audiences, or cohost events aligned with user preferences.  |Analytics Dashboard.  |
|3| How often does the user open the campus map feature per week?| Type * (Type 1 & 3) | This question tracks raw, system-level behavior so it functions as a Type 1 telemetry KPI. At the same time, because it focuses on a single feature (the campus map), the results directly guide product decisions (Type 3): whether to surface the map more prominently, fix UX friction or performance regressions, target specific segments of user, or even deprecate it (if is not frequently use) and pre/post-release comparisons. |Analytics Dashboard |


# <a id="3"></a> 1, 6 & 9c. Eventual Connectivity
## Eventual Connectivity Scenarios
| ID | Title                    |                                                   Event Description                                                  |                                                 System Response                                                 |                     Possible Antipatterns                     | Caching and Retrieving Strategy | Stored Data Type |
|----|--------------------------|:--------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------:|:-------------------------------:|:----------------:|
| 1  | No connectivity on login | The user is trying to log in with any third-party method in the app but has no internet connection (Wi-Fi or mobile) | Network only: The system does not allow login and informs the user to try again when a connection is available. | Anti-pattern #6 & #10: Redirection without connectivity check | Doesn't apply | Doesn't apply|
| 3 | No connection when getting or sending email validation | User is trying to verify their email, but because of internet connection, cannot receive nor send it again. | As it is impossible to send an email via Firebase to the email, the app simply shows an unavailability message. | Anti-pattern #6 & #10: Redirection without connectivity check. | Doesn't apply. | Doesn't apply. |
| 4   |    No connection on the home page    |  The user loads the home page but has no internet connection (Wi-Fi or mobile).  | Cache then network: The app caches and saves in local storage the recommended events that were at least once fetched from the back end. The app looks first if the recommended events are in cache, if not it looks in local storage and finally on the network. If the events are either on cache or local storage, the app does a background fetch to update the events.    |  Anti-pattern #3 Non-informative message | Cache recommended events information using LRU/NSCache, and update when the app has access to the internet.  |   Save the information related to the recommended events in a NoSQL local file in flutter, and the relational database in iOS (SQLite). The events were also saved in cache.  |
| 5 | no connection in the weekly challengue | The user loads the weekly challengue but has no internet connection (Wi-Fi or mobile). | Network only: The system does not allow the use of the weekly challengue and informs the user to try again when a connection is available. | Anti-Pattern #4: Lost Content | Doesn't apply| Doesn't apply|
| 6  |   No connectivity on Free Time Events    |  The user tries to view Free Time Events but has no internet connection (Wi-Fi or mobile).  | Cache then network: The system retrieves and displays the three most recent events that match the user’s available time slots and are closest to occurring. These are stored from the last online session. If connectivity returns, the app performs a background refresh.    |  Anti-pattern #3 Non-informative message | The three Free Time Events are stored in both the LRU cache and update when the app has access to the internet.  |   Save the information related to the free time events in a NoSQL local file in flutter, and the relational database in iOS. The events were also saved in cache.  |
| 7 | No connectivity on the Wish Me Luck | The user opens the Wish Me Luck view or tries to trigger a recommendation (shake or tap) without internet (Wi-Fi or mobile). | Partial offline. The “Days since last Wish” card uses a three-layer fallback—in-memory cache → local DB (Realm) → network (to show the last known counter with a “Last updated” timestamp and background refresh when connection returns). The roulette action (shake/tap) is temporarily disabled offline with a persistent notice explaining it needs connectivity, and auto-enables on reconnection. | Anti-Pattern #4: Lost Content; Anti-Pattern #3: Non-informative message; Anti-Pattern #7: Unavailable functionality after connection recovery (prevented via auto-enable). | Swift: three-layer retrieval for the counter (Cache with Hashmap → Realm local DB → Firebase). No caching for the personalized recommendation (network-only); the trigger is blocked offline. | Per-user DaysSinceLastWish (integer + timestamp) in Realm; no local storage for recommendation payloads (not yet 👀) |
|  9  |   No connectivity on the map  | The user is trying to use the map function but has no internet connection (Wi-Fi or mobile). | Network only: The system does not allow the use of the map and informs the user to try again when a connection is available.  On Swift, it is still principally network dependant, but the map and the events are cached (certain grid of the map), and the user gets notified they are not connected.   |  Anti-Pattern #4: Lost Content |   Swift: Cached thanks to using the native iOS Map, where it automatically caches certain part of the map | Doesn't apply |
|10| No connectivity on the Detail event | The user selected an event and wanted to see its details, including comments and detailed information. | The app searches for the event’s data in the local database. If found, all information (id, image, description, stats) is displayed. If not found locally, an error message is shown | Anti-Pattern #3: Non-informative message | Doesn't apply | Save the information related to the detail event in SQLite for offline persistence |
| 11 | No connection when leaving a comment | User is leaving a review on an event, but loses internet connection while doing so, leaving the comment unable to properly be uploaded. | The app starts by caching the information to be able to access it later and then upload it properly. Then saves it to local storage and whenever connection is reestablished, uploads it to Firebase. | Anti-pattern #4: Lost content (comment being lost before getting connection back again). | For caching, uses LRU, then loads it in Realm (key-value) and whenever connection is re-established, the queue of comments loaded on device is uploaded finally. | Uses LRU in a JSON format for the information of the comment, same as in Realm, which instead of basic caching, uses a key-value DB. |
| 12 | No connectivity on Profile | The user opens their profile page but has no internet connection (Wi-Fi or mobile). | Cache-first local DB: The app searches for the user’s data in the local database. If found, all information (name, major, preferences, and profile picture) is displayed and can be edited, this are saved offline and synced when internet is restored. If not found locally, an error message is shown and if the profile was loaded earlier and internet is lost, only the photo can be modified, since it is stored in SharedPreferences and later synced to Firebase. (For Swift), uses caching strategy with NSCache, and then SQLite as a local storage option. |  Anti-Pattern #4: Lost Content | For iOS, caching is done via NSCache, which is used as a default option in Swift. Then, uploads properly with the local storage option. | User profile data (name, major, gender, categories, photo path) stored in SQLite for offline persistence, in flutter SharedPreferences is also used. |

## Eventual Connectivity Diagrams
The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.

### Scenario 1
![Scenario1](https://github.com/user-attachments/assets/6d6b0ded-75c6-49cd-b7b8-736ad1aa3e8e)

### Scenario 3
![Scenario3](https://github.com/user-attachments/assets/9020cb54-7c59-4179-a053-a4e0587cd298)

### Scenario 4
![Scenario4](https://github.com/user-attachments/assets/9aab18c3-6ec7-4fd2-af61-f0b4aa025d4d)

### Scenario 5
![Scenario5](https://github.com/user-attachments/assets/9fa1a0c3-8b7b-4114-af07-68751e332f5f)

### Scenario 6
![Scenario6](https://github.com/user-attachments/assets/9aab18c3-6ec7-4fd2-af61-f0b4aa025d4d)

### Scenario 7
![Scenario7](https://github.com/user-attachments/assets/965e325d-eb5e-4b8b-b47c-3bf6b2c311ab)


### Scenario 9
![Scenario9](https://github.com/user-attachments/assets/6d6b0ded-75c6-49cd-b7b8-736ad1aa3e8e)

### Scenario 10
![Scenario10](https://github.com/user-attachments/assets/472cd7c1-38e3-4ccb-9e5e-1e3499d47e88)

### Scenario 11
![Scenario11](https://github.com/user-attachments/assets/9aab18c3-6ec7-4fd2-af61-f0b4aa025d4d)

### Scenario 12
![Scenario12](https://github.com/user-attachments/assets/472cd7c1-38e3-4ccb-9e5e-1e3499d47e88)

## <a id="4"></a> 4 & 9e. Concurrency or Multi-Threading
### Swift

---

#### Multithreading Strategy Documentation

##### Overview
The Swifties app implements a sophisticated multithreading architecture using Grand Central Dispatch (GCD) to ensure responsive UI, efficient background processing, and thread-safe data access across all storage layers.

#### Custom Dispatcher Architecture (Coroutine with Dispatcher)

The application employs a centralized dispatcher system through a custom singleton that manages four specialized dispatch queues for different operation types. Each queue is configured with appropriate quality of service levels: network operations use `.userInitiated` for quick execution, database operations use `.utility` for balanced I/O handling, cache operations run concurrently with barriers for thread-safe reads and writes, and notification processing operates independently on its own queue. This architecture prevents resource contention by ensuring different types of work execute in appropriate contexts without competing for the same execution resources.

This dispatcher-based approach mirrors coroutine dispatcher concepts from other platforms, where work is automatically routed to the correct execution environment based on its characteristics. The system provides convenience methods that handle queue switching automatically, eliminating manual thread management throughout the codebase. Operations can execute on background queues while their completion handlers automatically transition to the main thread for UI updates, creating a seamless flow from background work to user interface updates without developers needing to explicitly manage thread boundaries.

#### Nested Multithreading Pipeline (Multiple Coroutines with Input/Output)

The networking layer implements nested multithreading where operations flow through multiple execution contexts in sequence. Network requests begin on a dedicated network queue, which initiates API calls on background threads. The external service's own callback system introduces another threading layer with its internal queue. Response processing—including data parsing and object creation—happens on yet another background thread to ensure expensive transformations don't block any single queue. Finally, results transition to the main thread for UI consumption.

This creates a multi-stage pipeline where each stage has a specific purpose: preparing requests, handling network I/O, processing responses, and updating interfaces. The nested structure ensures that no single queue becomes a bottleneck and that expensive operations like JSON parsing never interfere with network communication or UI responsiveness. Error handling is integrated throughout the pipeline, with explicit routing to the main thread regardless of where failures occur, guaranteeing that error states always reach the UI safely. The architecture also bridges traditional callback-based threading with modern async/await patterns, allowing the codebase to gradually adopt structured concurrency while maintaining backward compatibility.

#### I/O and Main Thread Coordination (I/O and Main)

The storage architecture implements clear separation between I/O operations and main thread execution through a consistent pattern across all persistence operations. Database queries, file writes, and disk reads execute entirely on dedicated I/O queues, while completion handlers automatically fire on the main thread once background work completes. This ensures that view controllers and UI components can respond to storage operations immediately without managing thread transitions explicitly.

The coordination pattern follows a predictable flow: operations initiate on any thread, execute on specialized I/O queues, and return results to the main queue via completion handlers. This applies uniformly to save operations, load operations, delete operations, and query operations, creating a consistent threading model across the entire storage layer. The pattern particularly benefits the app's offline-first approach, where cached data loads on background threads during app launch while the UI remains responsive, with updates appearing seamlessly as data becomes available.

Different storage mechanisms employ appropriate thread safety strategies based on their access patterns. For I/O-bound operations like database access, dedicated serial dispatch queues prevent concurrent access to shared resources like database connections. For fast, CPU-bound operations like in-memory cache access, lightweight locking mechanisms provide atomic access without queue overhead. The concurrent cache queue with barriers allows multiple simultaneous reads while ensuring writes execute exclusively, maximizing throughput while maintaining consistency. This hybrid approach optimizes performance by matching the thread safety mechanism to the operation characteristics.

#### Task Results Pattern (Task Results)

Debug and monitoring operations implement a task results pattern where multiple asynchronous operations execute independently and report their results as they complete. Rather than coordinating completion or blocking until all tasks finish, this fire-and-forget approach launches concurrent queries that each handle their own error handling and result formatting. Operations like counting cached records, retrieving timestamps, and gathering database statistics all execute in parallel and print output independently.

This pattern is particularly effective for diagnostic operations where immediate feedback is more valuable than synchronized output. Each task encapsulates its complete execution logic including error recovery, making the debug system resilient to individual failures. Some debug operations collect results from multiple sources synchronously through thread-safe accessors, aggregating statistics like cache size, age, and validity into comprehensive reports. This provides developers with real-time system state information for troubleshooting storage and threading issues without adding coordination overhead that would slow down production code paths.

#### Thread Safety Mechanisms and Design Philosophy

The application's threading model supports its offline-first architecture by ensuring storage operations never block the UI. When the app launches, cached data loads from background threads and displays immediately while network refreshes initiate in parallel. As fresh data arrives, completion handlers update the UI seamlessly without visible loading states or janky scrolling. This makes the app feel responsive regardless of network conditions, storage performance, or data volume.

Completion handlers serve as the primary coordination mechanism, automatically switching execution contexts as operations move through the threading pipeline. The consistent pattern of background execution with main thread callbacks eliminates an entire class of bugs related to UI updates on background threads. Developers working with storage and network services never need to consider threading explicitly—the architecture handles it transparently through well-defined interfaces and automatic queue switching.

The threading architecture also provides clear separation of concerns: network code focuses on API communication, storage code focuses on persistence, cache code focuses on in-memory optimization, and UI code focuses on presentation. Each layer can be developed, tested, and optimized independently because the threading boundaries are clearly defined and consistently enforced. This modularity makes the codebase more maintainable and allows different components to evolve their threading strategies independently without breaking other parts of the system.

#### Implementation Details
I, Carol Florido, implemented the complete multithreading architecture for the Swifties app, including the custom ThreadManager dispatcher system with specialized queues for network, database, cache, and notification operations. I designed and implemented the nested threading pipeline in the network layer that coordinates between multiple execution contexts, ensuring smooth data flow from API calls through response processing to UI updates. I also developed the I/O and main thread coordination pattern used throughout the storage layer, implementing both queue-based threading for database operations and lock-based synchronization for in-memory caching. Additionally, I created the task results pattern for debug operations and established the threading conventions that ensure consistent, safe concurrent execution across all components of the application.

### Flutter

To implement multi-threading in the Flutter app, several concurrency mechanisms were integrated to ensure smooth UI performance and efficient background processing. The app uses a combination of Future with Handler, Future with Handler and async–await, and Isolate to handle different asynchronous tasks depending on their complexity and resource usage.

The app uses Future with Handler and Async–Await to manage key asynchronous tasks such as event listing, comment posting, and user registration. In the event list, this approach loads cached events instantly while fetching updates from Firebase in the background, keeping the UI responsive. For comments, it ensures reliable uploads by combining await for sequential execution with then and catchError handlers to manage connectivity errors. In user registration, it coordinates local data saving, connection checks, and synchronization with Firestore, using handlers to catch exceptions and maintain consistency. This structure provides smooth, error-tolerant performance across all modules

The profile photo update process uses a combination of Future with Handler to manage the asynchronous image upload.
When a user takes or selects a photo, the app updates the interface immediately while the new image is uploaded in the background to Firebase Storage. Handlers are used to monitor completion and manage errors without affecting the main thread’s performance. Also Plain Future calls are used for data persistence and profile updates, such as saving images in cache, storing user data locally, and updating profile information like name, major, or interests.

Finally, the app uses Isolate to recalculate user recommendations in the background whenever categories change, ensuring these operations don’t block the main UI thread. By running the recommendation updates independently using Flutter’s compute() function, the app can fetch data, process preferences, and store new results efficiently without affecting responsiveness. Once the isolate completes its work, the updated recommendations are sent back to the main thread to refresh the UI seamlessly.

## <a id="5"></a> 5 & 9d. Local Storage
### Swift
#### Local Storage Strategies

The application implements three distinct caching strategies, each optimized for different data characteristics and usage patterns:

##### 1. SQLite Database with Background Threading

SQLite provides robust storage for high-volume, query-intensive data that requires efficient filtering, sorting, and range queries across hundreds of records. The relational structure supports complex data with multiple attributes while maintaining excellent read performance. All database operations execute asynchronously on background threads to prevent UI blocking during data-intensive operations. A lightweight timestamp in `UserDefaults` tracks refresh timing without querying the full database. This strategy is ideal for community-wide data that benefits from sophisticated querying capabilities and can handle large datasets without performance degradation.

##### 2. UserDefaults with JSON Serialization

`UserDefaults` offers instant synchronous access ideal for small, user-scoped datasets. Data is stored as JSON with unique user identifiers, ensuring isolation between accounts and simplifying cleanup operations. This approach provides immediate data availability at app launch without database overhead. The strategy implements aggressive cache expiration to reflect dynamic data that changes frequently throughout the day, ensuring calculations and recommendations remain accurate. This lightweight approach is perfect for personal data that requires fast access and privacy isolation.

##### 3. Realm Database with Object Relationships

Realm excels at managing complex, interconnected data with frequent mutations. This strategy handles multiple related entities that benefit from Realm's object-oriented architecture and automatic relationship management. Live object updates eliminate manual refresh logic, and thread-safe operations enable background API synchronization while users interact with the data. Granular invalidation updates individual objects rather than invalidating the entire cache, reducing unnecessary API calls. The approach aligns cache expiration with natural data lifecycles, ensuring timely refresh without premature invalidation.

#### Implementation Details
I implemented three specialized storage services to handle different data types across the application. The `EventStorageService` uses SQLite with background threading for public community events, storing hundreds of records with efficient querying capabilities and timestamp-based refresh logic. The `UserEventStorageService` leverages `UserDefaults` with JSON encoding for personal calendar events and availability slots, implementing user-scoped keys for privacy isolation and 12-hour cache expiration for schedule accuracy. The `WeeklyChallengeStorageService` employs Realm database for weekly challenges, utilizing object relationships to manage participant tracking and progress updates with selective cache invalidation and 7-day expiration cycles aligned with the weekly challenge lifecycle.


### Flutter

For the Flutter application, the main strategy implemented for local storage is the use of a local database (SQLite3) to save user data, selected events, and detailed information about each event. This ensures that users can still access important content even when offline, maintaining a smooth and consistent experience. 

Additionally, we use local JSON files to store specific event-related data displayed in certain parts of the app, separate from the main event list. This helps manage dynamic or temporary information efficiently without overloading the database. 

Finally, we implemented the SharedPreferences strategy to store essential user preferences, such as the last use of the “Wish Me Luck” feature, the category of the last attended event, and the profile image uploaded by the user. These elements enhance personalization and ensure a consistent experience across sessions, even without internet access. 

## <a id="6"></a> 7 & 9f. Caching

The application implements a **multi-layered caching architecture** designed to optimize performance and reduce unnecessary network requests. The strategy follows a hierarchical approach where different types of data have specialized cache handlers based on their characteristics, update frequency, and user-specific requirements.

The cache system uses **in-memory storage** with `NSCache` and custom dictionary-based implementations, providing fast access times without persistence overhead. Each cache layer implements **time-based expiration policies** to ensure data freshness while maintaining optimal performance. The architecture is **thread-safe**, utilizing `NSLock` for synchronization in concurrent environments.

The caching strategy employs three distinct services that handle different data domains, each with tailored expiration windows ranging from 5 minutes to 1 hour depending on the data's volatility and user-specificity. All services implement standard cache operations including retrieval with expiration validation, storage with timestamping, and clearing mechanisms. The strategy prioritizes **memory efficiency** through size limits and automatic cleanup of expired entries, while comprehensive debug logging provides visibility into cache behavior across all layers.

### Implementation Details
Implemented the complete three-layer caching architecture for the application. The **EventCacheService** manages general event data with a 5-minute expiration window using dictionary-based storage and NSLock for thread-safety, suitable for frequently accessed public information that changes moderately. The **UserEventCacheService** handles user-specific event filtering with NSCache implementation and a 15-minute expiration policy, including memory limits of 5MB and a maximum of 10 cached items, balancing personalization needs with data freshness. The **WeeklyChallengeCacheService** implements weekly-scoped caching with 1-hour expiration for challenge tracking, using composite keys that combine user IDs and week identifiers to enable precise cache isolation per user and time period. All three services include comprehensive cache lifecycle management with retrieval methods that perform automatic expiration validation, storage operations that timestamp each entry, and flexible clearing mechanisms that can target specific entries or flush entire caches. Carol implemented detailed debug logging throughout all operations providing visibility into cache hits, misses, age calculations, and expiration events, along with dedicated debug methods that offer comprehensive cache state inspection for monitoring and troubleshooting purposes.

### Flutter

In Flutter, To optimize performance and ensure efficient data access, several caching strategies were implemented across the application. The caching system combines **in-memory caching (LRU)**, **Firebase cache**, and the **Default Cache Manager** to balance speed, memory usage, persistence, and improve the user Experience. An **LRU (Least Recently Used)** cache was introduced to store user recommendation events, maintaining a maximum of ten entries to provide quick retrieval of the most relevant data. Additionally, another LRU cache with a smaller capacity (three entries) is used to store free time event suggestions, ensuring instant access to the most recent and frequent queries while discarding less-used data. The **Firebase cache** was configured to hold up to five events, allowing for efficient offline access and reducing redundant network requests. Furthermore, the **Default Cache Manager** manages multimedia resources such as profile pictures and comment images, ensuring that images are readily available even without connectivity. Finally, an additional LRU cache (maximum size of 50) is employed to store comment related data such as descriptions, ratings, feelings, and user metadata providing fast access while maintaining memory efficiency. Together, these caching mechanisms reduce latency, support offline functionality, and enhance the overall user experience by minimizing loading times and redundant data fetching. This strategies improve the user experience and minimize the use of internet

## <a id="7"></a> 10. Ethics Video
[Ethics Video](https://youtu.be/_i30PrzX1Wo)

## <a id="8"></a> 11. Repository Links
* [Swifties](https://github.com/Moviles-2025-20/Swifties)
* [Flutter](https://github.com/Moviles-2025-20/Flutter)
* Back -> Firebase + Firebase functions for the Recommendation Model
* Analytics -> FireAnalytics + CrashAlytics (Big Query, Looker)

## <a id="8"></a> 12. Repository Links
Our team intentionally divided the work equitably across all members. Because many deliverables were co-created, raw activity metrics (such as number of: commits, pull requests, and issues) are not reliable indicators of individual contribution. Working styles varied: some teammates made fewer, larger commits while others preferred many small commits; some split tasks into granular bug-fix issues, while others addressed multiple items in a single PR. We also paired on tasks and invested time in reviews and coordination, which those metrics don’t fully capture.

To provide a fair, transparent view, we compiled the contribution matrix in the linked Excel file. It itemizes deliverables and ownership, and shows that responsibilities were planned and executed evenly. Every teammate contributed meaningfully across research, design, implementation, and documentation.

[Work Distribution File (OneDrive)](https://uniandes-my.sharepoint.com/:x:/g/personal/n_villegasc_uniandes_edu_co/EVVT6UMbH8pFvbcF6RvVPZQBBTdU-dmeawce3wRuoGC3hg?e=alc3Us)
