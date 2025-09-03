# **Sprint 1– Solution context and design**

## Index
[1. Problem details](#1)

> [1.1 Problem](#11)

> [1.2 Proposed Solution](#12)

> [1.3 Revenue Model](#13)

> [1.4 Value Proposal](#14)

[8. FS (Functional Scenarios)](#8)

[9. QS (Quality Scenarios)](#9)





## <a id="1"></a>  1. Problem details
### <a id="11"></a> 1.1 Problem


Free periods are usually a good thing for students; whether it is used to have lunch, study or spend quality time with friends. However, we noticed that after a while of students repeating the exact same tasks, these become repetitive and usually not fulfilling. Thus, an activity-seeker or a database containing possible things you could do during free periods around campus. Essentially, somewhere plans and possibilities could be categorized and catalogued for the comfort of students in the search of the best thing to do during a free period for as long as it may be.

### <a id="12"></a> 1.2 Proposed Solution

We devised the idea of an application that acts as a database containing the best places, activities and events that occur around and in campus, utilizing personalized profiling to understand what the user would likely be interested in when looking for the ideal plan. We propose to develop a user-friendly app for iOS and Android aimed at students. We decided to make interactive features, like the search bar, the list of activities, detailed information for each addition to the database of activities and reviews of users who have already participated in these. Ideally, a map feature to locate and navigate towards the activity would also be implemented, and a scheduler to look for coinciding periods for your group of friends to participate in an event of your choosing. Thus, we proposed the application that could potentially solve these issues thoroughly by proposing and recommending these activities on the daily and being accessible and intuitive in its usage.

### <a id="13"></a> 1.3 Revenue Model

Our revenue model is based on integrating advertising in a way that feels natural, rewarding, and valuable for students while offering strong opportunities for advertisers. The two main strategies are **Rewarded Video Ads** and **Native Ads**, both designed to enhance the user experience without interruptions.

#### <a id="14"></a> 1.3.1 Rewarded Video Ads
Students can choose to watch short video ads (15–30 seconds) and earn **tokens** as a reward. These tokens can later be **redeemed at participating stores on campus** for benefits like discounts, special deals, or free items. This approach motivates students to engage with ads voluntarily, ensuring they see real value in their participation.  
For advertisers, this format guarantees completed views and higher engagement rates compared to traditional ad placements, while giving their brand a positive and rewarding association.

#### 1.3.2 Native Ads
Native ads will appear seamlessly within the app, integrated into sections such as **“Activities Near You”**, **category recommendations**, or **event suggestions**. For example, a local coffee shop might appear as a sponsored option under “Food & Drinks”.
This keeps the ad experience relevant and useful, helping students discover new options while businesses gain contextual exposure in the right categories.

#### 1.3.3 Why this model works
This approach monetizes the app without creating paywalls or complex in-app purchase systems. It provides tangible rewards for students through campus partnerships and gives advertisers precise targeting by location, category, and user interest—resulting in higher engagement and measurable impact.


### 1.4 Value Proposal

Our value proposal is centered on helping students make the most out of their free periods by providing a **simple, intuitive, and personalized way to discover activities and experiences on campus**. Instead of repeating the same routines or wasting time deciding what to do, students will have instant access to curated options that match their interests, schedule, and location.

The app delivers **convenience and variety**, allowing users to explore new opportunities such as events, activities, or places they might not have discovered otherwise. Personalized recommendations ensure that each student receives suggestions that truly fit their preferences, creating a more enjoyable and meaningful use of their free time.

Additionally, the **Rewarded Ads system** turns engagement into real benefits. By watching short, optional ads, students can earn tokens that can be redeemed at participating campus stores for discounts or special offers—adding extra value to the experience without any cost to the user.

In short, the app transforms idle moments into **opportunities for fun, learning, and social connection**, making every free period more productive and enjoyable.


# <a id="8"></a> 8. FS (Functional Scenarios)

|id |Title | Precondition | Scenario | Interaction |
|----|---------|-------------|----------|----------|
|1|Explore events on a map| Given that the user has the location services enabled.| As a user, I want to explore different events and activities, applying filters for type, duration, cost, location, availability, and travel time. So that I can quickly identify the events that match my schedule and interests. |User applies filters on the map, then the system highlights matching events.|
|2| Personality quiz for activity suggestions|User is logged in and the quiz module is available.  | As a user who doesn’t know what activity to choose, I want to answer a built-in personality quiz, so that I can receive suggestions for activities that fit my preferences. | User completes the quiz; the system analyzes responses and presents a list of personalized activity suggestions. |
|3| Weekly themed challenges| User is logged in and the weekly challenges are available. | As a user, I want the weekly themed challenges to be varied, so that I stay motivated to step out of my routine and try new things. | User views weekly challenges; the system displays a varied set of themed challenges with details and progress tracking. |
|4| Browse activities by category  | Activity database is up-to-date. | As a user, I want to see activities organized by name, category, and type, so that I can easily browse relevant options. | User navigates the activity list and selects sorting options; the system displays activities organized according to the selected criteria. |
|5| View activity details  | Activities information is collected and upload to the data base.  | As a user, I want to see the key information of different activities, such as duration, cost, requirements, and location, so that I can choose the activity I want to do the most. | User selects an activity; the system shows detailed information for that activity. |
|6| Leave reviews and ratings | User is logged in and the activity exists in the system. | As a user, I want to leave comments and rate activities, so that I and others can select better activities based on user experiences. | User submits a comment and rating; the system saves the review and updates the activity’s overall rating. |
|7| “Wish Me Luck” roulette for random suggestions | User has previously set preferences/filters | As a user who is indecisive, I want a “Wish Me Luck” roulette option, so that I receive a random suggestion of activities based on my filters. | User spins the roulette; the system randomly selects and displays an activity that matches the user’s filters. | 
|8| Notifications of activities | User’s has notification permissions are granted, and the app is synchronized with the university official calendars. | As a user, I want to receive suggestions and notifications of events that align with my schedule and interests, so that I don’t miss relevant activities. | User opts in for notifications; the system sends event suggestions and notifications according to the user’s calendar and preferences. |
|9| Save Favorites | User is logged in and viewing an activity.| As a user, I want to save activities as favorites, so that I can easily access them later. | User taps the “Favorite” button on an activity; the system adds the activity to the user’s favorites list and confirms the action visually |
|10| Login | User has a registered account and the app is installed. | As a user, I want to log in to the app, so that I can access my personal account, preferences, and saved activities. | User enters their username/email and password, the system verifies credentials and grants access if they are correct or shows an error message if they are invalid. |
|11|Registration | User has the app installed and internet access is available. | As a new user, I want to register an account, so that I can access the app, save my preferences, and participate in activities. | User fills in the registration form and submits it, the system validates the input, creates the account if valid, and sends a confirmation via email|
|12| | | | |

# <a id="9"></a> 9. QS (Quality Scenarios)
|id |Scenario name | Quality attributes | App status and context | Changes in the context | System reaction |
|----|---------|-------------|----------|----------|----------|
|1|Protect personal information| Security, privacy | A user adds their personal information, schedule, preferences and favorites| A user adds personal information such as University schedule or contact information. | Data is encrypted at saved and not shared with third parties without consent.|
|2| Secure login | Security | User logs in with credentials. |Credentials are incorrect or system detects suspicious activity. |  The system rejects the login, but displays an alert about incorrect credentials. The system allows the user to log in again, but sends a notification of possible suspicious activity to their contact information. |
|3| Losing Internet Connection during an event consultation | Resilience, Eventual connectivity | The user is viewing the event list and clicks on the more details button.| The user loses internet connection while viewing event details. | The app displays an alert about the loss of internet connection and suggests trying again when the connection is restored.|
|4| Scalable during peak Backend Usage | Scalability, Performance |  Many students use app simultaneously (e.g., during big  or popular event) | The backend receives a large number of requests, increasing the response time. | System scales backend resources automatically to maintain responsiveness. |
|5| Device's battery is drained while user is leaving a review | Resilience, data integrity | A review is being left on the app, thus the review panel is active and then it shuts down | The phone where the review was being left runs out of battery, turning the device off | To secure data, a background copy of the current app state is created periodically to avoid data losses (small changes, whenever possible, stored on-device) |
|6| User is unsure of what they want to do today | Usability, predictability | The app is currently running as expected and on its home screen | After logging in, the user finds themselves unable to decide on what to do, searching the app and starting to get fed up | The app needs to check for elapsed time, the amount of activity detailed seen and time spent scrolling and act when appropriate to suggest an activity based on preferences, previously collected data and more to avoid boredom |
|7| The window where the application is being shown was expanded by the user | Performance, resilience, responsiveness | The application was put on a small screen due to being used for multitasking in the current device (like in iPad OS) | The window was expanded because the user no longer needed the other app that was open | The application must respond correctly to being resized and adapt perfectly to its new format |
|8| App opens up and needs to load its data | Performance, availability | The application was not launched as of that moment of the day and its data is not currently in the devices RAM | The user decides to open up the app to check available activities around them | The app must load as fast as is possible to avoid "rage-quitting" the app for not loading as fast as expected (this clearly depends on the device, but optimizing it to work as fast as possible on the current device is necessary) |
|9|  |  |  |  |  |
|10|  |  |  |  |  |
|11|  |  |  |  |  |
|12|  |  |  |  |  |


