# Sprint 3 - App Implementation and Definition

## Overview  
The **Sprint 3** deliverable focuses on building upon the functionalities and business questions from Sprint 2. This includes new strategies for **concurrency, local storage, caching, and eventual connectivity**, all documented in the GitHub Wiki and demonstrated in the oral exam.

Kotlin app: https://github.com/ISIS3510-Grupo33-20251/group33_kotlin

Dart app: https://github.com/ISIS3510-Grupo33-20251/group33_dart

### **Deadline:** April 25th, 2025  
**Deliverable:** Sprint 3 Wiki + Oral exam  
**Total Points:** 125 individual points (deliverable + Viva Voce)  

---

## **Deliverable Breakdown**  

### **1. Sprint 2 Features Completion (Mandatory)**
If not completed yet, finish all Sprint 2 features. If feedback was given during the oral exam, those improvements must be implemented.

For Sprint 3, the features that are implemented in the app are:

| Feature | Description |
|---------|-------------|
| Authentication | This feature allows the app to verify the identity of a user. |
| Flashcards | This is a feature that allows the user to create flashcards from some class notes using AI. This is the implemented smart feature|
| Friends Nearby | When finding the users friends, the app checks the location of the phone through the GPS sensor and finds the distance to their friends. Then this information is used to order the friends from closest to furthest. This feature is context aware, uses a sensor and answers a type 2 question. |
| Add Friends | This feature allows the user to send friend requests and accept or deny friend requests they get. |
|Schedule| This feature allows you to create meetings enven recurring ones. |
|Note Management| This feature allows the user to create, modify, filter and delete notes for their clases, this notes are used for the flashcard functionality |


---

### **2. Eventual Connectivity Strategy [15 Points]**
Describe the **eventual connectivity** scenarios your app manages. Include:

- The scenarios identified
- The selected strategy and rationale
- Evidence of how the app behaves in offline/unstable scenarios


Notes:

The scenarios identified:
- No internet connection on app launch
- Unstable or intermittent connectivity during usage
- Loss of connection after performing offline actions (create/update/delete notes)
- App closed before internet is restored


The selected strategy and rationale
Strategy: Internet fallback to persistent local storage with offline queueing.

- When the app launches, it attempts to fetch notes from the server.
- If no internet connection is available or an error occurs, it gracefully loads data from local storage.
- All user actions (create/update/delete notes) are stored in a persistent queue if the app is offline.
- Once the device regains internet connectivity, the queued actions are automatically sent to the server in order.
- The queue persists across sessions, ensuring that even if the app is closed before connectivity is restored, changes are not lost.

This strategy ensures a seamless user experience and data consistency, even in offline or unreliable network conditions. It also improves reliability by guaranteeing that user actions are eventually synchronized without requiring constant connectivity.


