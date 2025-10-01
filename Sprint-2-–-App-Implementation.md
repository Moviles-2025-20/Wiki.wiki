# <a id="0"></a> **Sprint 2 – App Implementation**
## Index
[Sprint 2 - Home](#0)
+ [1. Business questions (BQs)](#1)
+ [2. Analytics pipeline (AP)](#2)
+ [3. Architectural design (AD)](#3)
  - [Architecture design](#31)
  - [Design patterns](#32)
+ [4.  List of implemented features (IF)](#4)

## <a id="2"></a> 2.  Analytics Pipeline 

The analytics pipeline is designed to clearly define each stage that contributes to the visualization of key business questions. To achieve this, the pipeline is structured into the following six distinct steps: 

 

### 1. Data Source  

This stage of the pipeline is related to the sources where the data comes from. Having two principal sources: 

* **Users Data:** Data collected from the user interactions and profiles. 

* **Listings Data:** Data on items or listings when they're uploaded. 

 

### 2. Data Ingestion  

This stage is in charge of receiving all the data from the sources.  

 

### 3. Data integration  

Once the data is ingested, it is formatted and organized to a JSON according to the structure of Firebase, that is the platform that manages the data storage. This formatting allows the data to be used by the Firebase services. 

### 4. Data Storage 

The pipeline utilizes two core Firebase services for data storage: 

* **Cloud Firestore (NoSQL):** This database stores users and listings data in a NoSQL structure. 

* **Cloud Storage Firebase:** Specifically buckets. This service is used for storing larger objects like images of the products that are associated with the data. 

### 5. Data Computation  

This phase of the pipeline is where the specific queries are made using the Firebase REST API. These queries use the data from Cloud Firestore and extract the most relevant things, based on the business questions and the analytical requirements. This stage involves extracting, filtering, and aggregating data to derive insights and prepare it for presentation. 


### 6. Data Visualization  

The final layer of the pipeline is for visualization of the data, this is made with <span style="color:red">Falta</span>.

### Business Questions (BQ) Visualization in Analytics Pipeline
![Analytics Pipeline](https://github.com/user-attachments/assets/c7ede209-e40b-471d-b33c-2bc8813d11a0)

<span style="color:red">Falta Business Questions</span>.

## <a id="3"></a> 3.  Architectural design (AD)

### <a id="31"></a> 3.1  Architectural design

### <a id="32"></a> 3.2  Design patterns

#### 3.3  Design patterns on Swift

#### 3.4  Design patterns on Flutter

##### 3.4.1  Class Diagram: Singleton pattern

##### 3.4.2  Class Diagram: Observer pattern

##### 3.4.3  Class Diagram: Factory pattern
![Factory pattern on swift](https://github.com/user-attachments/assets/874da899-3d32-4c1b-bcec-b3a29a0b1d7c)

The previous diagram represents the implementation of the factory pattern in the Flutter application for handling Firebase Authentication. In this case, the Factory pattern is used to encapsulate the creation of different authentication providers such as Google, GitHub, and another form. This pattern allows to centralize the entry point of the authentication process, keeping the code decoupled from the specific authentication implementations. Additionally, it makes the service easier to extend, which means that if you need to add another type of authentication you only update the factory, not the entire application logic.  

In practice, this provides a consistent and maintainable approach to managing multiple authentication flows within Firebase, while keeping the rest of the app independent of provider-specific details. 

## <a id="4"></a> 4.  List of implemented features (IF)

| id | Feature   | View            | Description | Implement per platform |
|----|-----------|-----------------|-------------|------------------------|
|1| User authentication|||External|
|2| Interest-based Personalization |||  type 2 question <br> -  smart features |
|3| Event Listing ||| External |
|4|||||
|5|||||
|6|||||