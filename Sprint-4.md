# <a id="0"></a> **Sprint 4 – Final Deliverable**
## Index
[Sprint 4 - Home](#0)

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
| 14 | x | x | x | x |
| 15 | x | x | x | x |

# <a id="2"></a> 2. Value Proposition

# <a id="3"></a> 3. Micro-optimization Strategies
## <a id="31"></a> Swift App Micro-optimization: Reuse Created Objects Instead of Recreating Them

### Overview

This micro-optimization addresses a performance issue in the `WeeklyChallengeCacheService` class where objects are unnecessarily recreated across multiple methods. While this pattern doesn't occur within loops, the affected methods are called frequently during user interactions with the weekly challenge feature—such as checking cache validity, storing data, and debugging cache state.

The core problem is the redundant calculation of week identifiers and repeated construction of cache keys. Each cache operation creates a new `Date()` object, calculates the week identifier, and constructs a cache key through string interpolation. When users interact with the weekly challenge screen—entering it, refreshing data, or switching views—these operations can occur dozens of times within minutes, creating unnecessary CPU overhead and memory allocations.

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

Each method constructs cache keys through string interpolation: `"\(userId)_\(weekId)"`. This involves memory allocation, string copying, and formatting operations. When performed repeatedly with identical inputs—common when multiple cache operations occur for the same user—we create duplicate string objects serving the same purpose.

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

This strategy exploits temporal locality—when users interact with the weekly challenge, multiple operations occur in rapid succession. All now reuse the same calculated week identifier.

#### 2. Centralized Key Generation Through Helper Method

The `cacheKey(for:)` helper method centralizes cache key generation. It takes a user ID and returns the formatted cache key by combining it with the current week identifier (retrieved through `currentWeekId`).

This centralization ensures consistent key format across operations, creates a single point of maintenance, and improves code readability by replacing string interpolation with a semantic method call.

Performance-wise, we eliminate redundant string interpolations. Each call performs one string interpolation using the cached week identifier, so a sequence of operations now performs just one week calculation and one interpolation per user ID, rather than both for every method call.

All four cache methods are updated to call `cacheKey(for: userId)` instead of manually constructing keys. The remaining logic stays unchanged, preserving the public API and behavior.



## <a id="32"></a> Flutter App Micro-optimization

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
| Monthly Highlighted event               | X         |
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
|10| x | Type 2 | x  | On the view |
|11| How many times do users start and complete the Mood/Personality Quiz?| Type 3 | This question measures real engagement with the Mood/Personality Quiz feature. By comparing how often users start and successfully complete the quiz, the team can determine if the feature is valuable and easy to use, or if it needs changes (shorter flow, better UI, different placement) or even deprecation. The insights support decisions about updating, promoting, or replacing this feature.|Analytics Dashboard.|
|12| x | Type 4 | x |Analytics Dashboard|



# <a id="6"></a> 4.a & 7.e Multi-threading Strategy for Sprint 4


# <a id="7"></a> 4.b & 7.d Local Storage Strategy for Sprint 4


# <a id="8"></a> 4.c & 7.f Caching Strategy for Sprint 4


# <a id="8"></a> 4.d & 7.c Eventual Connectivity Strategies


# <a id="9"></a> 8. Ethics Video
[Link Video](https://youtu.be/tMpRLCz__HQ)

# <a id="10"></a> 9. Work distribution