[Evidence of how the app behaves in offline/unstable scenarios](https://youtube.com/shorts/KRiMYjEdWho?si=2sq-t5pn508nQKZu)

Flashcards:

The scenarios identified:

- No internet connection at the time of flashcard request
- Slow or unstable network response while fetching flashcards

The selected strategy and rationale:
Strategy: Online-first flashcard generation with cached fallback.

- When the user initiates a flashcard generation, the app first attempts to fetch the content from the remote server (online).
- If the server is unreachable or there is no internet connection, it falls back to cached flashcards previously stored on the device.
- Flashcards from previous sessions are stored locally (Caché) to ensure that offline access remains useful.

This approach ensures that users receive the most up-to-date content when online, while maintaining functional continuity offline. It also improves performance in low-connectivity areas and enhances user trust by always returning a result.

[Evidence of how the app behaves in offline/unstable scenarios](https://youtube.com/shorts/bvSiSwJY1uQ?si=NfhmtHXr4IYuDgKq)

Authentication:
The scenario identified:

- No internet connection at the time of the login or register

Strategy: The authentication system implements offline handling by preventing login and registration attempts when the device is offline. The app monitors network status through a NetworkConnectivityObserver and displays appropriate error messages when users attempt authentication actions without connectivity. When connectivity is restored, users can retry their authentication requests, with the system ensuring no sensitive operations occur until a stable connection is established. This prevents potential data inconsistencies and security issues that could arise from attempting authentication operations in offline mode. This is the error message the users will see:
![image](https://github.com/user-attachments/assets/7d9e3f55-8a6b-4b7b-8dfc-7a5cb5925009)

Meetings and friends:
The scenario identified:

- No internet connection at the time of adding a meetings
- Unstable or slow internet at the moment of seeing the schedule
- No internet when opening the app to check the schedule
- No internet at the moment of adding a friend

Strategy: The app implements robust offline support for both meetings and friends features. For meetings, the system uses Room database caching to store meeting data locally, allowing users to view their schedules even when offline. When connectivity is lost, the app automatically switches to displaying cached data while showing an indicator that the information may not be up-to-date. Upon reconnection, the system refreshes data from the server in the background. Similarly, the friends feature caches friend lists and locations in Room database, enabling users to view friend information offline. When online, friend requests and location updates are processed normally, but when offline, these operations are prevented with appropriate user feedback (as it can be seen in the following image), ensuring data integrity across sessions.

Kotlin: 

![image](https://github.com/user-attachments/assets/1c8b57a8-a8a3-45c3-8b2c-170868cfcb87)
Dart: 

<img width="338" alt="Captura de pantalla 2025-04-26 a la(s) 1 37 20 a m" src="https://github.com/user-attachments/assets/d86aee7c-aacb-4d95-8710-a35b0265475c" />

Aditionally, when a person wants to look at their friends location but has no internet, the system gets the last known location from the cache to calculate the distance, and shows the friends sorted from closest to furthest. 

Authentication

Eventual connectivity is managed during authentication as follows: if a user attempts to log in or register without an internet connection, a warning message will appear indicating that there is no internet connection. As shown below:
<img src="https://github.com/user-attachments/assets/3771def0-1455-43f2-8050-94aaf06f1fe2" width="300">




📌 *This section is evaluated in the Wiki.*

---

### **3. Business Questions (BQ) [10 Points]**
Each team member must implement **1 different business question**. These questions must be new (not used in Sprint 2) and ideally come from the Sprint 1 definition.

Implemented BQ: 

What percentage of my total notes does each subject represent? 

Which friends are closest to me based on my last known location?

What are the most popular flashcard decks among users?

What is the most common time for students to schedule study sessions?

When was the last time the calendar successfully synchronized with the server?"



📌 *Evaluated during the Viva Voce.*

---

### **4. Multi-threading/Concurrency Strategy [20 Points]**
Each mobile app must include **at least one** multi-threading or concurrency strategy.

- If not required by Sprint 2 features, implement a new functionality to demonstrate it.

Isolates.

To efficiently manage background tasks and maintain app responsiveness, the app employs Dart isolates for concurrent operations, particularly for verifying internet connectivity without blocking the main UI thread. The ActionQueueManager uses a singleton pattern to handle a persistent action queue that stores create, update, and delete operations on notes. When initialized, it launches a periodic internet check using a separate isolate (checkConnectionInIsolate) to monitor connectivity status. If a connection is available, it triggers the queue processor, which sequentially executes queued actions. This asynchronous design ensures that network checks and queued operations run independently of the main app flow, improving performance and reliability—especially in unstable or offline environments. The use of isolates for concurrency, combined with timers and persistent local storage, allows the app to remain reactive and synchronized even across app sessions or device restarts.

![image](https://github.com/user-attachments/assets/9f5c05cd-a1ed-4eae-ab9d-198512f41bc1)

Future/async:
Future and async are used to manage asynchronous execution, allowing the app to perform non-blocking operations such as reading from local storage, checking connectivity, and communicating with the server. These constructs act like lightweight threads, enabling tasks like loadActionQueue(), saveActionQueue(), and API calls to run in the background without freezing the UI. For instance, methods like addAction, _processQueue, and _checkConnection are marked as async to await long-running operations, ensuring smooth sequencing and efficient resource use. This approach avoids explicit thread management while still achieving concurrency through Dart’s event loop and task scheduling system.
![image](https://github.com/user-attachments/assets/c33245d2-ce11-48b0-b222-c6928b2a6b1e)


📌 *Evaluated during the Viva Voce.*

---

### **5. Local Storage Strategy [20 Points]**
Each app must implement **at least one** strategy for local storage.

- If not relevant to Sprint 2 features, include a new functionality.

The app uses Hive as its main local storage strategy to persist structured data efficiently. Hive is a lightweight, high-performance NoSQL database built in pure Dart, allowing the app to store and retrieve user notes, cached friends, and action queues without requiring internet access. By leveraging Hive, the app ensures offline availability of critical user information, maintaining seamless functionality even during connectivity losses. Hive's speed and simplicity enable quick read/write operations, supporting a responsive user experience both online and offline.
For example, friends are loaded into the local storage so that when the device has no internet, the user might still see their friends and how far they are. 

<img width="574" alt="Captura de pantalla 2025-04-26 a la(s) 1 51 26 a m" src="https://github.com/user-attachments/assets/fa252227-88ed-4d80-90c6-16a430e586e0" />


📌 *Evaluated during the Viva Voce.*


---

### **6. Eventual Connectivity in All Features [20 Points]**
All app features must include their **own eventual connectivity strategy**.

- If not applicable to previous features, add new functionality to demonstrate this.

📌 *Evaluated during the Viva Voce.*

---

### **7. Caching Strategy [20 Points]**
Each app must implement **at least one** caching strategy.

- Add a new functionality if Sprint 2 features do not require caching.

📌 *Evaluated during the Viva Voce.*

The app implements a file-based caching strategy using the flutter_cache_manager package to temporarily store frequently accessed data such as the user's last known location and flashcards. This approach allows the app to quickly retrieve essential information without relying on immediate internet access, enhancing performance and supporting offline resilience. Cached data is stored as lightweight JSON files, ensuring minimal storage overhead while providing a smooth experience even in unstable or offline environments.

<img width="511" alt="Captura de pantalla 2025-04-26 a la(s) 1 56 11 a m" src="https://github.com/user-attachments/assets/29b0b4b0-f386-465e-b12f-569342155770" />

---

### **8. Team Cross-Understanding [20 Points]**
Every team member must be able to explain all strategies implemented by other teammates on the **same platform**:

- Local storage  
- Eventual connectivity  
- Caching  
- Multi-threading  

📌 *Evaluated during the Viva Voce.*

---

### **9. Features and Design Documentation (Mandatory in Wiki)**
You must document the following in the Wiki. Without this, you will receive **0 points** for both the deliverable and oral exam:

- ✅ All features from Sprint 2 and Sprint 3
- ✅ BQs implemented in this sprint
- ✅ Eventual connectivity strategy(ies)
- ✅ Local storage strategy(ies)
- ✅ Multi-threading strategy(ies)
- ✅ Caching strategy(ies)

📌 *Send a message in Teams `#deliverables` channel:*  
`We group <GroupX>, in the platform <platformY> sent an apk with the name of <apkName>.`

---

### **10. Real Device Requirement**
Your app must work on a **real mobile device**, not an emulator. All team members must be ready to demonstrate this during the Viva Voce.

---

### **11. App Submission Guidelines**
You can take up to **10 extra minutes after the deadline** to:

- 🔹 Share the **Android APK** via Firebase invitation  
  - Instructions: [Firebase App Distribution](https://firebase.google.com/docs/app-distribution/android/distribute-console)  
  - Notify in Teams with:  
    `We group <GroupX>, in the platform <platformY> sent an apk with the name of <apkName>.`

- 🔹 For **iOS**, instructions will be given in class and on Teams.

📌 *Each bug found during testing deducts **0.3 points** from your sprint score.*

---

## **Ethics & Process Competences**

- **Ethics:** Max 46 points – Follow syllabus & competence sheet.  
- **Team Collaboration:** Use GitHub tools for coordination (e.g., commits, issues, milestones).  
- **Individual Process:**
  - ✅ [20 pts] High-quality written artifacts
  - ✅ [20 pts] Proper use of GitHub tools (Kanban, squash & merge, issues, etc.)

📌 *If there's no evidence of using repository tools, you will get **0** for the sprint deliverable and be disqualified from the oral exam.*

Ethic video: https://youtu.be/XWdFmFs9UCk

---

## **Final Notes**
📌 **Important Guidelines:**  
✅ Submit the Wiki and APK link before the deadline.  
🕒 GitHub timestamps will be checked (GMT-0 vs. deadline GMT-5).  
❌ Late commits, missing wiki content, or incorrect submissions = **grade of 0**.  

For any questions, **consult your TA or professor during office hours**.
