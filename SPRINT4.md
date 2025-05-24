# Sprint 4 - App Implementation and Definition

## Overview  
The **Sprint 4** deliverable finalizes the app by building on the features and business questions from previous sprints. It incorporates **multi-threading**, **local storage**, **caching**, **eventual connectivity**, and **micro-optimization strategies**.

### Deadline: **May 24th, 5:00 AM**  
**Deliverable:** Sprint 4 Wiki + Oral Exam  
**Total Points:** 165 individual points + 40 process individual points + 16 team points

---

## Deliverable Breakdown

### 1. Sprint 2 & 3 Features Completion (Mandatory)
All Sprint 2 and Sprint 3 features must be finalized.  
If feedback was given in the oral exam, apply the necessary corrections.
| Feature | Description |
|---------|-------------|
| Authentication | This feature allows the app to verify the identity of a user. |
| Flashcards | This is a feature that allows the user to create flashcards from some class notes using AI. This is the implemented smart feature|
| Friends Nearby | When finding the users friends, the app checks the location of the phone through the GPS sensor and finds the distance to their friends. Then this information is used to order the friends from closest to furthest. This feature is context aware, uses a sensor and answers a type 2 question. |
| Add Friends | This feature allows the user to send friend requests and accept or deny friend requests they get. |
|Schedule| This feature allows you to create meetings enven recurring ones. |
|Note Management| This feature allows the user to create, modify, filter and delete notes for their clases, this notes are used for the flashcard functionality |

For Sprint 4: 
| Feature           | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| Kanban board      | Visual task management board that lets users organize tasks by status (e.g., To Do, In Progress, Done). |
| Grade Calculator  | Tool to input grades and weightings to compute average scores and track academic performance. |
| Reminders         | System to schedule and manage alerts for tasks, exams, or study sessions, with local notifications and offline support. |

---

### 2. Value Proposition [10 Points]
Propose and justify the value proposition of your app. This includes:
- Implemented features  
- Implemented business questions  
- Revenue model  

The application will adopt a freemium model, where essential features are free, and advanced functionalities are unlocked through a paid subscription. This model is structured to support students individually and in collaborative or institutional environments.
Free Tier

Users on the free plan will have access to:

    * Authentication and basic user management.

*     Note creation and editing.

*     Flashcard generation using AI from class notes (limited number per month).

*     Friend management and geolocation-based nearby friends feature.

*     Scheduling meetings and events.

*     Core kanban board usage (limited number of boards and tasks).

*     Basic reminders and notifications.

Premium Tier (Individual Subscription)

Users who upgrade to a premium plan will benefit from:

   *  Unlimited note storage and document editing.

*     Unlimited AI-generated flashcards.

*     Unlimited Kanban boards and tasks, with advanced filtering and progress tracking.

*     Advanced grade calculator.
*     Priority friend proximity updates and offline caching of location data.
- Collected data  

Data Type | Purpose | Related Features
-- | -- | --
Email and password | Used for secure user authentication and account management. | Authentication
User location | To determine proximity to friends and enable nearby friend sorting. | Friends Nearby
Class notes content | Processed to generate smart flashcards using AI. | Flashcards, Note Management
Friend list | To manage friend requests and relationships within the app. | Add Friends
Tasks and schedules | For scheduling meetings, organizing study tasks, and generating reminders. | Schedule, Kanban board, Reminders
Academic grades | Inputted by users to calculate current averages and track performance. | Grade Calculator
Reminders | Stored locally and remotely to notify users about tasks, exams, or events. | Reminders
Notes metadata | Titles, timestamps, and tags to help organize and retrieve content efficiently. | Note Management
Usage statistics (optional) | To improve feature recommendations and app experience (with user consent). | All features

</body></html>

Value Proposition
Our app is designed to help students organize their academic lives more effectively through intelligent, context-aware tools. With features like the Grade Calculator, Reminders, and Kanban, the app provides a unified platform for managing academic responsibilities and improving student outcomes. The value lies in reducing stress, improving time management, and enabling users to make smarter decisions based on real-time data and academic performance.

Sprint 4, the features that are implemented in the app are:

