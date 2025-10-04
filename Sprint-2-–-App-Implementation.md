- [<a id="0"></a> **Sprint 2 – App Implementation**](#-a-id--0----a----sprint-2---app-implementation--)
  * [Index](#index)
- [<a id="0"></a> **Sprint 2 – App Implementation**](#-a-id--0----a----sprint-2---app-implementation---1)
  * [Index](#index-1)
  * [<a id="1"></a> 1. Business questions (BQs)](#-a-id--1----a--1-business-questions--bqs-)
  * [<a id="2"></a> 2.  Analytics Pipeline](#-a-id--2----a--2--analytics-pipeline)
    + [<a id="21"></a> 2.1. Data Source](#-a-id--21----a--21-data-source)
    + [<a id="22"></a> 2.2. Data Ingestion](#-a-id--22----a--22-data-ingestion)
    + [<a id="23"></a> 2.3. Data Integration](#-a-id--23----a--23-data-integration)
    + [<a id="24"></a> 2.4. Data Storage](#-a-id--24----a--24-data-storage)
    + [<a id="25"></a> 2.5. Data Computation](#-a-id--25----a--25-data-computation)
    + [<a id="26"></a> 2.6. Data Visualization](#-a-id--26----a--26-data-visualization)
    + [<a id="27"></a> 2.7. Business Questions (BQ) Visualization in Analytics Pipeline](#-a-id--27----a--27-business-questions--bq--visualization-in-analytics-pipeline)
  * [<a id="3"></a> 3. Architectural design (AD)](#-a-id--3----a--3-architectural-design--ad-)
    + [<a id="31"></a> 3.1 Technology Stack Overview](#-a-id--31----a--31-technology-stack-overview)
    + [<a id="31"></a> 3.1 High-Level Architecture Diagram](#-a-id--31----a--31-high-level-architecture-diagram)
    + [<a id="32"></a> 3.2 UML Component Diagram](#-a-id--32----a--32-uml-component-diagram)
    + [<a id="33"></a> 3.3 Design patterns](#-a-id--33----a--33-design-patterns)
      - [<a id="331"></a> 3.3.1 Design patterns on Swift](#-a-id--331----a--331-design-patterns-on-swift)
        * [Class Diagram: Singleton pattern](#class-diagram--singleton-pattern)
        * [Class Diagram: Observer pattern](#class-diagram--observer-pattern)
        * [Class Diagram: Strategy pattern](#class-diagram--strategy-pattern)
      - [<a id="332"></a> 3.3.2 Design patterns on Flutter](#-a-id--332----a--332-design-patterns-on-flutter)
        * [Class Diagram: Singleton pattern](#class-diagram--singleton-pattern-1)
        * [Class Diagram: Observer pattern](#class-diagram--observer-pattern-1)
        * [Class Diagram: Factory pattern](#class-diagram--factory-pattern)
  * [<a id="4"></a> 4. List of implemented features (IF)](#-a-id--4----a--4-list-of-implemented-features--if-)
<!-- TOC end -->

<!-- TOC --><a name="sprint-2-app-implementation"></a>
# <a id="0"></a> **Sprint 2 – App Implementation**
<!-- TOC --><a name="index"></a>
## Index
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
  - [Architecture design](#31)
  - [Design patterns](#32)
    * [Design patterns on Swift](#321)
    * [Design patterns on Flutter](#322)
+ [4.  List of implemented features (IF)](#4)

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

The final layer of the pipeline is for visualization of the data, this is made in **Power BI**, where we will present our data finalized for delivery, including graphs, charts and other methods of showing data in a digestible manner to be better comprehended and managed for its proper usage.

### <a id="27"></a> 2.7. Business Questions (BQ) Visualization in Analytics Pipeline
The following diagram shows the analytics pipeline we've contemplated in its design for it to be better understood. It includes the steps we've discussed above and expands on its connections.
![Analytics Pipeline](https://github.com/user-attachments/assets/71bc1f49-9f23-42b3-b5e1-93bce0293dc4)


❌ **Faltan Business Questions**

## <a id="3"></a> 3. Architectural design (AD)
A complete architectural design of the system is provided using multiple diagrams, most of them following to the UML standard. The diagrams comprehensively display the architectural styles and patterns that were used, as well as the design patterns leveraged. Each diagram has an explanation that details the rationale behind the design choices.

The chosen diagrams are:

* Technology Stack Overview
* High-Level Architecture Diagram
* UML Component Diagram
* UML Class Diagrams (Swift)
* Widget/Component Diagrams (Flutter)

### <a id="31"></a> 3.1 Technology Stack Overview

### <a id="31"></a> 3.1 High-Level Architecture Diagram

### <a id="32"></a> 3.2 UML Component Diagram

### <a id="33"></a> 3.3 Design patterns

#### <a id="331"></a> 3.3.1 Design patterns on Swift

##### Class Diagram: Singleton pattern

##### Class Diagram: Observer pattern

##### Class Diagram: Strategy pattern

#### <a id="332"></a> 3.3.2 Design patterns on Flutter

##### Class Diagram: Singleton pattern

##### Class Diagram: Observer pattern

##### Class Diagram: Factory pattern
![Factory pattern on swift](https://github.com/user-attachments/assets/874da899-3d32-4c1b-bcec-b3a29a0b1d7c)

The previous diagram represents the implementation of the factory pattern in the Flutter application for handling Firebase Authentication. In this case, the Factory pattern is used to encapsulate the creation of different authentication providers such as Google, GitHub, and another form. This pattern allows to centralize the entry point of the authentication process, keeping the code decoupled from the specific authentication implementations. Additionally, it makes the service easier to extend, which means that if you need to add another type of authentication you only update the factory, not the entire application logic.  

In practice, this provides a consistent and maintainable approach to managing multiple authentication flows within Firebase, while keeping the rest of the app independent of provider-specific details. 

## <a id="4"></a> 4. List of implemented features (IF)

| id | Feature   | View            | Description | Implement per platform |
|----|-----------|-----------------|-------------|------------------------|
|1| User authentication|||e. User authentication f. Functionality that uses external services. |
|2| Interest-based Personalization |||  type 2 question <br> -  smart features |
|3| Event Listing ||| f. Functionality that uses external services. |
|4| Event Detail|||f. Functionality that uses external services.|
|5| Onboarding Questionare|||f. Functionality that uses external services. |
|6|||||