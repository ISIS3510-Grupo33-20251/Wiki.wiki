# Sprint 2 - App Implementation

## Overview  
The **Sprint 2** deliverable focuses on implementing key functionalities, business questions, and the architecture of our solution. This wiki page contains all required deliverables for Sprint 2.

### **Deadline:** **March 15th**  
**Deliverable:** Sprint 2 Wiki + Viva Voce  
**Total Points:** **95 individual points + 40 process individual points + Team co-evaluation multiplier + 46 ethics points**  

---

## **Deliverable Breakdown**  
Kotlin app: https://github.com/ISIS3510-Grupo33-20251/group33_kotlin

Dart app: https://github.com/ISIS3510-Grupo33-20251/group33_dart

### **1. Business Questions (BQ) [0 Points]**
We list all **business questions** (BQ) that will be implemented in this sprint, specifying their **type** and providing a rationale if necessary.

### 1. Which is the code feature where the app crashes frequently?
**Type: 1 (System Performance and Debugging)**  
This question helps identify which feature in the app is most prone to crashes, allowing developers to prioritize bug fixes and improve stability. In an academic planning app, ensuring that critical features like task management, note-taking, or flashcards run smoothly is essential to keep users engaged and prevent frustration.

### 2. How often do users update their schedules (daily, weekly, monthly)?
**Type: 3 (Feature Optimization and Product Improvement)**  
This question helps determine whether the scheduling feature is effective or needs improvement. If users rarely update their schedules, it may indicate usability issues, lack of relevance, or missing integrations with their workflow. If updates are infrequent, the app may need better UX design, AI-based scheduling suggestions, or external calendar integration to increase engagement. Treating this as Type 3 allows the team to refine the feature and ensure it provides real value to students.

### 3. Which functionalities are being used the least in the app?
**Type: 3 (Feature Optimization and Product Improvement)**  
Low engagement with certain features may signal usability issues or lack of relevance. Identifying the least-used functionalities allows the team to redesign, improve, or remove them to optimize the app. For example, if students rarely use the friend location feature, it may require a clearer purpose, better integration, or even elimination to streamline the experience.

### 4. What is the most common time for students to study with the flashcard functionality?
**Type: 4 (Usage Patterns and Behavioral Insights)**  
Knowing when students typically use flashcards helps tailor engagement strategies. If most students study at night, the app can optimize notifications, suggest study sessions, or adjust performance settings during peak hours. This insight allows for personalized experiences that align with real user habits.

### 5. What functionality does the user spend the most time in the app?
**Type: 5 (Combination of User Behavior and Feature Optimization – Types 2 & 3)**  
Determining where users spend the most time helps prioritize enhancements and marketing efforts. If the majority of engagement happens within task management, the app can expand features such as AI-powered scheduling, progress tracking, or calendar integration. This question combines user behavior analysis (Type 2) with feature improvement strategies (Type 3) to drive meaningful upgrades and retention.

### 6. Which of my friends am I most likely to come across?
**Type: 2 (User Behavior and Interaction – Feature Visible in the UI)**  
This question is directly tied to a **feature shown in the app's user interface**, which displays a ranked list of friends ordered by proximity. The closer a friend is, the higher they appear on the list. This allows users to **take advantage of the information in real time** — for example, by deciding whether to meet up or study together. Since this question reflects user interaction with contextual information for personal decision-making, it is classified as Type 2.




📌 *If changes were made based on feedback, include a comment explaining them.*  
📌 *Mandatory for Viva Voce presentation.*

---

### **2. Analytics Pipeline (AP) [5 Points]**
We designed an **analytics stack/pipeline** that supports the implementation of business questions.

**Analytics Pipeline Diagram:**  

