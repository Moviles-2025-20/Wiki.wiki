# <a id="0"></a> **Sprint 4 – Final Deliverable**
## Index
- [Sprint 4 – Final Deliverable (Home)](#0)
- [1, 4 & 7a. Delivered Features](#1)
  - [1 & 7a. Features from Sprint 2 and Sprint 3](#11)
  - [4. \[NEW\] Features for Sprint 4](#12)
- [2. Value Proposition](#2)
- [3. Micro-optimization Strategies](#3)
  - [Swift Micro-optimization: Reuse Created Objects Instead of Recreating Them](#31)
  - [Swift Micro-optimization: Avoid Frequent Formatter and Encoder Creation](#32)
  - [Swift Micro-optimization: Guard Debug Prints with `#if DEBUG`](#33)
  - [Flutter Micro-optimization (Overview)](#34)
  - [Flutter Micro-optimizations: Reducing Unnecessary Work in UI Rendering and Map Processing](#fl-01)
- [5. View Catalogue](#4)
- [6 & 7b. Business Questions](#5)
  - [BQ Implemented in Sprint 2](#51)
  - [BQ Implemented in Sprint 3](#52)
  - [BQ Implemented in Sprint 4](#53)
- [4.a & 7.e Multi-threading Strategy for Sprint 4](#6)
- [4.b & 7.d Local Storage Strategy for Sprint 4](#7)
- [4.c & 7.f Caching Strategy for Sprint 4](#8)
- [4.d & 7.c Eventual Connectivity Strategies](#9)
- [8. Ethics Video](#10)
- [9. Work distribution](#11)

# <a id="1"></a>  1, 4 & 7a. Delivered Features
This section lists all the features in the app, detailing which were implemented in Sprint 2, Sprint 3, and Sprint 4.

The next subsections are included to distinguish between features from different sprints.

## <a id="11"></a> 1 & 7a. Features from Sprint 2 and Sprint 3
Because we did such a big quantity of features for Sprint 2, we didn't add any new features for Sprint 3.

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

### <a id="12"></a> 4. [NEW] Features for Sprint 4
| id | Feature | View | Description | Implemented strategy |
|----|---------|------|-------------|----------------------|
| 13 | Mood/Personality Quiz | Accessible from the Home screen via a dedicated entry point that opens a **new** paged questionnaire view (MoodQuizView) | Presents a multi-step, paged questionnaire where users answer short questions about their current mood, general preferences, and activity likes/dislikes. At the end, the app summarizes their state with a small mood icon/badge that can be shown in other parts of the app. The collected responses are stored so that, in the future, the recommendation engine can use this mood/personality profile to refine suggested events. | Implemented with an offline-friendly flow that performs an eventual connectivity check before syncing responses. Answers are cached in memory (Swift: `NSCache`; Flutter: in-memory cache layer) to enable smooth paging and back/next navigation, and persisted locally using SQLite to ensure durability and later reuse by the recommendation logic. All database and network operations are executed off the main thread (Swift: Grand Central Dispatch; Flutter: `Future`/`async` APIs) to keep the questionnaire UI responsive while saving or synchronizing data in the background. |
| 14 | Badges | Accessible from the Profile screen via a dedicated entry point that opens a new paged badges view, here you can select a badge and it will open a new page of the detail of the badge. | Displays a complete badge system where users can see all their achievements in three clear states: unlocked, in progress, and not started. Each badge shows its icon, title, rarity, and progress indicators so users can track what they have earned and what remains to achieve. The feature ensures that the Profile, Dashboard, and progress screens always present a consistent and organized view of the user’s accomplishments and goals.  | Implemented using a layered architecture that prioritizes speed, persistence, and background synchronization. Local storage is divided across SQLite for the badge catalog, JSON files for user badge progress, and SharedPreferences for fast-access counters, while an in-memory LRU cache accelerates repeated badge lookups. Data retrieval follows a RAM → Disk → Network hierarchy to maximize responsiveness, and an offline-first approach ensures the UI always shows local data instantly, syncing with the cloud silently when connectivity returns.  |
| 15 | News Feed | Accesible from most screens, by tapping the bell icon, a view where 3 news at least will be presented. | This view provides a visualization of upcoming events that have been sponsored or are recommended for the user. Each will have its description, linked event and a like button to show interest. You can also unlike (not dislike, but "toggle" the like state) posts. | This view features a simple caching strategy for Swift (NSCache with adaptations and differences to the standard implementations), as well as local storage (SQLite with a few adjustments) meant for a longer period of time. It also has a dataSource indicator to show where data comes from and eventual connectivity checks. |

# <a id="2"></a> 2. Value Proposition
Parchandes is a campus-activity companion designed to help students make the most of their free periods by transforming idle time into meaningful experiences. Instead of repeating the same daily routine or aimlessly searching for what to do, Parchandes curates personalized, context-aware suggestions of events, activities, and places—instantly, and without friction.

The value of the app comes from its combination of smart recommendations, interactive features, and real-time student insights, all powered by the features implemented across Sprints 2, 3, and 4. Through machine-learning recommendations, location-based suggestions, the “Wish Me Luck” roulette, weekly challenges, activity reviews, badges, and the new Mood/Personality Quiz, the app provides a rich and dynamic ecosystem where students continuously discover relevant, fun, and timely activities around campus. In the future, when we implement the revenue model, the value proposition will be strenghten instead of interrupting it: rewarded ads give students tangible benefits (redeemable tokens) rather than annoyance, and native ads surface relevant sponsored activities in places where students are already exploring plans-creating a natural, mutually beneficial loop among students, campus businesses, and the app.

## Justification
The value proposition of Parchandes is justified first by how directly its implemented features solve the original problem of “free-time boredom” on campus. Core functionalities such as personalized ML-based event recommendations, the Event List and Event Detail views, the “Wish Me Luck” roulette, weekly challenges, user reviews with photos, and the map with location-based suggestions make it fast and intuitive for students to discover what to do based on time, place, and interests. New Sprint 4 features strengthen this even more: the Mood/Personality Quiz captures how the student feels “right now” and their long-term preferences, the Badges system rewards exploration and progression, and the News Feed highlights timely or sponsored events. Together, these features turn the app into an everyday companion that continuously surfaces relevant, enjoyable activities instead of forcing students to search from scratch.

Second, the value proposition is reinforced by the way Parchandes systematically collects and uses data through its Business Questions (Types 1–4). Questions such as days since last using “Wish Me Luck”, weekly challenge completions, indoor vs. outdoor preference, quiz start vs. completion rates, badges unlocked, and the most liked categories in the News section provide concrete insight into engagement, friction points, and user taste. These analytics allow the team to iteratively improve recommendations, UI flows, and feature prioritization (e.g., knowing whether the roulette or manual browsing is more effective, or which event categories truly attract students). In practice, this means the app becomes more accurate and personalized over time, making its promise, “help you make the most of your free periods”, truer with each iteration.

Finally, the proposed revenue model (rewarded video ads + native ads) supports the value proposition instead of contradicting it. Rewarded ads convert voluntary attention into tokens that students can redeem for campus benefits, aligning monetization with added value rather than annoyance. Native ads integrate sponsored events directly into recommendations, the News Feed, or highlighted sections in a way that remains relevant to what the student is already looking for. The behavioral and preference data generated by the implemented BQs allows advertisers and campus partners to target segments more precisely (e.g., students who like outdoor events, or who frequently like certain categories in News), making campaigns more effective and the app more financially sustainable. As long as data usage is clearly communicated and handled ethically in the privacy policy, this creates a three-sided win: students get better suggestions and tangible rewards, businesses reach the right audience, and the app can keep improving without paywalls or subscriptions.

# <a id="3"></a> 3. Micro-optimization Strategies
## <a id="31"></a> Swift App Micro-optimization: Reuse Created Objects Instead of Recreating Them

### Overview

This micro-optimization addresses a performance issue in the `WeeklyChallengeCacheService` class where objects are unnecessarily recreated across multiple methods. While this pattern doesn't occur within loops, the affected methods are called frequently during user interactions with the weekly challenge feature (such as checking cache validity, storing data, and debugging cache state).

The core problem is the redundant calculation of week identifiers and repeated construction of cache keys. Each cache operation creates a new `Date()` object, calculates the week identifier, and constructs a cache key through string interpolation. When users interact with the weekly challenge screen (entering it, refreshing data, or switching views) these operations can occur dozens of times within minutes, creating unnecessary CPU overhead and memory allocations.

This micro-optimization is valuable in mobile applications where battery life and responsiveness are critical. Even small inefficiencies, when multiplied across frequent operations, noticeably impact user experience through increased battery drain, UI lag, or higher memory pressure.

### Problem Identification

#### Affected Methods

The optimization targets four methods in `WeeklyChallengeCacheService`:

- `getCachedChallenge(userId:)` - Retrieves cached challenge data
- `cacheChallenge(userId:event:hasAttended:totalChallenges:chartData:)` - Stores new challenge data
- `clearCache(userId:)` - Removes cached data
- `debugCache(userId:)` - Prints diagnostic information

Each method independently performs identical operations to generate the same values, creating code duplication that violates the DRY principle and introduces measurable performance overhead.

#### Specific Issues

**Issue #1: Redundant Date Object Creation**

Every method call creates a fresh `Date()` object and invokes `weekIdentifier()` to calculate the current week's identifier. This is inefficient because date creation involves system calls, and week identifier calculation requires calendar arithmetic with date component extraction.

The inefficiency is magnified by temporal characteristics: week identifiers change once per week, yet we recalculate them potentially dozens of times per hour. A user opening the weekly challenge screen multiple times might trigger the same calculation 20-50 times despite the value never changing.

**Issue #2: Repeated String Interpolation**

Each method constructs cache keys through string interpolation: `"\(userId)_\(weekId)"`. This involves memory allocation, string copying, and formatting operations. When performed repeatedly with identical inputs (common when multiple cache operations occur for the same user) we create duplicate string objects serving the same purpose.

Cache operations often cluster together. For example, loading a challenge first checks if cached data exists (`getCachedChallenge`), then if not found, fetches from network and stores the result (`cacheChallenge`). This results in at least two identical key constructions within milliseconds.

### Code Changes
#### Before Optimization

**Property declarations:**
```swift
class WeeklyChallengeCacheService {
    static let shared = WeeklyChallengeCacheService()
    
    private var cache: [String: WeeklyChallengeCache] = [:]
    private let cacheExpirationSeconds: TimeInterval = 3600
    
    private init() {}
```

**Repeated logic in every method:**
```swift
func getCachedChallenge(userId: String) -> WeeklyChallengeCache? {
    let weekId = Date().weekIdentifier()  // Creates Date() every time
    let key = "\(userId)_\(weekId)"       // Creates String every time
    // ...
}

func cacheChallenge(userId: String, event: Event?, hasAttended: Bool, 
                   totalChallenges: Int, chartData: [WeeklyChallengeChartData]) {
    let weekId = Date().weekIdentifier()  // Duplicated calculation
    let key = "\(userId)_\(weekId)"       // Duplicated string creation
    // ...
}

func clearCache(userId: String) {
    let weekId = Date().weekIdentifier()  // Duplicated calculation
    let key = "\(userId)_\(weekId)"       // Duplicated string creation
    // ...
}

func debugCache(userId: String) {
    let weekId = Date().weekIdentifier()  // Duplicated calculation
    let key = "\(userId)_\(weekId)"       // Duplicated string creation
    // ...
}
```

#### After Optimization

**New cached properties:**
```swift
class WeeklyChallengeCacheService {
    static let shared = WeeklyChallengeCacheService()
    
    private var cache: [String: WeeklyChallengeCache] = [:]
    private let cacheExpirationSeconds: TimeInterval = 3600
    
    // Cache the current week identifier
    private var cachedWeekId: String?
    private var weekIdTimestamp: Date?
    
    private init() {}
```

**New helper methods:**
```swift
// MARK: - Helper Methods

/// Computed property that returns the current week identifier.
/// Caches the result for up to 1 hour to avoid repeated calculations.
private var currentWeekId: String {
    let now = Date()
    
    // Reuse cached weekId if it's less than 1 hour old
    if let cached = cachedWeekId,
       let timestamp = weekIdTimestamp,
       now.timeIntervalSince(timestamp) < 3600 {
        return cached
    }
    
    // Calculate new weekId and cache it
    let newWeekId = now.weekIdentifier()
    cachedWeekId = newWeekId
    weekIdTimestamp = now
    return newWeekId
}

/// Generates a cache key for the given user ID and current week.
/// - Parameter userId: The user's unique identifier
/// - Returns: A formatted cache key string
private func cacheKey(for userId: String) -> String {
    "\(userId)_\(currentWeekId)"
}
```

**Updated method implementations:**
```swift
func getCachedChallenge(userId: String) -> WeeklyChallengeCache? {
    let key = cacheKey(for: userId)  // Reuses helper method
    // ... rest remains the same
}

func cacheChallenge(userId: String, event: Event?, hasAttended: Bool, 
                   totalChallenges: Int, chartData: [WeeklyChallengeChartData]) {
    let key = cacheKey(for: userId)  // Reuses helper method
    // ... rest remains the same
}

func clearCache(userId: String) {
    let key = cacheKey(for: userId)  // Reuses helper method
    // ... rest remains the same
}

func debugCache(userId: String) {
    let key = cacheKey(for: userId)  // Reuses helper method
    // ... rest remains the same
}
```

### Optimization Logic and Implementation Details

#### 1. Week Identifier Caching with Time-Based Invalidation

We introduce a caching mechanism for the week identifier using two new properties: `cachedWeekId` stores the identifier string, and `weekIdTimestamp` records when it was calculated.

The `currentWeekId` computed property implements the caching logic. When accessed, it checks if a cached value exists and is fresh (less than 1 hour old). If both conditions are met, it returns the cached value immediately without date calculations. This fast path is hit during most operations since cache accesses typically cluster within short time windows.

Only when the cache is empty or stale does the property calculate a new week identifier by creating a `Date()` object and calling `weekIdentifier()`. It then updates both cached values for subsequent accesses.

The 1-hour cache duration balances correctness and performance. Week identifiers change once per week, but the shorter window provides safety against edge cases while capturing nearly all performance benefits. Most user sessions last under an hour, effectively eliminating redundant calculations.

This strategy exploits temporal locality (when users interact with the weekly challenge), multiple operations occur in rapid succession. All now reuse the same calculated week identifier.

#### 2. Centralized Key Generation Through Helper Method

The `cacheKey(for:)` helper method centralizes cache key generation. It takes a user ID and returns the formatted cache key by combining it with the current week identifier (retrieved through `currentWeekId`).

This centralization ensures consistent key format across operations, creates a single point of maintenance, and improves code readability by replacing string interpolation with a semantic method call.

Performance-wise, we eliminate redundant string interpolations. Each call performs one string interpolation using the cached week identifier, so a sequence of operations now performs just one week calculation and one interpolation per user ID, rather than both for every method call.

All four cache methods are updated to call `cacheKey(for: userId)` instead of manually constructing keys. The remaining logic stays unchanged, preserving the public API and behavior.

### Testing Scenario description (Weekly Challenge Cache Reuse)
This scenario simulates a student who frequently checks the Weekly Challenge during a short study session. Each time the student opens the Weekly Challenge screen, the app needs to compute the current week identifier and build a cache key to read or write data in WeeklyChallengeCacheService. Before the optimization, these values were recalculated on every access; after the optimization, they are reused through cached properties and a centralized cacheKey(for:) helper. The user flow remains exactly the same from the student’s perspective, but behind the scenes the app now performs fewer Date() creations and string interpolations, reducing CPU work and memory allocations when the Weekly Challenge is opened repeatedly.

#### Scenario Execution
1.	Open the app.
2.	Navigate from the home view to the Weekly Challenge screen.
3.	Stay on the Weekly Challenge screen for approximately 2 seconds (allowing the view to fully load and any cache reads/writes to occur).
4.	Navigate back to the previous screen (leave the Weekly Challenge screen).
5.	Immediately navigate again to the Weekly Challenge screen.
6.	Repeat steps 3–5 until the Weekly Challenge screen has been entered a total of 10 times in the same session.

This repeated entry/exit pattern stresses the cache-related methods (getCachedChallenge, cacheChallenge, clearCache, debugCache) and makes it possible to compare performance and resource usage before vs. after the micro-optimization, while keeping the user-facing behavior unchanged.


#### Before Micro-optimization
![DebugRam](https://github.com/user-attachments/assets/93507768-a9f3-41a7-baef-4bd1c1067199)

![MemoryUsage](https://github.com/user-attachments/assets/826bdb16-cdae-4f9e-928e-42aed4cb862b)

![CPUUsage](https://github.com/user-attachments/assets/d746b588-4864-4f89-948c-967672601258)

![StatisticBefore](https://github.com/user-attachments/assets/8c9f3fbe-4fb8-4aad-945a-7bf56450fb65)

#### After Micro-Optimization

![DebugRam-After](https://github.com/user-attachments/assets/3d225863-b0ec-4ffb-bc3a-708832f448d9)

![MemoryUsage-After](https://github.com/user-attachments/assets/726680a5-f0b4-46c0-9ec3-aae683593c80)

![CPU After](https://github.com/user-attachments/assets/28ce6e69-80ad-4c40-877d-abdb2050ad23)

![Statistics](https://github.com/user-attachments/assets/79e08443-221f-47f6-8d13-2882f314bda3)

#### Analysis of results:
1. **CPU Usage Comparison:** Before applying the micro-optimization, the CPU behavior in the Weekly Challenge scenario showed constant bursts of work across almost all cores. The Debug Gauge registered peaks above 200 percent when entering the Weekly Challenge repeatedly, which is consistent with the repeated creation of Date objects and string interpolations happening in every cache method, and Instruments displayed a dense pattern of micro-spikes across CPU 3 to CPU 8 with short idle gaps. After introducing the cached week identifier and the centralized key generator, the CPU graph becomes noticeably cleaner: the first load still shows a peak because the app decompresses UI assets and calculates the week for the first time, but subsequent entries into the Weekly Challenge screen show fewer spikes and longer idle windows. The Debug Gauge stabilizes near 30 percent instead of fluctuating between 28 and 40 percent, and the CPU lanes in Instruments display less dense vertical activity, which means fewer short-lived operations competing for CPU time.

2. **Memory Usage and Stability:** In the “before” scenario, memory consumption during repeated navigation to the Weekly Challenge view stabilized around 126 MB, which is acceptable, but the graph reveals small allocation bumps each time the view was entered. These minor jumps come from repeated object creation inside the cache service, mainly Date, String values from interpolations, and temporary calendar components, and the Allocations instrument confirms this with a large number of transient objects in the Malloc 32- and 64-byte categories. After the optimization, the overall memory footprint remains almost identical, but the temporal graph becomes smoother: the blue area stays flat during repeated navigation, indicating that fewer temporary allocations are being created. The Allocations view still shows high object turnover, as expected in a modern mobile app, but with noticeably fewer transient allocations in the smallest block sizes, which suggests that caching the weekId and reusing keys helped the allocator avoid constantly building the same values and gave the heap a more predictable, less fragmented shape.

3. **Memory Allocation Patterns:** Before the micro-optimization, the Allocations breakdown was dominated by tiny, short-lived blocks being allocated and freed at high frequency, and the Persistent Bytes column was small compared to Total Bytes, which means a large percentage of memory was used only for transient intermediate objects. The Malloc 32-byte category in particular was responsible for millions of transient allocations, consistent with the repeated construction of small strings, small calendar structures, and other Swift runtime helpers, forcing the system to perform extra allocator work and increasing CPU involvement in memory management. After optimizing, the Allocations instrument still reflects normal background churn from UIKit and Firebase, but the number of small transient blocks drops, especially in the 32 to 128-byte range. Persistent Bytes stay stable, so the improvement does not come from freeing more memory but from avoiding the creation of unnecessary objects in the first place, which matches the goal of reusing computed properties instead of recalculating week identifiers and reconstructing cache keys on every method call.

4. **Overall Impact on Performance:** The combined result of these optimizations is a system that behaves more predictably and with lower overhead when the Weekly Challenge screen is opened repeatedly. The CPU timeline after the change shows fewer micro-tasks and a more stable usage profile, while memory usage stays within the same global range but with a smoother, less noisy allocation pattern that reflects a reduction in throwaway objects. For a mobile application, this matters because less allocator work and fewer redundant calculations translate into lower battery consumption and a UI that feels more responsive, especially on mid-range or older devices. Even though the optimization targets a small piece of logic, it removes repeated Date creations and string interpolations that were triggered every time the feature was used, so the gain is noticeable precisely in high-frequency interactions. This validates the idea that micro-optimizations are worthwhile when they sit on hot paths like caching services, since they improve performance without changing the user-facing behavior or complicating the codebase.

## <a id="32"></a> Swift App Micro-optimization: Avoid Frequent Formatter and Encoder Creation

### Overview

This micro-optimization addresses performance issues in the `UserEventNetworkService` and `UserEventStorageService` classes where expensive objects like `DateFormatter`, `JSONEncoder`, and `JSONDecoder` are repeatedly created in methods that are called multiple times. These objects are resource-intensive to instantiate, and their repeated creation (especially within loops or frequently-called methods) introduces unnecessary CPU overhead and memory allocations.

The core problem manifests in two critical areas. First, in the network service, a `DateFormatter` is created every time the `isTimeInRange` method is called, which happens inside triple-nested loops when filtering events. Second, in the storage service, `JSONEncoder` and `JSONDecoder` objects are created fresh on every save and load operation. When users interact with the available events feature (loading their personalized schedule, refreshing data, or filtering events) these operations can trigger dozens or hundreds of object instantiations within seconds.

This micro-optimization is particularly important for mobile applications where efficiency directly impacts battery life and user experience. DateFormatter creation is known to be one of the more expensive operations in iOS development, and JSON encoding/decoding objects also carry non-trivial initialization costs. Reusing these objects through lazy properties provides significant performance gains with minimal code changes.

### Problem Identification

#### Affected Components

The optimization targets two service classes with different but related issues:

**UserEventNetworkService:**
- `isTimeInRange(eventTime:slotStart:slotEnd:)` - Called within triple-nested loops during event filtering
- Creates a new `DateFormatter` on every invocation

**UserEventStorageService:**
- `saveUserEventsToStorage(_:freeTimeSlots:userId:)` - Saves events to UserDefaults
- `loadUserEventsFromStorage(userId:)` - Loads events from UserDefaults
- `debugStorage(userId:)` - Debugs storage contents
- Each creates new `JSONEncoder` or `JSONDecoder` objects on every call

#### Specific Issues

**Issue #1: DateFormatter Creation in Nested Loops**

The `isTimeInRange` method creates a fresh `DateFormatter` every time it's called. This is particularly problematic because the method is invoked within a triple-nested loop structure in the `filterEvents` method. For each event in the system, for each day that event occurs, for each time slot the event has, and for each of the user's free time slots, the formatter is recreated. With even modest data sets (say 50 events, averaging 2 days and 2 times each, checked against 5 user free time slots) this results in 1,000 DateFormatter instantiations for a single filtering operation.

DateFormatter initialization is expensive because it involves setting up locale-specific parsing rules, date format patterns, and internal caching structures. Each instantiation performs these setup operations from scratch, despite the format pattern never changing. The formatter is always configured identically with the pattern "h:mm a" for parsing 12-hour time strings.

**Issue #2: JSON Encoder/Decoder Recreation on Every Storage Operation**

The storage service creates new `JSONEncoder` and `JSONDecoder` objects every time data is saved to or loaded from UserDefaults. While individual encoder/decoder creation is less expensive than DateFormatter, these operations are also frequent. Every time the user's available events are loaded from storage, refreshed from the network and saved, or debugged, new encoder/decoder objects are instantiated.

Additionally, each encoder and decoder must be configured with the appropriate date encoding/decoding strategy (ISO8601), which adds to the initialization cost. When these operations occur in quick succession—such as during app launch when storage is checked, or when multiple debug operations are performed—the cumulative overhead becomes measurable.

### Code Changes

#### DateFormatter Optimization in UserEventNetworkService

**Before Optimization:**
```swift
class UserEventNetworkService {
    static let shared = UserEventNetworkService()
    
    private let db = Firestore.firestore(database: "default")
    
    private init() {}
    
    private func isTimeInRange(eventTime: String, slotStart: String, slotEnd: String) -> Bool {
        let formatter = DateFormatter()  // Creates DateFormatter every time
        formatter.dateFormat = "h:mm a"
        
        guard let event = formatter.date(from: eventTime),
              let start = formatter.date(from: slotStart),
              let end = formatter.date(from: slotEnd) else {
            return false
        }
        
        return event >= start && event <= end
    }
}
```

**After Optimization:**
```swift
class UserEventNetworkService {
    static let shared = UserEventNetworkService()
    
    private let db = Firestore.firestore(database: "default")
    
    // Reusable DateFormatter for time parsing
    private lazy var timeFormatter: DateFormatter = {
        let formatter = DateFormatter()
        formatter.dateFormat = "h:mm a"
        return formatter
    }()
    
    private init() {}
    
    private func isTimeInRange(eventTime: String, slotStart: String, slotEnd: String) -> Bool {
        // Reuses the lazy-initialized formatter
        guard let event = timeFormatter.date(from: eventTime),
              let start = timeFormatter.date(from: slotStart),
              let end = timeFormatter.date(from: slotEnd) else {
            return false
        }
        
        return event >= start && event <= end
    }
}
```

#### JSON Encoder/Decoder Optimization in UserEventStorageService

**Before Optimization - Property declarations and saveUserEventsToStorage:**
```swift
class UserEventStorageService {
    static let shared = UserEventStorageService()
    
    private let userDefaults = UserDefaults.standard
    private let eventsKey = "user_events"
    private let slotsKey = "user_free_time_slots"
    private let timestampKey = "user_events_timestamp"
    private let storageExpirationHours = 12.0
    
    private init() {}
    
    func saveUserEventsToStorage(_ events: [Event], freeTimeSlots: [FreeTimeSlot], userId: String) {
        let codableEvents = events.map { $0.toCodable() }
        let codableSlots = freeTimeSlots.map { CodableFreeTimeSlot(from: $0) }
        
        // Creates encoder every time
        let encoder = JSONEncoder()
        encoder.dateEncodingStrategy = .iso8601
        
        do {
            let eventsData = try encoder.encode(codableEvents)
            let slotsData = try encoder.encode(codableSlots)
            // ... rest of method
        }
    }
}
```

**Before Optimization - loadUserEventsFromStorage:**
```swift
func loadUserEventsFromStorage(userId: String) -> (events: [Event], slots: [FreeTimeSlot])? {
    // ... validation code ...
    
    // Creates decoder every time
    let decoder = JSONDecoder()
    decoder.dateDecodingStrategy = .iso8601
    
    do {
        let codableEvents = try decoder.decode([CodableEvent].self, from: eventsData)
        let codableSlots = try decoder.decode([CodableFreeTimeSlot].self, from: slotsData)
        // ... rest of method
    }
}
```

**After Optimization - Property declarations:**
```swift
class UserEventStorageService {
    static let shared = UserEventStorageService()
    
    private let userDefaults = UserDefaults.standard
    private let eventsKey = "user_events"
    private let slotsKey = "user_free_time_slots"
    private let timestampKey = "user_events_timestamp"
    private let storageExpirationHours = 12.0
    
    // Reusable JSON encoder with ISO8601 date strategy
    private lazy var jsonEncoder: JSONEncoder = {
        let encoder = JSONEncoder()
        encoder.dateEncodingStrategy = .iso8601
        return encoder
    }()
    
    // Reusable JSON decoder with ISO8601 date strategy
    private lazy var jsonDecoder: JSONDecoder = {
        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        return decoder
    }()
    
    private init() {}
}
```

**After Optimization - Updated method calls:**
```swift
func saveUserEventsToStorage(_ events: [Event], freeTimeSlots: [FreeTimeSlot], userId: String) {
    let codableEvents = events.map { $0.toCodable() }
    let codableSlots = freeTimeSlots.map { CodableFreeTimeSlot(from: $0) }
    
    do {
        // Reuses the lazy-initialized encoder
        let eventsData = try jsonEncoder.encode(codableEvents)
        let slotsData = try jsonEncoder.encode(codableSlots)
        // ... rest of method
    }
}

func loadUserEventsFromStorage(userId: String) -> (events: [Event], slots: [FreeTimeSlot])? {
    // ... validation code ...
    
    do {
        // Reuses the lazy-initialized decoder
        let codableEvents = try jsonDecoder.decode([CodableEvent].self, from: eventsData)
        let codableSlots = try jsonDecoder.decode([CodableFreeTimeSlot].self, from: slotsData)
        // ... rest of method
    }
}

func debugStorage(userId: String) {
    // ... debug code ...
    
    // Reuses the lazy-initialized decoder even in debug methods
    if let events = try? jsonDecoder.decode([CodableEvent].self, from: eventsData),
       let slots = try? jsonDecoder.decode([CodableFreeTimeSlot].self, from: slotsData) {
        print("Events count: \(events.count)")
        print("Slots count: \(slots.count)")
    }
}
```

### Optimization Logic and Implementation Details

#### 1. Lazy Property Pattern for Expensive Objects

The optimization employs Swift's lazy property feature to create expensive objects once and reuse them throughout the lifetime of the service. Lazy properties are initialized only when first accessed and then cached for subsequent uses. This pattern is ideal for objects that are expensive to create but safe to reuse across multiple operations.

For `DateFormatter`, the lazy property ensures the formatter is created only once per `UserEventNetworkService` instance (which is a singleton). Since the singleton persists for the application's lifetime, the formatter is effectively created once per app session. The formatter's configuration—the date format pattern "h:mm a"—never changes, making it perfectly safe to reuse.

For `JSONEncoder` and `JSONDecoder`, the same principle applies. Each is configured with a specific date encoding/decoding strategy (ISO8601) that remains constant across all encoding and decoding operations. The lazy properties ensure these configured objects are created once per service instance and reused for all subsequent operations.

The lazy initialization pattern provides an additional benefit: if the methods using these formatters are never called during a particular app session, the objects are never created at all, saving even the one-time initialization cost.

#### 2. Thread Safety Considerations

An important consideration when reusing formatters and encoders is thread safety. `DateFormatter` is not thread-safe—concurrent access from multiple threads can lead to incorrect results or crashes. However, in this implementation, both service classes are designed as singletons accessed primarily from the main thread, and the specific methods using these formatters are not called concurrently.

The `UserEventNetworkService.isTimeInRange` method is called during the synchronous filtering operation in `filterEvents`, which processes events sequentially. The `UserEventStorageService` methods are called during data load/save operations that occur on the main thread as part of the view model's data loading flow.

If future requirements introduce concurrent access patterns, the implementation would need to be modified to either use thread-local formatters, create formatters on-demand within synchronized blocks, or use the newer `ISO8601DateFormatter` and `DateFormatter` with appropriate thread-safety measures.

### Testing Scenario description (User Events Formatter & Storage Reuse)

This scenario simulates a student who frequently checks the **Events for Your Free Time** feature to see which activities fit into their schedule. Each time the student opens the **User Events** screen, the app loads the user’s events and free time slots, filters them using `UserEventNetworkService` (calling `isTimeInRange` many times inside nested loops), and reads or writes data through `UserEventStorageService`. Before the micro-optimization, every filtering and storage operation created new `DateFormatter`, `JSONEncoder`, and `JSONDecoder` instances, multiplying CPU work and memory allocations whenever the student refreshed or revisited the screen. After the optimization, these expensive objects are created once as lazy properties and reused across calls. From the student’s perspective, the flow is unchanged—they just open the events for their free time—but internally the app performs far fewer formatter and encoder/decoder allocations during repeated use.

### Scenario Execution

1. Open the app.  
2. Navigate from the home view to the **User Events / Events for Your Free Time** screen.  
3. Stay on the User Events screen for approximately **2 seconds** (allowing the view to fully load, filter events, and perform any storage reads/writes).  
4. Navigate back to the previous screen (leave the User Events screen).  
5. Immediately navigate again to the **User Events / Events for Your Free Time** screen.  
6. Repeat steps **3–5** until the User Events screen has been entered a total of **10 times** in the same session.  

This repeated entry/exit pattern stresses the event-filtering logic (where `isTimeInRange` is called inside nested loops) and the storage methods (`saveUserEventsToStorage`, `loadUserEventsFromStorage`, `debugStorage`), making it possible to compare performance and resource usage **before vs. after** the formatter/encoder reuse micro-optimization while keeping the user-facing behavior identical.

#### Before Micro-optimization

![DebugRam](https://github.com/user-attachments/assets/3830cf6b-62a3-4938-ab5c-1f42ee294aad)

![MemoryUsage](https://github.com/user-attachments/assets/00d9c8b7-8d3d-4a55-aaed-b4aa87dca102)

![TimeProfiler](https://github.com/user-attachments/assets/34e079fb-f273-43c8-95b5-9c3b18d394c3)

![Allocation](https://github.com/user-attachments/assets/06bcf96c-86f7-4c44-a0d4-c8d88af26f2e)

#### After Micro-Optimization

![DebugRam-After](https://github.com/user-attachments/assets/17e2e387-9939-498f-a999-1876aa543e8b)

![MemoryUsage-After](https://github.com/user-attachments/assets/45b616fe-8475-4fec-9142-71ea1d92953f)

![TimeProfiler-After](https://github.com/user-attachments/assets/74d7eaca-eccd-499d-a59b-7ff93f794a16)

![Allocation-After](https://github.com/user-attachments/assets/2351098b-24be-49ad-b016-948d4aaab561)

#### Analysis of results:

1. **CPU Usage Comparison:** Before the formatter and encoder optimization, the CPU graph for the “Events for Your Free Time” scenario showed a noisy pattern with frequent spikes and a Debug Gauge stabilizing around 39 percent, with peaks above 200 percent right after the screen was opened. This behavior matches what we would expect when isTimeInRange is called inside nested loops and creates a new DateFormatter on every iteration, while the storage service repeatedly instantiates JSONEncoder and JSONDecoder for each save or load. After introducing lazy properties for these expensive objects, the CPU profile becomes noticeably calmer. The gauge now sits closer to 28 percent, the spikes are shorter and more concentrated on the initial load, and the Time Profiler timeline shows a more uniform band of activity with fewer dense bursts. That difference reflects the fact that filtering and storage operations now reuse the same formatter and encoder/decoder instances instead of rebuilding them on every call.

2. **Memory Usage and Stability:** In the “before” version, memory usage during repeated navigation to the User Events screen climbed quickly to around 106 MB and then oscillated with visible small peaks as the screen was reopened. Those jagged edges in the Debug Gauge indicate repeated allocations associated with creating many DateFormatter, JSONEncoder and JSONDecoder instances, plus the temporary objects they require. After the optimization, the memory footprint not only becomes smaller but also more stable. The app now settles around 88 MB, and the blue area in the memory graph looks flatter, with fewer sharp peaks during the same interaction pattern. This reduction of nearly 20 MB and the smoother curve suggest that fewer temporary objects are being allocated and that the reused formatter and encoder/decoder help keep the heap in a more steady state while the user opens and refreshes the events.

3. **Memory Allocation Patterns:** The Allocations instrument reinforces this interpretation. Before the change, the allocation timeline shows a wide, thick band around 87.28 MiB of heap usage, with constant minor spikes that reflect repeated creation of formatting and encoding objects while filtering events and reading from storage. After adopting lazy timeFormatter, jsonEncoder and jsonDecoder properties, the same scenario completes with a lower allocation level of about 66.67 MiB. The band for “All Heap & Anonymous VM” is thinner and less noisy, which means the app now needs fewer bytes in flight to perform the same work. The improvement does not come from more aggressive deallocation but from avoiding many of the repeated initializations in the first place, so the allocator is under less pressure and the app spends less time managing short-lived objects in memory.

4. **Overall Impact on Performance:** The combined effect of these changes is a user events feature that feels lighter, more responsive and safer under load, especially on devices with limited resources. CPU usage drops from around 39 percent to 28 percent, memory usage falls from roughly 106 MB to 88 MB, and the Instruments “Hangs” track goes from reporting a severe hang in the original run to reporting no hangs at all after the optimization. That means the app not only consumes fewer resources but also avoids long pauses that could freeze the UI when filtering many events or reading from storage. By turning expensive objects like DateFormatter, JSONEncoder and JSONDecoder into shared lazy properties, the app now does the same logical work with fewer allocations and less CPU overhead. This kind of micro-optimization is especially valuable on hot paths such as event filtering and storage access, since it directly translates into smoother scrolling, quicker refreshes and lower battery usage during everyday interactions with the “Events for Your Free Time” screen.


## <a id="33"></a> Swift App Micro-optimization: Guard Debug Prints with `#if DEBUG` to Avoid Production Logging Overhead
### Overview
This micro-optimization fixes a common performance and operational issue: unguarded `print()` debug statements that execute in production builds. Early development code often uses `print()` liberally to inspect failures and payloads. If those prints are left unguarded, they execute at runtime in release builds and cause unnecessary CPU work, string allocations, and possible information leakage.

The targeted example is the recommendation-fetching network callback where multiple `print()` statements occur for error handling and success logging. In the original (pre-optimization) state, every branch printed messages unconditionally. After the optimization, each `print()` call is wrapped with `#if DEBUG` so logs are only compiled into debug builds — eliminating runtime cost and accidental production logging.

This micro-optimization is especially valuable in mobile apps where network-heavy features or high-frequency polling can amplify minor overheads into noticeable battery and CPU impact. It also reduces the risk of verbose logs filling device log stores or leaking sensitive information in production.

### Problem Identification
#### Affected Components
The optimization targets the recommendation fetching workflow inside the event loading service, specifically within the error-handling branches of the network request callback. The recommendation network response handler contains several `print()` calls covering:
* Network transport errors
* Invalid or missing HTTPURLResponse
* HTTP status codes outside of `200`
* Missing data payloads
* JSON decoding failures
* Successful decode events (logging count of recommendations)
These debug messages appear frequently when developers test network behavior, mock responses, or use breakpoints to step through the API flow. This was also fixed in various files, other than `RecommendationResponse`; however, we have decided to focus on showcasing this section specifically.

### Specific Issues
#### Issue #1: Production Logging and Overhead
When `print()` runs in release builds, it:
* Allocates and formats strings (including interpolated values)
* Uses CPU cycles for I/O and serialization of the message to the console/log system
* Potentially increases app responsiveness lag and battery usage when called frequently

#### Issue #2: Risk of Information Leakage
Excessive or unguarded logs can expose internal errors or IDs in production logs, making leak risk non-trivial, but especially for apps that ship in regulated environments.

### Code Changes
#### Before Optimization
Each error state or validation failure prints its own message without checking if it is necessary:
```swift
if let error = error {
    print("❌ Network error: \(error.localizedDescription) — using defaults")
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard let httpResponse = response as? HTTPURLResponse else {
    print("❌ Invalid response — using defaults")
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard httpResponse.statusCode == 200 else {
    print("⚠️ Server responded with \(httpResponse.statusCode) — using defaults")
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard let data = data else {
    print("❌ No data received — using defaults")
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

do {
    let decoded = try JSONDecoder().decode(RecommendationResponse.self, from: data)
    let eventIDs = decoded.recommendations.map { $0.id }
    print("✅ Received \(eventIDs.count) recommendations from API")
    self.loadEvents(from: eventIDs, completion: completion)
} catch {
    print("❌ Error decoding response: \(error.localizedDescription) — using defaults")
    self.loadEvents(from: defaultResults, completion: completion)
}
```

Problems visible in this "Before" code:
All string interpolations (`error.localizedDescription`, `httpResponse.statusCode`, `eventIDs.count`) are evaluated at runtime, in every build. Printing executes even in release builds, causing the overhead described above.

#### After Optimization
Conditionally check for debug sessions all over to reduce memory use beforehand
``` swift
if let error = error {
    #if DEBUG
    print("❌ Network error: \(error.localizedDescription) — using defaults")
    #endif
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard let httpResponse = response as? HTTPURLResponse else {
    #if DEBUG
    print("❌ Invalid response — using defaults")
    #endif
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard httpResponse.statusCode == 200 else {
    #if DEBUG
    print("⚠️ Server responded with \(httpResponse.statusCode) — using defaults")
    #endif
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

guard let data = data else {
    #if DEBUG
    print("❌ No data received — using defaults")
    #endif
    self.loadEvents(from: defaultResults, completion: completion)
    return
}

do {
    let decoded = try JSONDecoder().decode(RecommendationResponse.self, from: data)
    let eventIDs = decoded.recommendations.map { $0.id }
    #if DEBUG
    print("✅ Received \(eventIDs.count) recommendations from API")
    #endif
    self.loadEvents(from: eventIDs, completion: completion)
} catch {
    #if DEBUG
    print("❌ Error decoding response: \(error.localizedDescription) — using defaults")
    #endif
    self.loadEvents(from: defaultResults, completion: completion)
}
```

Key outcomes of this change:
All string interpolation and `print()` execution is removed from release builds at compile time. No runtime cost for debug messages in production. Behavior in debug builds stays identical for developers.

### Optimization Logic and Implementation Details
#### 1. `#if DEBUG` Eliminates Compilation of Debug Statements
`#if DEBUG` is a compile-time conditional. Any code inside the `#if DEBUG` / `#endif` block is excluded from release builds, where the standard `DEBUG` Swift flag is set for the Debug configuration. This means:
* The message string interpolation expressions are not evaluated in release builds.
* The compiled binary contains none of the guarded `print()` calls, removing the instruction and data overhead.
* No runtime check is required — the optimization is purely static and zero-cost at runtime in production.

#### 2. Minimal Invasiveness and High Safety
Wrapping existing `print()` calls in `#if DEBUG` is non-invasive: it keeps development-time logging intact while eliminating production impact. It's a low-risk change with immediate benefits:
* Performance: reduces CPU and memory allocations for common code paths.
* Security & Privacy: avoids accidental exposure of error messages or IDs in production logs.
* Maintainability: keeps logs close to the code that generates them; developers still see helpful messages in debug sessions.

### Testing Scenario Description (Guarded Debug Prints)
This scenario compares the app running frequent recommendation refreshes before and after applying `#if DEBUG` guards to `print()`.
#### Scenario Execution
1. Build and run the app in Release configuration.
2. Open the Events/Recommendations screen.
3. Trigger repeated refreshes (pull-to-refresh or programmatic refresh) 3-5 times.
4. Observe CPU usage, logs generated,etc. 
5. Repeat steps 1–4 in Debug configuration.

This scenario would demonstrates the optimization's effect on production builds (no debug overhead) while keeping development behavior unchanged.

#### Before Micro-optimization

![DebugRamS3](https://github.com/user-attachments/assets/d2a8cf0d-62f4-4abb-b6d2-dde1c6f7cf9f)

![MemoryUsageS3](https://github.com/user-attachments/assets/76acd5ac-3211-4214-ab0b-6471778fae48)

![TimeProfilerS3](https://github.com/user-attachments/assets/848c52b8-08fc-4f44-a020-2d757912f196)

#### After Micro-Optimization
![DebugRamS3-After](https://github.com/user-attachments/assets/0127f501-9f52-46b2-9b99-9f510138f9b3)

![MemoryUsageS3-After](https://github.com/user-attachments/assets/1e489c34-1370-43d8-ba46-b5305c2e976a)

![TimeProfilerS3-After](https://github.com/user-attachments/assets/ba216865-6532-46a0-a443-4dc3ce1e6a2a)

#### Analysis of results:

1. **CPU Usage Comparison:** Before the micro-optimization, the CPU gauge climbed to 66 percent during the repeated recommendation-refresh flow, with a very sharp peak reaching 176 percent at the beginning of the scenario. The CPU timeline in Instruments shows long, dense stretches of activity across the middle cores, which is typical when the app executes expensive string interpolations and print operations every time the network callback fires. Although print may seem harmless, each call formats strings, allocates memory, and pushes data through the system logging pipeline. When the recommendation feature refreshes several times in rapid succession, these prints stack up and create bursts of unnecessary work. After guarding all debug prints with #if DEBUG, the CPU graph becomes visibly lighter. The gauge drops to 28 percent, the peaks are lower even during the initial load, and the activity is more evenly distributed. The reduction in small CPU spikes indicates that the app no longer wastes cycles formatting log messages during release builds.

2. **Memory Usage and Stability:** Memory usage in the “before” scenario reached 189 MB and stayed in that higher band throughout the run. The shape of the memory graph shows several tall blocks that stabilize only after a series of allocations, which comes from the creation of temporary String objects generated by the unguarded print statements. Since each print call requires string interpolation and formatting, the allocator must handle repeated short-lived strings, which increases noise in the heap. After the optimization, memory consumption drops to around 150 MB and the overall graph becomes smoother. The allocator still performs work because the recommendation decoder and other parts of the flow remain unchanged, but the number of unnecessary short-lived strings is lower. This reduces memory churn, especially in the smaller allocation categories, and makes the memory profile more predictable during repeated refresh cycles.

3. **Memory Allocation Patterns:** Before applying the debug guards, the Allocations instrument reveals a heavy concentration of tiny transient blocks, particularly in the typical 32 to 128 byte range associated with String storage and interpolation buffers. Each print call contributes to this pattern since Swift must build the interpolated message before sending it to the system logger. During the repeated recommendation refreshes, these prints fire in multiple code paths (network errors, HTTP validation, missing data, decoding, and even successful responses), which amplifies the number of small, short-lived allocations. After the optimization, the Allocations timeline shows a moderate reduction in transient spikes and a more controlled allocation curve. The persistent memory footprint remains similar, which is expected, but the drop in transient string allocations means that the memory allocator performs fewer micro-tasks. This cuts down not only heap pressure but also the CPU cost associated with frequent allocation and deallocation.

4. **Overall Impact on Performance:** The impact of guarding debug prints is clear across both CPU and memory metrics. The CPU gauge drops from 66 percent to 28 percent and the timeline becomes cleaner, showing that removing runtime string formatting and logging in production prevents the repeated bursts of work seen earlier. Memory usage also improves, decreasing from 189 MB to around 150 MB during the same repeated refresh cycle. More importantly, the app eliminates the hidden cost of producing log messages that the user never sees. This contributes to better battery efficiency, smoother interactions, and lower overall overhead in the recommendation workflow. Even though this micro-optimization changes only a few lines of code, it has measurable effects when the feature is used repeatedly in a short time span. By ensuring that expensive print operations run only in debug builds, the production version becomes leaner, faster, and more predictable, which is exactly the goal of micro-optimizing frequently executed paths in a mobile application.

## <a id="34"></a> Flutter App Micro-optimization
## <a id="fl-01"></a> Flutter App Micro-optimizations: Reducing Unnecessary Work in UI Rendering and Map Processing
### Overview

This set of micro-optimizations focuses on improving performance and responsiveness across various sections of the Flutter application. These optimizations minimize view repainting, the constant creation of components, and the use of sensors. By improving Flutter's rendering flow, we prevent widgets from being frequently rebuilt or expensive operations (such as generating bookmark icons or creating heavy tabs) from being repeatedly executed. These operations can put a heavy load on the CPU, GPU, and memory, impacting frame performance and the user experience. By isolating widgets that require intensive repainting, caching expensive objects, and deferred view creation only when needed, these optimizations reduce unnecessary work and deliver smoother user interface interactions.
---

### Problem Identification
#### 1. Isolating Repaints in `HomeView` Using `RepaintBoundary`
##### 1.1 Problem Identification

The `HomeView` consists mostly of static UI elements:
- Custom header (user info)
- Navigation buttons (Weekly Challenge, Wish Me Luck, etc.)
- Static layout structure
- `RecommendationsSection` — updated every time the user opens or refreshes the Home screen
Because this widget was embedded directly inside the Home view without isolation, any update to the recommendations forced the entire Home screen to repaint, wasting GPU work and causing slowdowns on mid-range devices.

##### 1.2 Specific Issues

-	** Issue #1 — Entire Home View Repaints**
For the structure when the user change to the home view all the view is repaints but only the recommendation section change. 
-	**Issue #2 — Frequent Navigation Makes It Worse**
Users often:
- Switch between views
- Return to Home repeatedly
- Trigger the recommendations reload multiple times per session
This amplified repaint cost across the entire screen.
---
##### 1.3 Code Changes
###### Before Optimization
```dart
// Carga dinámica de recomendaciones con FutureBuilder
RecommendationsSection(),
```
###### After Optimization
```dart
// Carga dinámica de recomendaciones
// Optimización
RepaintBoundary(
  child: RecommendationsSection(),
),
```
#### 2. Caching BitmapDescriptor Icons and Avoiding Marker Recreation
##### 2.1 Problem Identification
Creating BitmapDescriptor objects is expensive because it involves:
•	Image decoding
•	Hue processing
•	GPU texture uploads
In the original implementation, marker icons were regenerated every time _getMarkerIcon() was called, even though they always produced the same two or three icon variants.
Likewise, markers were being recreated unnecessarily, even when the event data did not change.
##### 2.2 Specific Issues
-	**Issue #1: Marker icons recreated every time**
-	**Issue #2: Marker objects rebuilt even if identical to the previous build**
-	**Issue #3: Nearby/normal markers caused repeated defaultMarkerWithHue() calls**
##### 2.3 Code Changes
###### Before Optimization
```dart
BitmapDescriptor _getMarkerIcon(Event event, bool isNearby) {
  if (isNearby) {
    return BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueRose);
  }
  return BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueOrange);
}
```
###### After Optimization
```dart
static final BitmapDescriptor _nearbyIcon =
    BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueRose);

static final BitmapDescriptor _normalIcon =
    BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueOrange);

static final BitmapDescriptor _userIcon =
    BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueAzure);

// Optimization: return static cached icon
BitmapDescriptor _getMarkerIcon(Event event, bool isNearby) {
  return isNearby ? _nearbyIcon : _normalIcon;
}
```

#### 3. Lazy Tab Construction and Preventing Unnecessary Rebuilds in Navigation
##### 3.1 Problem Identification
The application uses a BottomNavigationBar to switch between views. Originally:
•	All tab views were constructed at startup.
•	Even tabs the user never visited were created.
•	Navigating between tabs caused full widget rebuilds.
•	Heavy views (like maps or long lists) were reprocessed every time their tab became active.
This caused unnecessary CPU usage and GC pressure.
##### 3.2 Specific Issues
-	**Issue #1 — Rebuilds on every tab change**
-	**Issue #2 — Costly views (Map, Home) rebuilt unnecessarily**
##### 3.3 Code Changes
###### Before Optimization
```dart
int _currentIndex = 0;

final List<Widget> _screens = [
  HomeView(),
  EventsView(),
  ProfileView(),
];

@override
Widget build(BuildContext context) {
  return Scaffold(
    body: _screens[_currentIndex], // Rebuilds entire screen on tab change
    bottomNavigationBar: BottomNavigationBar(
      currentIndex: _currentIndex,
      onTap: (index) {
        setState(() {
          _currentIndex = index;
        });
      },
      items: [...],
    ),
  );
}
```

###### After Optimization
```dart
             ? Navigator(
                    key: _navigatorKeys[1],
                    onGenerateRoute: (settings) {
                      // Optimization: Check for pending args or settings.arguments
                      final args = _pendingMapArgs ?? 
                          ((settings.arguments is Map)
                              ? Map<String, dynamic>.from(settings.arguments as Map)
                              : null);
                              
                      // Clear pending args after use to avoid reusing them unexpectedly
                      if (_pendingMapArgs != null) {
                         _pendingMapArgs = null;
                      }
                      final startWithMap =
                          args?['startWithMapView'] as bool? ?? false;
                          
                      return MaterialPageRoute(
                        builder: (_) =>
                            EventsMapListView(startWithMapView: startWithMap),
                      );
                    },
                  )

```
#### Test Scenario Description (Reducing Unnecessary Work in UI Rendering and Map Processing)
This scenario will evaluate the application's performance by having the student interact between different windows and functionalities, such as the recommendations list, the map, and window-to-window interaction. The scenario involves opening the application and having the student interact between the weekly challenge, events, and profile windows, as well as interacting with nearby events, while the application's performance metrics are measured.
#### Scenario Execution
1. Open the application.

2. Navigate between the event view, map within events, and wish me luck.

3. Interact between views.

4. Return to the home window.
 6. Repeat steps 3 through 4 until each view has been accessed a total of 3 times in the same session.

The goal of entering and exiting is to evaluate whether the optimization improved application performance by avoiding repainting views or the recurring construction of bookmarks, as well as window reconstruction.
##### Before Micro-optimization
<img width="939" height="430" alt="image" src="https://github.com/user-attachments/assets/18591529-0069-4c4b-9b16-1512f6b7c3ae" />
_Interaction between the home, events, map and wish me luck views_
<img width="939" height="423" alt="image" src="https://github.com/user-attachments/assets/31ba5098-ca4e-455f-8245-64c6a0237a70" />
_Interaction between the home, events, map and wish me luck views_
##### After Micro-optimization
<img width="940" height="437" alt="image" src="https://github.com/user-attachments/assets/c1be6475-0a58-479d-9915-81eb4df9bc5f" />
_Results after to apply the microoptimization_
<img width="940" height="417" alt="image" src="https://github.com/user-attachments/assets/c632d698-ea70-49d0-af7a-3fee2885eacc" />
_Results after to apply the microoptimization_

The collected performance data compares the application’s rendering and CPU behavior before vs. after introducing microoptimizations. The optimization aims to prevent unnecessary repaints when navigating between windows (Home → Events → Map → Profile → Home), which previously triggered full-screen repaints even though only the recommendations widget changed, additionally It prevents the constant creation of markers on the map and the constant building of windows. The results show substantial improvements in UI thread execution time, rasterization time, jank frequency, and CPU load. Together, these indicate that isolating the recommendations list prevented the rest of the Home UI tree from being rebuilt and repainted on every navigation event.


#### 4. Accelerometer Optimization and Sensor Lifecycle Management

##### 4.1 Problem Identification

The application uses the accelerometer to trigger actions such as shake-to-activate (e.g. “Wish Me Luck”). Originally, the accelerometer listener remained active regardless of the app state, causing sensor events to be processed even when:
•	The relevant view was not visible
•	The feature was disabled (offline or restricted state)
•	The user was navigating other tabs
•	This resulted in unnecessary continuous sensor processing and unintended triggers.
This caused unnecessary CPU usage and GC pressure.

##### 4.2 Specific Issues
-	**Issue #1 — Sensor always active**

Accelerometer events were processed even when the feature could not be executed.

-	**Issue #2 — Redundant CPU work**

High-frequency sensor updates generated unnecessary computations every frame.

-	**Issue #3 — Accidental triggers**
 
Shakes could be detected when the action was not allowed, leading to confusing UX.

##### 4.3 Code Changes
###### Before Optimization
```dart
 @override
  void initState() {
    super.initState();
```

```dart
 @override
  void dispose() {
    _shakeController.dispose();
    super.dispose();
  }
```
```dart
void _initAccelerometer() {
    // The sensors_plus package is constantly updated, so we use the event stream to get real-time data of the accelerometer
    _accelerometerSubscription = accelerometerEventStream().listen( 
          (AccelerometerEvent event) {
        _detectShake(event);
      },
      onError: (error) {
        debugPrint('Error en acelerómetro: $error');
      },
    );
  }
```

###### After Optimization
```dart
  @override
  void initState() {
    super.initState();
    _isActive = true;
    _initAccelerometer();

```
```dart
   @override
  void dispose() {
    _isActive = false;
    _accelerometerSubscription?.cancel();
    _shakeController.dispose();
    super.dispose();
  }

```

```dart
   void _initAccelerometer() {
    _accelerometerSubscription?.cancel();
    // The sensors_plus package is constantly updated, so we use the event stream to get real-time data of the accelerometer
    _accelerometerSubscription = accelerometerEventStream().listen( 
          (AccelerometerEvent event) {
        _detectShake(event);
      },
      onError: (error) {
        debugPrint('Error en acelerómetro: $error');
      },
    );
  }
```

The accelerometer logic was refactored to follow proper widget lifecycle management:

* The accelerometer stream is initialized once during initState.
* Any existing subscription is canceled before creating a new one.
* An _isActive flag prevents unnecessary processing when the widget is inactive.
* All subscriptions and animation controllers are properly disposed in dispose().

This ensures that sensor events are processed only when the screen is active.
#### 4.4 Test Scenario Description (Wish me Luck)
This scenario simulates a student frequently checking the "Wish Me Luck" section. The user opens the application, navigates to the "Wish Me Luck" section, and shakes their phone to see what event it recommends. They then return to the home screen and repeat the process. This way, we aim to evaluate the application's call and accelerometer performance and whether it improved after applying the optimization.

#### Scenario Execution
1. Open the application.

2. Navigate from the home screen to the "Wish Me Luck" screen.

3. Remain on the "Wish Me Luck" screen and shake the phone.
4. Return to the previous screen (exit the "Wish Me Luck" screen).

5. Immediately navigate back to the Weekly Challenge screen. 6. Repeat steps 3 through 5 until the Wish Me Luck screen has been accessed a total of 10 times in the same session.

This repeated entry/exit pattern overloads the accelerometer-related methods and allows for a comparison of performance and resource usage before and after micro-optimization, while maintaining the user experience unchanged.

##### Before Micro-optimization
<img width="939" height="428" alt="image" src="https://github.com/user-attachments/assets/55706899-eaa2-4ad1-b33a-815272feb702" />

##### After Micro-optimization
<img width="940" height="440" alt="image" src="https://github.com/user-attachments/assets/23c48566-b30f-4bb8-afc4-6a137722e7e4" />

Based on the tests performed, it can be observed that with the micro-optimizations implemented, the number of accelerometer instances decreased considerably, as did the size used by each instance, suggesting improved application performance. The number of instances was reduced to approximately one-quarter of the unoptimized instances, demonstrating a significant improvement in application functionality. 

---
# <a id="4"></a> 5. View Catalogue

This section shows (in a table) all the views created in the app. All the views mentioned, were implemented in both the Swift and Flutter apps. The views created for this Sprint 4 are marked. 

| Name                    | Sprint 4? |
|-------------------------|-----------|
| Start View              |           |
| Login View  |           |
| Email Verification View               |           |
| First-time questionnaire View               |           |
| Home View               |           |
| List Event View     |           |
| Map Event View     |           |
| Detail Event View     |           |
| Comment View     |           |
| Wish Me Luck View     |           |
| Profile View     |           |
| Recommendations based on free time View     |           |
| Weekly Challenge View     |           |
| Mood/Personality questionnaire View            | X         |
| User Badges View               | X         |
| News View                  | X         |

# <a id="5"></a> 6 & 7b. Business Questions

## <a id="51"></a> BQ Implemented in Sprint 2

| # | Business Question (BQ) | Type | Transformation/Queries | Implemented Visualization (Type and Details) |
|---|-------------------------|----------|------------------------|----------------------------------------------|
| 1 | What is the device type and operating system that causes the most app crashes in the last month? | Type 1 | Filter last 30 days from crash logs (Crashlytics export) | Horizontal bar chart with the number of crashes by OS types and devices |
| 2 | How many days have passed since the user last interacted with the “Wish Me Luck” roulette feature? | Type 2 | Save the date when the user last used the functionality (shaking the phone or clicking the button), then compare with today’s date | Show the user the number of days since they last used it, in an interactive and attractive way |
| 3 | How many activities from the weekly challenge has the user completed in the last 30 days? | Type 2 | Count completions in the database, based on user input confirming attendance | Calendar view highlighting the days attended with color |
| 4 | Does the user usually prefer indoor or outdoor activities? | Type 2 | Collect preference during onboarding questionnaire, update dynamically with event attendance data | “Heat bar” visualization, with indoor/outdoor preference on opposite ends |
| 5 | What percentage of users use the “Wish Me Luck” feature compared to browsing the activity list manually? | Type 3 | Compute distinct users who used roulette vs. browsing in the last 30 days; show share and overlap | Bar chart comparing the proportions, in the analytics dashboard |
| 6 | Which are the most common activity types preferred among unique users in the past month? | Type (2 and 4) | Count distinct users engaging with each activity_type in the last 30 days (avoiding repeated participation bias) | Horizontal bar chart of top 5–10 activity types, segmented by preference |

## <a id="52"></a> BQ Implemented in Sprint 3

|№|Business question|Type|Rationale| View in which it was implemented|
|--|----|----|---|---|
|7| How many times has the user requested directions to an event location through the map?| Type 3 | he map’s navigation feature to assess engagement with real-world event locations. Tracking these requests helps identify how users rely on in-app navigation, which events generate more on-site interest, and potential usability or accessibility issues in the map integration. Insights guide product decisions, such as improving map performance, refining event details, or optimizing the route-request experience. | Analytics Dashboard |
|8| Which are the best and worst rated events in a month?| Type 4 | By analyzing monthly event ratings, the organization can identify which events consistently receive high engagement and satisfaction, as well as those that perform poorly. These insights can be monetized or strategically leveraged in several ways: For example, attract sponsors, featured in premium recommendations, or used to negotiate partnerships with third-party event organizers. Conversely, identifying low-rated events helps refine the event curation process, improve quality standards, and provide feedback to partners or vendors. This insights can be used to improve user experiences, attract sponsors or experts, apply marketing strategies, target specific audiences, or cohost events aligned with user preferences.  |Analytics Dashboard.  |
|9| How often does the user open the campus map feature per week?| Type * (Type 1 & 3) | This question tracks raw, system-level behavior so it functions as a Type 1 telemetry KPI. At the same time, because it focuses on a single feature (the campus map), the results directly guide product decisions (Type 3): whether to surface the map more prominently, fix UX friction or performance regressions, target specific segments of user, or even deprecate it (if is not frequently use) and pre/post-release comparisons. |Analytics Dashboard |

## <a id="53"></a> BQ Implemented in Sprint 4
Because our team is split across two implementation languages, each member implemented one Business Question (BQ) in both languages. We have three members, so we produced three unique BQs, each delivered twice (once per language), which satisfies the rule “X = number of group members” while aligning with the bilingual scope of the project. All three BQs are different from the Sprint 2 deliverable and were derived from the Sprint 1 definition, staying within the allowed cap per question type. This approach ensures fair individual contribution, language parity, and clear traceability for the Viva voce.

The following table contains the business questions that were implemented for this sprint, with their respective type, rationale, and the view in which they were implemented. The questions proposed are different form the ones implemented in the Sprint 2 and Sprint 3, and also they are NOT a subset of the Sprint 1. In reality we checked the amount of questions per type was the limit of the Sprint 1, and checked the amount done for the following Sprints. Based on that review, we propose the next questions:

|№|Business question|Type|Rationale| View in which it was implemented|
|--|----|----|---|---|
|10| How many badges has the user unlocked since joining the app? | Type 2 | Knowing how many badges a user has unlocked helps assess whether the badge system effectively motivates exploration and progress. If users unlock few badges, the experience may feel unrewarding or unclear. However, if they unlock many, it indicates the system is boosting engagement and guiding users through the app in a meaningful, enjoyable way.  | On the badges view |
|11| How many times do users start and complete the Mood/Personality Quiz?| Type 3 | This question measures real engagement with the Mood/Personality Quiz feature. By comparing how often users start and successfully complete the quiz, the team can determine if the feature is valuable and easy to use, or if it needs changes (shorter flow, better UI, different placement) or even deprecation. The insights support decisions about updating, promoting, or replacing this feature.|Analytics Dashboard.|
|12| Which are the top 3 most liked event categories shown in the News section? | Type 4 | Because news are meant to be rotated very often, knowing the most liked event categories can help managers and event creators know what is most likely to be well received by users in the app. |Analytics Dashboard|

# <a id="6"></a> 4.a & 7.e Multi-threading Strategy for Sprint 4
## Swift
For multithreading, the DispatchQueue was used, following design patterns used in past sprints and following the best practices. This means, using asynchronous queues whenever a task takes a long time, a network fetch is required, or simply the task has a ton of sub-divisions, best handled by multiple worker threads. Additionally, the GUI updates remain on the main thread to prioritize the presentation of the interactive screens. Most asynchronous queues meant for the types of tasks mentioned before, use a mix of "userInteractive" and "background" types to best realize the tasks they are meant to focus on. 
Some async-await instances are also found, as well as Task usage. All corresponding to their appropriate functionalities and limitations. Depending on the case, one is used over the other. In some cases, even multiple were used in a single function to accelerate speed without risking consistency (by using weak references, object creation outside of loops, etc). 

## Flutter
To implement multi-threading in the Flutter app, several concurrency mechanisms were integrated to ensure smooth UI performance and efficient background processing. The app uses a combination of Future with Handler, Future with Handler and async–await, and Isolate to handle different asynchronous tasks depending on their complexity and resource usage. 

The app uses Future with Handler and Async–Await to manage key asynchronous tasks such as news listing, saving data from the quiz and fetching the badges information. In these tasks, this approach loads cached elements instantly, keeping the UI responsive. This structure provides smooth, error-tolerant performance across all modules 

Additionally, the app uses Isolate to calculate the result obtained on the quiz and to update the data of the badges. By running these tasks independently using Flutter’s compute() function, the app can fetch data, process information, and store new results efficiently without affecting responsiveness. Once the isolate completes its work, the updated recommendations are sent back to the main thread to refresh the UI seamlessly.

# <a id="7"></a> 4.b & 7.d Local Storage Strategy for Sprint 4
## Swift
In this sprint we reused the same three local-storage strategies to balance performance, offline support, and data complexity: SQLite, Realm, and UserDefaults. SQLite is still our backbone for big, structured datasets that need filtering, sorting, and efficient queries. We persist these larger collections locally so the app can load fast, work reliably with hundreds of records, and remain responsive even when the user is offline or the network is slow.

For smaller pieces of information, we rely on Realm and UserDefaults. Realm is used for complex, interrelated objects that change frequently, taking advantage of its object relationships and live updates without extra synchronization code. UserDefaults is reserved for tiny, user-scoped values (flags, timestamps, preferences) that need instant access and are easy to store and retrieve. Together, these three layers let us store just the right data in the right place, keeping the app lightweight, reactive, and ready for future recommendations and analytics.

## Flutter
For the Flutter application, the main strategy implemented for local storage is the use of a local database (SQLite3) to save the questions used on the quiz, the badges, and detailed information about each news. This ensures that users can still access important content even when offline, maintaining a smooth and consistent experience. 

Additionally, we use local JSON files to store the specific user-badges data that is displayed on the app. Also, it is used to store the result of the quiz. This helps manage dynamic or temporary information efficiently without overloading the database. 

Finally, we implemented the SharedPreferences strategy to store essential user preferences, such as the number of badges the user has unlocked and the category of the result of the last quiz. These elements enhance personalization and ensure a consistent experience across sessions, even without internet access. 

# <a id="8"></a> 4.c & 7.f Caching Strategy for Sprint 4

## Swift
In this sprint we kept the same multi-layered caching architecture and focused on applying it consistently across the new features. We continue to rely on Firebase/Firestore’s built-in offline persistence for fast, reliable syncing of remote data, letting the SDK handle transparent caching, conflict resolution, and background refresh. On top of that, we complement it with our own in-memory caches (NSCache and lightweight dictionaries) so the most frequently accessed data can be served instantly without hitting the network or disk.

NSCache is tuned per use case by adjusting size limits, expiration windows, and maximum item counts depending on each feature’s data volatility and memory footprint. More static or reusable assets (like images, precomputed results, or quiz configuration) are allowed to live longer in cache, while highly dynamic data is given shorter TTLs to stay fresh. Together, Firebase’s built-in cache and our configurable NSCache layer let us trade off freshness vs. speed feature-by-feature, reducing unnecessary calls while keeping the UI responsive and data consistent.

## Flutter
For this sprint, the caching strategy focuses on separating lightweight data from heavy media content. An LRU cache is used to store the news metadata, specifically the news name, description, and ranking. This allows the app to quickly display information without repeatedly querying the network or local database. In contrast, Flutter’s default image cache is used to handle the news images, relying on the framework’s built-in optimization for image loading and memory management.

For user badges, an LRU cache with a one-hour expiration is implemented to store the user’s badge data that is frequently accessed by the UI. When a full or updated list of badges is required, the application relies on Firebase’s cache, ensuring that badge information is retrieved efficiently while remaining up to date.

The quiz result is also stored using an LRU cache, allowing immediate access after completion without recalculating or re-fetching data. For news browsing, Firebase cache is used to manage pagination in the quiz, reusing previously marked answers to avoid the need for the user to mark them again. Additionally, a local network image cache is applied for profile image to improve loading performance and support offline or low-connectivity scenarios.


# <a id="9"></a> 4.d & 7.c Eventual Connectivity Strategies

| ID | Title                    |                                                   Event Description                                                  |                                                 System Response                                                 |                     Possible Antipatterns                     | Caching and Retrieving Strategy | Stored Data Type |
|----|--------------------------|:--------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------:|:-------------------------------:|:----------------:|
| 1 | No connectivity on the quiz | The user completes the quiz and taps Done or opens the Quiz Results view without internet connectivity (Wi-Fi or mobile). | Offline-first. Quiz results use a three-layer fallback—in-memory LRU cache/NSCache → local file storage (JSON)/Realm DB → network (Firebase) to display the last completed quiz result with a “Saved offline” or “Last synced” timestamp, and automatic background sync when connectivity returns. | Anti-Pattern #4: Lost Content; Anti-Pattern #3: Non-informative message; Anti-Pattern #7: Unavailable functionality after connection recovery (prevented via automatic sync). | Flutter/Dart: three-layer retrieval for quiz results (LRU cache → local JSON file → Firebase) Swift: Flutter/Dart: three-layer retrieval (NSCache → Realm DB → Firebase). For both apps the result calculation are local; network is used only for synchronization. | Per-user quiz result (scores, categories, type, timestamp) stored locally in JSON/RealmDB; lightweight UI metadata cached separately for fast rendering (UserDefault in Swift)|
| 2 | No connection on badges | The user opens the Home or Profile screen where badges and achievements are displayed, but the device has no internet connection (Wi-Fi or mobile). | Offline-first with eventual consistency. The app retrieves badge data using a layered strategy: in-memory LRU cache → local storage (SQLite + local JSON) → network. If badges were previously fetched, unlocked, in-progress, and locked badges are displayed immediately from cache or disk, with visual indicators such as “Offline” or “Last synced”. A background sync automatically refreshes badge progress once connectivity returns. | Anti-Pattern #3: Non-informative message (avoided by explicitly showing offline state and last update timestamp). | Flutter/Dart: badge sets are cached using an LRU in-memory cache; static badge definitions are loaded from SQLite; user progress is read from local JSON files. Network calls are deferred until connectivity is restored. | Static badge metadata stored in SQLite; per-user badge progress stored in local JSON files; lightweight counters cached via SharedPreferences; recently accessed badge sets kept in LRU cache. |
| 3 | No connection for news feed | The user goes to the news feed view, while having no connection. | Offline-first resolution, with eventual reconnection consistency. The app features a 3-layer protection, with cache for short-time storage, local storage for a longer maintenance of information, and lastly a network fallback to retrieve current data. The app loads whatever it has in cache. If nothing is found, it then checks local storage, and if nothing is found again, it falls back to network. While the device is connected, this information is updated in the background and compared to stored data. | Anti-Pattern #4: Lost Content; Anti-Pattern #3: Non-informative message; Anti-Pattern #7: Unavailable functionality after connection recovery (prevented via automatic sync in background). | Swift: Caching is done using NSCache, modified for better adaptation. Then, local storage is managed with SQLite. Finally, for retrieving, as mentioned earlier, if connected the app will refresh news on the background and update cache and local storage via worker threads. | Data stored includes the description for the event, like counts and users who have liked, image url for the news, and the event_id for the associated event. |


## Eventual Connectivity Diagrams
The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.

### Scenario 1
![Scenario1](https://github.com/user-attachments/assets/2c8838f0-27ae-4595-8a2f-3246228895e8)

### Scenario 2
![Scenario2](https://github.com/user-attachments/assets/2c8838f0-27ae-4595-8a2f-3246228895e8)

### Scenario 3
![Scenario3](https://github.com/user-attachments/assets/2c8838f0-27ae-4595-8a2f-3246228895e8)

# <a id="10"></a> 8. Ethics Video
[Link Video](https://youtu.be/tMpRLCz__HQ)

# <a id="11"></a> 9. Work distribution
Our team intentionally divided the work equitably across all members. Because many deliverables were co-created, raw activity metrics (such as number of: commits, pull requests, and issues) are not reliable indicators of individual contribution. Working styles varied: some teammates made fewer, larger commits while others preferred many small commits; some split tasks into granular bug-fix issues, while others addressed multiple items in a single PR. We also paired on tasks and invested time in reviews and coordination, which those metrics don’t fully capture.

To provide a fair, transparent view, we compiled the contribution matrix in the linked Excel file. It itemizes deliverables and ownership, and shows that responsibilities were planned and executed evenly. Every teammate contributed meaningfully across research, design, implementation, and documentation.

[Excel link](https://uniandes-my.sharepoint.com/:x:/g/personal/n_villegasc_uniandes_edu_co/IQCbC6lb0zTASrNfYtDdQrLDAX-UGMTY9adY7vknttAJ_O0?e=Bm6p02)


