# Sprint 2 - App Implementation

## Overview  
The **Sprint 2** deliverable focuses on implementing key functionalities, business questions, and the architecture of our solution. This wiki page contains all required deliverables for Sprint 2.

### **Deadline:** **March 15th**  
**Deliverable:** Sprint 2 Wiki + Viva Voce  
**Total Points:** **95 individual points + 40 process individual points + Team co-evaluation multiplier + 46 ethics points**  

---

## **Deliverable Breakdown**  

### **1. Business Questions (BQ) [0 Points]**
We list all **business questions** (BQ) that will be implemented in this sprint, specifying their **type** and providing a rationale if necessary.

- **Type 1 Questions:**  
  - [BQ1]  
  - [BQ2]  
- **Type 2 Questions:**  
  - [BQ3]  
  - [BQ4]  
- **Type 3 Questions:**  
  - [BQ5]  
  - [BQ6]  
- **Type 4/5 Questions:**  
  - [BQ7]  

📌 *If changes were made based on feedback, include a comment explaining them.*  
📌 *Mandatory for Viva Voce presentation.*

---

### **2. Analytics Pipeline (AP) [5 Points]**
We designed an **analytics stack/pipeline** that supports the implementation of business questions.

**Analytics Pipeline Diagram:**  
![Analytics Pipeline](./Analytics_Pipeline.png)

📌 *Ensure the pipeline follows the course guidelines and analytics best practices.*

---

### **3. Architectural Design (AD) [15 Points]**
We provide a **complete architectural design**, including necessary **diagrams, design patterns, and tactics**.

#### Architecture Diagram
![universe_architecture drawio (1)](https://github.com/user-attachments/assets/5de6ae7d-91eb-42d4-aeb3-52a80f9d2b6a)

The app follows a combination of Clean Architecture and MVVM (Model-View-ViewModel) patterns. The project is organized into three distinct layers: Presentation, Domain, and Data. The Presentation layer follows MVVM principles with Compose UI screens (View) and ViewModels that manage UI state and handle user interactions while staying independent from business logic. The Domain layer represents the core business logic with use cases, domain models, and repository interfaces, remaining independent of any external frameworks. The Data layer handles implementation details, including repository implementations, DTOs, connection with the Fast API backend through HTTP requests and integration with external services like Google Maps API for the location tracking feature and Gemini for the flashcards feature.
This architecture brings several benefits to the application. Clean Architecture establishes clear separation of concerns and a unidirectional dependency flow, making the app more maintainable. Also, MVVM in the presentation layer provides a clear pattern for UI state management and testability. Together, these patterns create a structure where UI concerns are separated from business logic, and business logic is separated from implementation details. This architecture promotes testability by allowing each component to be tested in isolation and facilitates modifying both the UI without caring about the logic and its implementation and switching databases, or updating external APIs—as changes in one layer without affecting the entire application.

| Component | Description |
|-----------|-------------|
| Architecture Diagram | [Insert Image] |
| Design Patterns | [List patterns used] |
| Tactics | [List relevant tactics] |

📌 *Each diagram must include a clear rationale. A diagram without justification will not be considered valid.*

---

### **4. Implemented Features (IF) [0 Points]**
We list all **implemented features** in this sprint.

| Feature | Description |
|---------|-------------|
| Feature 1 | [Brief explanation] |
| Feature 2 | [Brief explanation] |
| Feature 3 | [Brief explanation] |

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