![Analytics pipeline (1)](https://github.com/user-attachments/assets/371f4a1a-7881-44ba-943d-bc0b16e015e1)


Link: https://lucid.app/lucidchart/ad8e70c5-eda7-4375-b137-3f864972eba5/edit?viewport_loc=-399%2C-320%2C4047%2C1910%2Cqvq3TUr-5Ipm&invitationId=inv_362fed56-5389-4457-be36-b972214d5697

📌 *Ensure the pipeline follows the course guidelines and analytics best practices.*

---

### **3. Architectural Design (AD) [15 Points]**
We provide a **complete architectural design**, including necessary **diagrams, design patterns, and tactics**.

#### Architecture Diagram

![universe_architecture drawio](https://github.com/user-attachments/assets/e43caa3f-2479-4af3-a0e8-4e4d76ed3952)

The app follows a combination of Clean Architecture and MVVM (Model-View-ViewModel) patterns. The project is organized into three distinct layers: Presentation, Domain, and Data. The Presentation layer follows MVVM principles with Compose UI screens (View) and ViewModels that manage UI state and handle user interactions while staying independent from business logic. The Domain layer represents the core business logic with use cases, domain models, and repository interfaces, remaining independent of any external frameworks. The Data layer handles implementation details, including repository implementations, DTOs, connection with the Fast API backend through HTTP requests and integration with external services like Google Maps API for the location tracking feature and Gemini for the flashcards feature.

This architecture brings several benefits to the application. Clean Architecture establishes clear separation of concerns and a unidirectional dependency flow, making the app more maintainable. Also, MVVM in the presentation layer provides a clear pattern for UI state management and testability. Together, these patterns create a structure where UI concerns are separated from business logic, and business logic is separated from implementation details. This architecture promotes testability by allowing each component to be tested in isolation and facilitates modifying both the UI without caring about the logic and its implementation and switching databases, or updating external APIs—as changes in one layer without affecting the entire application.

### Design Patterns
#### Repository Pattern
![image](https://github.com/user-attachments/assets/6169af55-556d-4562-89e1-45809344a998)

The repository pattern can be seen in the repository classes in the domain layer and their implementations in the data layer. This allows the rest of the app to interact with the data sources through the repositories without exposing the implementation details, which separates concerns and facilitates testing and maintainability.

#### Observer pattern
An example of how the pattern can be seen are the Kotlin Flow and StateFlow in ViewModels for the Kotlin app like AuthViewModel and FriendsViewModel, where UI states are exposed as observable streams. For example, _authState is a private MutableStateFlow that the ViewModel updates, while components observe the public immutable authState to react to changes. This pattern separates the data producers (ViewModels) from consumers (UI components), allowing for a reactive UI that automatically updates when data changes.

#### Command Pattern
![image](https://github.com/user-attachments/assets/9e4c8d82-5eb7-4975-ad45-2ea2a092d852)

All the use cases in the app work as command patterns, the use cases encapsulate the requests that are sent to the backend. This separates the classes that invoke operations from the ones that execute them and make code more flexible and easier to extend.

#### Adapter Pattern
![image](https://github.com/user-attachments/assets/c15cb2a3-58cf-4cd6-9f56-76230f5d27bc)

Adapter in the app facilitates the conversion between data transfer objects (DTOs) like UserDto and domain models like User, allowing each layer to work with data in its most appropriate format. This pattern can be seen in how repository implementations transform network responses into domain entities before passing them to the domain layer. This adaptation provides significant advantages: it maintains clean separation between layers, shields the domain layer from changes in API response structures, and enables independent evolution of both the domain model and external data formats.

#### State pattern
States in the app are implemented in ViewModels with sealed classes like AuthState, LoginState and RegisterState. This makes the code simpler and makes it easier to access to different functionalities based on the state of the app and organize the code related to the different states in different folders.

#### Singleton
![image](https://github.com/user-attachments/assets/529b4661-2500-4b64-b172-0b90cfc25dcc)

The Singleton design pattern is used through the annotation in the repository implementations to ensure that one single instance of them is created for the whole app, that single instance is accessed by the use cases when needed instead of creating a new one. This makes it necessary to initialize the class only once, the first time is used.

#### Factory Patter

<img width="531" alt="Screenshot 2025-03-21 at 17 20 04" src="https://github.com/user-attachments/assets/f07408e0-3dc8-4bb0-afcb-2094aa85407f" />

The Factory Pattern is used to create objects in a clean and reusable way, hiding the internal construction logic. In your the flutter app, Friend.fromJson is a factory method that transforms raw JSON data into a properly initialized Friend object, allowing for the object creation to be consistent across the app and improves maintainability.

#### Strategy Pattern 
The Strategy Pattern helps to decouple logic from specific implementations by delegating tasks to different strategy classes.
This promotes flexibility and scalability, making it easy to add new behaviors without modifying existing code. This is implemented in the use of a generative model that is injected as part of the configuration and encapsulates the specific algorithm, in this case how the content of the flashcards is generated. The rest of the code simply consumes the response, unaware of which specific model is behind the scenes, so it could be changed if the need arises. 


### Tactics
#### Performance
*Caching*: the app uses SharedPreferences for local caching of user authentication state and other data, reducing network calls and improving responsiveness.  
*Asynchronous Processing*: Coroutines and Flow are used throughout the application to perform network operations asynchronously, keeping the UI thread responsive

#### Modifiability
*Anticipation Changes*: The repository pattern and dependency interfaces allow for easy substitution of implementations without affecting other components.
*Generalization*: Abstract interfaces in the domain layer allow for multiple implementations in the data layer.

#### Availability
*Exception Handling*: Try-catch blocks are used in repository implementations to catch exceptions and transform them into domain-appropriate responses.

#### Security
*Authentication*: The app implements token-based authentication through the AuthRepository and checks for the token to make calls.

#### Testability
*Component Isolation*: Each layer can be tested independently due to the clean architecture approach.

#### Usability
*User Initiative*: The UI is designed to be intuitive and to respond to user actions through event handlers in Compose UI.
*System Initiative*: The app proactively requests location permissions and updates when needed.

📌 *Each diagram must include a clear rationale. A diagram without justification will not be considered valid.*

---

### **4. Implemented Features (IF) [0 Points]**
We list all **implemented features** in this sprint.

| Feature | Description |
|---------|-------------|
| Authentication | This feature allows the app to verify the identity of a user. |
| Flashcards | This is a feature that allows the user to create flashcards from some class notes using AI. This is the implemented smart feature|
| Friends Nearby | When finding the users friends, the app checks the location of the phone through the GPS sensor and finds the distance to their friends. Then this information is used to order the friends from closest to furthest. This feature is context aware, uses a sensor and answers a type 2 question. |
|Note Management| This feature allows the user to create, modify, filter and delete notes for their clases, this notes are used for the flashcard functionality |

📌 *Mandatory for Viva Voce presentation.*

---

### **5. Viva Voce - Analytics Pipeline & Business Questions [10 Points]**
Each team member will justify and explain **one business question** and its implementation.

📌 *Each member must implement at least one BQ.*

---

### **6. Viva Voce - Architecture & Design Patterns [15 Points]**
Each team member must implement **one architectural or design pattern** and justify the design choices.

📌 *Each member must implement at least one design pattern.*

---

### **7. Viva Voce - UI/UX & Views [15 Points]**
Each team member must implement **one UI/UX view per platform** following the approved designs.

| Team Member | Implemented View |
|-------------|-----------------|
| Member 1    | [View 1] |
| Member 2    | [View 2] |

📌 *Each member must implement at least one view.*

---

### **8. Viva Voce - Functional Features [35 Points]**
We present and justify **all implemented features** per platform, including:

- ✅ **1 feature using at least one phone sensor**
- ✅ **1 feature answering a Type 2 question**
- ✅ **1 context-aware feature**
- ✅ **1 smart feature**
- ✅ **1 authentication feature**
- ✅ **1 feature using external services (excluding authentication)**

📌 *Subgroups of 2 may choose between implementing "sensor" or "context-aware" functionality.*  
📌 *Each member must be able to explain any of these functionalities.*

---

## **Final Notes**
📌 **Important Guidelines:**  
✅ Submit the GitHub Wiki link **before the deadline**.  
❌ No Google Docs, PDFs, or similar formats will be accepted.  
🕒 Edits after the deadline (checked via GitHub) will result in a grade of **0**.  

For any questions, **contact the TAs or professors during office hours**.

## **Ethics component (46 Points)**

The video commenting on the ethical implications for this sprint can be found here: [Video](https://youtu.be/8J8hCiGFa_E)
