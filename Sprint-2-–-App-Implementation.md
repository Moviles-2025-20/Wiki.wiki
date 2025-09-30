# <a id="0"></a> **Sprint 2 – App Implementation**
## Index
[Sprint 2 - Home](#0)
+ [1. Business questions (BQs)](#1)
+ [2. Analytics pipeline (AP)](#2)
+ [3. Architectural design (AD)](#3)
  - [Architecture design](#31)
  - [Design patterns](#32)
+ [4.  List of implemented features (IF)](#4)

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