- [Micro Sprint 4 Deliverable](#micro-sprint-4-deliverable)
   * [Index](#index)
   * [1. Description of the Problem and Solution](#1-description-of-the-problem-and-solution)
      + [The Problem](#the-problem)
      + [Proposed Solution](#proposed-solution)
   * [2. Analytics Persona Profile](#2-analytics-persona-profile)
   * [3. Problems Alternative Solution](#3-problems-alternative-solution)
      + [Problems–Alternatives–Solutions (PAS)](#problemsalternativessolutions-pas)
   * [4. Context Canvas](#4-context-canvas)
   * [5. Business Questions](#5-business-questions)
      + [Type 1](#type-1)
      + [Type 2](#type-2)
      + [Type 3](#type-3)
      + [Type 4](#type-4)
      + [Type *](#type-)
   * [6. VD Maps](#6-vd-maps)

## 1. Description of the Problem and Solution
### The Problem
Free periods are usually a good thing for students; whether it is used to have lunch, study or spend quality time with friends. However, we noticed that after a while of students repeating the exact same tasks, these become repetitive and usually not fulfilling. Thus, an activity-seeker or a database containing possible things you could do during free periods around campus. Essentially, somewhere plans and possibilities could be categorized and catalogued for the comfort of students in the search of the best thing to do during a free period for as long as it may be.

### Proposed Solution
We devised the idea of an application that acts as a database containing the best places, activities and events that occur around and in campus, utilizing personalized profiling to understand what the user would likely be interested in when looking for the ideal plan. We propose to develop a user-friendly app for iOS and Android aimed at students. We decided to make interactive features, like the search bar, the list of activities, detailed information for each addition to the database of activities and reviews of users who have already participated in these. Ideally, a map feature to locate and navigate towards the activity would also be implemented, and a scheduler to look for coinciding periods for your group of friends to participate in an event of your choosing. Thus, we proposed the application that could potentially solve these issues thoroughly by proposing and recommending these activities on the daily and being accessible and intuitive in its usage. 

## 2. Analytics Persona Profile

To understand the needs of a user interested in the data collected via the app (including user behaviors, preferences, profiles, and general events data) we designed the persona profile of an analytics-leaning user. Carlos Iriarte is a data analyst for the DECA department at Los Andes. It is as follows:

![AnalyticsPersonaProfile](https://github.com/user-attachments/assets/ba6b73ff-4c68-448f-b75f-c4380078bd53)

## 3. Problems Alternative Solution

To better understand the solution and contextualize our surrounding information of interest, we summarized the problems, alternatives and our proposed solutions for each point in the following artifact (the PAS list).

### Problems–Alternatives–Solutions (PAS)

| No.  | Problem | Alternative | Solution |
|----|---------|-------------|----------|
| 1  | The user cannot find affordable activities to do during their free period. | They’ll usually partake in a low-cost activity or none at all (library, spending time with friends, etc). | A filtering option to obtain the activities that are just in the right range of pricing the user decides on. |
| 2  | The user feels he is missing opportunities to make friends and memories because he doesn’t know how to use his free time effectively. | They usually rely only on chance invitations or hope to bump into classmates. | Create guided recommendations or peer-to-peer groups that suggest activities based on his interests. |
| 3  | The user wants to join as many activities as possible but usually finds out too late or after spots are filled. | They usually check social media, email, or just walk around the school, but they don’t see all the activities. | Offer a notification system or personalized event calendar that alerts him in advance and helps him plan his breaks around activities. |
| 4  | The user usually notices too much scattered info, but it is usually outdated. | Try to check for information to see if there is another similar activity being done but it is difficult to find information. | The possibility to search for similar activities, based on an activity that already happened. Having the activities divided into categories, with detailed descriptions (duration, requirements, organizer info). |
| 5  | The user feels overwhelmed by too many activity options and doesn’t know where to start. | He might randomly pick an activity or avoid choosing altogether. | Provide a “Top Picks” or “Recommended for You” section based on interests and past participation. |
| 6  | The user has difficulty finding activities that are close to their location. | He might attend something farther away or skip activities altogether. | Add a location-based filter showing only nearby events and the estimated time to reach them with a campus map view. |
| 7  | Students often don’t know what’s available during short free periods. | They scroll through their phones or waste time until the next class. | Add a time filter that shows only activities happening within their available free time and duration. |
| 8  | Exchange students and newcomers struggle to explore campus activities. | They ask classmates for help or avoid going because they don’t know where things are. | Provide an interactive discovery map with guided “welcome challenges” to encourage them to explore spaces and activities. |
| 9  | Shy or introverted students hesitate to join activities alone. | They wait for friends’ invitations or skip activities altogether. | Include a “find a buddy” feature that connects students with others interested in the same event. |
| 10 | Students regret missing cultural or recreational events that could enrich their university life. | They focus only on academics or stick to routines. | Add weekly challenges that motivate them to try at least one new event or spot on campus. |
| 11 | Students don’t know if an event is worth attending because there are no references or reviews. | They avoid going to prevent wasting time. | Add a peer review and rating system for events, including comments, photos, and rankings. |
| 12 | Indecisive students waste too much time deciding what to do with their free periods. | They overthink until time runs out and end up doing nothing. | Add an “Activity Roulette” (Wish Me Luck) feature that randomly suggests an event based on their filters. |

## 4. Context Canvas
To better show the environment and structure of our proposed solution, we designed a Context Canvas for the selected problem. The image is high-resolution and can be zoomed in. To take a better look at the image, left-click on it and select “Open image in new tab.”

![contextCanvas](https://github.com/user-attachments/assets/7e796d97-1047-42b7-b7d2-1221354f4dbf)

The Context Canvas highlights the problem of students’ free time often being spent on repetitive activities and proposes a platform that helps them easily discover diverse and engaging events on campus. It outlines the app’s core features, technical requirements, constraints, and backend services. For instance, we included a comment and photo section, which requires access to the phone’s camera and gallery so that students can share authentic reviews and experiences of activities, adding a more personal and trustworthy layer to the app.

Another key element is the integration of Firebase, which not only handles authentication and event storage but also provides analytics and push notifications. These are essential for offering personalized suggestions, sending reminders, and enabling administrators to understand usage trends to improve future features. Finally, practical constraints such as GPS, connectivity, and minimum RAM ensure that the app runs efficiently and remains accessible while delivering secure and relevant recommendations tailored to students’ needs.

## 5. Business Questions

To ensure the app’s future, we formulated a set of business questions that guide both technical improvements and strategic decisions. These questions are categorized into five types, covering operational reliability, user engagement, feature effectiveness, event evaluation, and third-party relations. By addressing them, the development team can align the app’s functionality with student needs while also considering business sustainability.

### Type 1
* **Which are the main exceptions that cause the app to crash per date?**
> **Reason:** It identifies recurring crash errors using internal exception logs to support backend debugging and app stability improvements.


### Type 2
* **How many days have passed since the user last interacted with the "Wish Me Luck" roulette feature?**
> **Reason:** Knowing how long it has been since the user used this feature allows the app to suggest it again at the right time, improving engagement through reminders or notifications tailored to their usage behavior.

* **Which filters (e.g., mood, location, duration) does the user most frequently apply when browsing for campus activities?**
> **Reason:** Understanding the user's preferred filters helps personalize the search experience by pre-selecting or highlighting relevant options, making the app faster and more intuitive for daily use.

* **How many activities from the weekly challenge has the user completed in the last 30 days?**
> **Reason:** This information allows the app to motivate the user with progress tracking, reminders, or small rewards, encouraging consistent participation.

* **Does the user usually prefer indoor or outdoor activities?**
> **Reason:** Understanding this preference helps the app filter or prioritize event suggestions that match the user’s comfort or lifestyle.


### Type 3
* **What percentage of users use the “Activity Roulette” feature compared to browsing the activity list manually?**
> **Reason:** It evaluates how a feature is being used. If adoption is low, the team may consider improving or removing it.

* **What is the average time spent on the map view versus the list view for discovering events?**
> **Reason:** This helps assess which UI modality is more effective. It’s Type 3 because it supports decisions about enhancing or replacing features based on usage.

* **Which smart features (roulette, reviews, personality quiz) have the lowest interaction rate per user segment?**
> **Reason:** Identifies underused functionality across personas (e.g., shy students, exchange students). Can lead to UI/UX changes or features changes.


### Type 4

* **Which are the best and worst rated activities in a month and what are the reasons of this?**
> **Reason:** This provides organizers with detailed feedback on what users enjoy or dislike. They can use this information to improve event quality and design future activities that better align with student preferences.


### Type * (Type 5)

* **Which are the most common activity types preferred among the users in the past month?**
> **Reason:** Helps personalize user recommendations based on popular preferences (Type 2), while also offering valuable insights to third parties (e.g., organizers or sponsors) about trending activity types to guide future event planning (Type 4).

## 6. VD Maps
Based on the defined business questions, we created a Visualization Data Map (VD Map) that illustrates how each question connects to the data sources and visualizations required to answer them. The data in this VD Map can be fully obtained from the designed solution through the app’s internal databases (Users, Events, and User Interaction & Performance DBs). This ensures that every insight is grounded in the actual usage and behavior captured within the application.

The solution relies on three main databases: Users DB, Events DB, and User Interaction & Performance DB. Each one plays a critical role in answering the business questions and enabling the app to provide both reliable performance and personalized user experiences.

* Users DB: Stores demographic information (e.g., age, program, etc.) as well as personality traits, past preferences, and behavior patterns. This database contains more static or semi-static profile information that does not change frequently, such as declared preferences or inferred habits. This data is key to tailoring recommendations, suggesting relevant activities, and displaying features like “recently used filters” or “preferred activity types.” It provides the backbone for personalization at the individual and segment level.

* Events DB: Contains detailed information about every event, such as type, description, location, schedule, organizer, etc.. This database ensures that all recommendations, comparisons, and rankings are grounded in up-to-date activity information. It also allows the system to categorize events (e.g., indoor vs. outdoor, workshops vs. sports) for both user exploration and strategic analysis.

* User Interaction & Performance DB: Records how users interact with the app (clicks, applied filters, time spent in features) and includes performance data such as crash logs and exceptions. Unlike the Users DB, this database manages dynamic and frequently changing information based on user actions, such as every click, search, or interaction with a feature. This dual purpose makes it vital: it supports both user experience analysis (e.g., feature usage) and technical stability (e.g., identifying and fixing crashes).

**Note:** In the VD Map, these databases appear more than once. To avoid tangled or overlapping lines, we represented repeated placements of the same database using dotted outlines. These dotted instances are not new data sources; they are visual duplicates placed strategically to improve readability while still pointing back to the same three core databases.


![VDMap](https://github.com/user-attachments/assets/8b180235-96c8-4a17-856e-2476e1d5fff2)

Some clarifications for the map decision:

* Best and worst rated activities: Here the Events DB gives context (what the activity is and who organizes it), while the Interaction & Performance DB provides the “voice of the users” through ratings and reviews. Linking both allows not just identifying which activities score higher or lower, but also understanding the underlying reasons behind those perceptions.

* Most common activity types: All three databases are needed because each plays a unique role: events define what the activities are, users add segmentation details like demographics and preferences, and interactions show real engagement. Without this combination, we’d only know what activities exist or who the users are, but not how different groups actually behave.

* Weekly Challenge Completion: This question relates to the User Database because the number of completed weekly challenge activities can be stored as part of the user’s progress or achievement history. Although this information originates from interactions, it becomes a static attribute when aggregated and saved, serving as a key metric for the user’s engagement profile over time. This helps personalize recommendations and track overall participation.

* Recency of Roulette Interaction: The time since the last interaction with the “Wish Me Luck” roulette feature can be stored as a user-specific attribute within the User Database. Rather than constantly querying interaction logs, the application can maintain this as an updated profile value, reflecting the user’s recency of engagement with gamified elements. This supports tailored notifications or reminders, making it part of the user’s state rather than a raw interaction record.

* Indoor vs. Outdoor Preference: This relates to the User Database because the user’s general preference (indoor vs. outdoor) can be inferred once and stored as a persistent attribute in their profile. While it is derived from previous interactions, it becomes a stable characteristic that informs future recommendations without recalculating patterns every time. In essence, it becomes part of the user’s static or semi-static preferences.

* Most Frequently Applied Filters: The most commonly used filters can be saved as a user preference profile, making it a semi-static attribute within the User Database. Rather than recalculating every session, the system can store these preferences to streamline future searches and improve personalization. This turns dynamic interaction behavior into structured user data that enhances the experience consistently.