| Feature               | Description |
|-----------------------|-------------|
| Grade Calculator      | This feature allows the user to calculate their final grade based on subjects or components, each with a name, percentage, and value. It helps students track their academic performance easily. |
| Reminders             | This feature allows the user to set custom reminders for tasks, exams, or study sessions. It improves productivity and planning. |
| Kanban                | This feature provides a visual task board where the user can organize their activities in columns such as "To Do", "In Progress", and "Done", helping to manage academic workload more efficiently. |



Sprint 4 - Implemented Business Questions 

- What grade do I need on the remaining percentage to reach my target final grade?
- What percentage of the created reminders are being deleted?
- How many of my reminders have I completed?
- How are my tasks distributed by status (To Do, In Progress, Done) and priority (High, Medium, Low)?


📌 *Evaluated in the Wiki.*

---

### 3. Micro-Optimization Strategies [40 Points]
Design, implement, and justify at least one micro-optimization strategy:
- Use a profiling tool **before** and **after** optimization  
- Show performance results and code snippets before/after  
- Justify the choice of optimization  

#### Kotlin optimizations
The profiling on Kotlin was done using the following test scenario: logging in, creating a meeting, seeing friends and their positions, going back to the reminders screen and create a reminder. This scenario showed peaks for CPU usage of up to almost 50% and, opposed to what we thought, the CPU usage peaks are not during functionalities, but when rendering screens, in the following picture, we can see a CPU peak in detail, where we see that the only thread that is being overused is the RenderThread. The other peaks that can be seen in the trace correspond to screen changes, when the thread has to render many UI elements.
![image](https://github.com/user-attachments/assets/b30a859e-037d-49f9-b6ed-1569e2504268)

As the main problem was with with composables and rendering, we implemented optimizations related to the rendering of the screens.
In the following picture is a preload of the important viewModels from the AppNavHost to reduce processing when processing screens:
![image](https://github.com/user-attachments/assets/c33ec156-2038-43eb-a441-28bab3b110d1)

In the following picture we implement the use of remember for important variables, this makes the variables to be remembered in the screen even after switching screens, making the render faster for following renderings of the same screen. This strategy was used not only for these variables, but for all possible in the screen:
![image](https://github.com/user-attachments/assets/5541ab84-6966-4728-91b7-bded4eab861e)

We applied the same kind of optimizations when possible in the other relevant screens.

After these micro optimizations we ran the profiler again and found the following trace:
![image](https://github.com/user-attachments/assets/9d928770-796a-4db2-995c-0a1c58800fd6)

This trace shows peaks in CPU usage as high as before the optimizations, but the experience in the app is showing better performance when changing between screens. The lack of improvement on the CPU usage could be because of the inconsistency when profiling CPU in the emulator, the emulator a lot of times fails to emulate correct CPU usage.

 

📌 *Evaluated in the Wiki.*

---

### 4. New App Features [80 Points]
Each team member must implement one **new feature**, not done in previous sprints.  
You must meet the following requirements:

- [20 pts] One feature includes **multi-threading/concurrency strategy**
- [20 pts] One feature includes **local storage strategy**
- [20 pts] One feature includes **caching strategy**
- [20 pts] All features must handle **eventual connectivity**

📌 *Evaluated in the Oral Exam.*

> ✅ If your group has 3 members, you may **merge A and B** into a single feature.

---

### 5. Views [15 Points]
Each team member implements one **new view**, different from those in Sprint 2.

📌 *Total number of views must equal the number of team members.*

---

### 6. Business Questions (BQs) [20 Points]
Each team member implements one **new business question**, different from Sprints 2 & 3.

📌 *Preferably selected from Sprint 1 deliverable.  
📌 Evaluated in the Oral Exam.*

---

### 7. Wiki Documentation (Mandatory)
You must document the following in your Wiki (no Wiki = grade of 0):

- All features (S2, S3, and S4 clearly labeled)
- All business questions (S2, S3, S4 clearly labeled)
- Eventual connectivity strategy(ies)
- Local storage strategy(ies)
- Multi-threading strategy(ies)
- Caching strategy(ies)

---

## All features: 
S2: 
| Feature | Description |
|---------|-------------|
| Authentication | This feature allows the app to verify the identity of a user. |
| Flashcards | This is a feature that allows the user to create flashcards from some class notes using AI. This is the implemented smart feature|
| Friends Nearby | When finding the users friends, the app checks the location of the phone through the GPS sensor and finds the distance to their friends. Then this information is used to order the friends from closest to furthest. This feature is context aware, uses a sensor and answers a type 2 question. |
|Note Management| This feature allows the user to create, modify, filter and delete notes for their clases, this notes are used for the flashcard functionality |

S3: 
| Feature | Description |
|---------|-------------|
| Authentication | This feature allows the app to verify the identity of a user. |
| Flashcards | This is a feature that allows the user to create flashcards from some class notes using AI. This is the implemented smart feature|
| Friends Nearby | When finding the users friends, the app checks the location of the phone through the GPS sensor and finds the distance to their friends. Then this information is used to order the friends from closest to furthest. This feature is context aware, uses a sensor and answers a type 2 question. |
| Add Friends | This feature allows the user to send friend requests and accept or deny friend requests they get. |
|Schedule| This feature allows you to create meetings enven recurring ones. |
|Note Management| This feature allows the user to create, modify, filter and delete notes for their clases, this notes are used for the flashcard functionality |

S4: 
| Feature               | Description |
|-----------------------|-------------|
| Grade Calculator      | This feature allows the user to calculate their final grade based on subjects or components, each with a name, percentage, and value. It helps students track their academic performance easily. |
| Reminders             | This feature allows the user to set custom reminders for tasks, exams, or study sessions. It improves productivity and planning. |
| Kanban                | This feature provides a visual task board where the user can organize their activities in columns such as "To Do", "In Progress", and "Done", helping to manage academic workload more efficiently. |

## Implemented BQ's 

S2: 

| # | Business Question                                                                 | Type | Description |
|---|-----------------------------------------------------------------------------------|------|-------------|
| 1 | Which is the code feature where the app crashes frequently?                      | 1    | Identifies the most crash-prone feature to prioritize debugging and stability improvements, especially important for core academic planning functionalities. |
| 2 | How often do users update their schedules (daily, weekly, monthly)?              | 3    | Assesses the engagement with the scheduling feature to detect usability or relevance issues and guide enhancements like better UX or external integrations. |
| 3 | Which functionalities are being used the least in the app?                       | 3    | Reveals underused features that may need redesigning, improved integration, or removal to streamline the user experience and optimize development efforts. |
| 4 | What is the most common time for students to study with the flashcard functionality? | 4    | Uncovers user behavior patterns to tailor engagement strategies, such as optimizing notifications or app performance during peak study hours. |
| 5 | What functionality does the user spend the most time in the app?                 | 5    | Combines insights on user behavior and feature optimization to prioritize feature enhancements and strategic focus, based on actual usage. |
| 6 | Which of my friends am I most likely to come across?                             | 2    | Relates to a real-time UI feature showing nearby friends, enhancing social interaction decisions and reflecting how users engage with contextual app data. |

S3:

| # | Business Question                                                               | Type | Description |
|---|----------------------------------------------------------------------------------|------|-------------|
| 1 | What percentage of my total notes does each subject represent?                  | 4    | Provides insight into how users distribute their notes across subjects, helping them manage focus areas and identify neglected topics. Useful for personalized suggestions and academic tracking. |
| 2 | Which friends are closest to me based on my last known location?                | 2    | Reflects real-time social proximity based on location data, supporting spontaneous meetups or collaborative study opportunities. Drives user interaction with social features. |
| 3 | What are the most popular flashcard decks among users?                          | 4    | Highlights trending content to promote community engagement and recommend useful resources to new or returning users. Encourages discovery of effective learning material. |
| 4 | What is the most common time for students to schedule study sessions?           | 4    | Reveals behavioral patterns for planning study sessions, allowing the app to offer smart scheduling suggestions and optimize server load during peak hours. |
| 5 | When was the last time the calendar successfully synchronized with the server?  | 1    | Tracks system performance and synchronization reliability, helping detect sync failures and enhance trust in the app’s reliability for academic planning. |

S4:

| # | Business Question                                                                                      | Type | Description |
|---|---------------------------------------------------------------------------------------------------------|------|-------------|
| 1 | What grade do I need on the remaining percentage to reach my target final grade?                       | 2    | Supports academic goal tracking by calculating the required score to achieve a desired final grade. Helps users plan study efforts and evaluate performance gaps. |
| 2 | What percentage of the created reminders are being deleted?                                            | 3    | Monitors reminder usage trends to identify potential usability issues, cluttered UX, or irrelevant notifications that lead to deletion. Informs improvements to feature design. |
| 3 | How many of my reminders have I completed?                                                             | 2    | Measures user productivity and engagement with time management tools, useful for tracking habit formation and promoting continued app use. |
| 4 | How are my tasks distributed by status (To Do, In Progress, Done) and priority (High, Medium, Low)?    | 2    | Offers detailed insight into task management patterns, helping users visualize workload and prioritize better. Supports dashboard metrics and personal productivity analysis. |

# Eventual Conectivity, Local Storage, Caching and multi-threading strategies for new features 

The Grade Calculator in our app is designed to provide students with a reliable and seamless experience, even in environments with unstable or no internet connection. It uses eventual connectivity, meaning the app continuously checks for internet availability and informs the user in real-time whether they are online or offline. This ensures that users always know the current network status and can trust that their actions will be properly synced when connectivity is restored.

Additionally, the calculator implements local storage using Room, allowing it to temporarily store data about each subject—including the grade percentage and current score—on the user's device. This enables students to calculate the grades they need for each subject, save them for future reference, and edit them at any time, even while offline.

Once a stable internet connection is detected, all locally saved data is synchronized with the remote server, ensuring data consistency and reliability.

![image](https://github.com/user-attachments/assets/398e1535-2f8d-47f9-9d93-fe0e52759f8e)



For the reminders feature, the eventual connectivity works in the same way than meetings or features. It first looks for network data and then caches the data and storages the data in a room database (we will take a deeper look next). When the app doesn't have internet, it detects it and shows a visual notification:
![image](https://github.com/user-attachments/assets/f50bedd3-f848-4a6d-b20a-fbdfa1ad6f6b)

For local storage, the remainders works with a room database that stores the data after fetching data from network. The reminders DAO was implemented to manage operations between the app and the room database and is checked if there is no internet when trying to fetch reminders from network:
![image](https://github.com/user-attachments/assets/9cd3ea1c-2c59-4801-9712-dc7521c6ddf7)

Multithreading for the reminders feature was used the same as with prior features, using IO dispatchers to fetch data from network concurrently as can be seen in the following snippet:*
![image](https://github.com/user-attachments/assets/2b76ba67-6fa7-4177-a3bc-121676beaec9)

### 8. Real Device Requirement
Your app must work on a **real device**. Each team member must be able to present it in the oral exam.

---

### 9. App Submission Instructions (Mandatory)
You have **10 minutes after the deadline** to submit the APK:

#### Android:
Send individual **Firebase invitations** to the following emails:
jairocespp@gmail.com
luisafuentesbtr@gmail.com
andresfelipelugos@gmail.com
eriknr56@gmail.com
mpge2102@gmail.com
lrodriguez22000@gmail.com


✅ Name pattern: `isis3510-<team_number>-<platform>-Sprint4`  
📥 Firebase guide: [Distribute Android Apps](https://firebase.google.com/docs/app-distribution/android/distribute-console)  
📨 Notify in Teams:  
`We group <GroupX>, on platform <PlatformY>, sent apk <apkName>.`

#### iOS:
Steps will be announced via email and Teams.

🛠 Testers must be able to create a **completely new user**.  
🐞 **Each bug = –0.5 pts** from Sprint score.

---

## Ethics & Competences

### Ethics [Max 46 Points]
See syllabus and competences sheet. Deadline = same as deliverable.

Sprint 4 Ethics Video: https://youtu.be/7SC6KY_1Zgo

### Team Competences [16 Points]
- [8 pts] Use **Git flow** properly (commits, history, artifacts)
- [8 pts] Track progress via issues, milestones, Kanban, etc.

### Individual Process Competences [40 Points]
- [20 pts] Clear, complete written artifacts
- [20 pts] Use of repository tools (issues, squash, merge, etc.)

📌 *No use of tools = 0 in deliverable + no oral exam*

---

## Final Notes

📌 Submit **everything before the deadline**  
🕒 Gitlab edit history will be used to enforce this  
❌ No Google Docs or late edits will be accepted  
✅ Always verify APK naming and messaging standards  

For questions, **contact your TA or professor** during office hours.
