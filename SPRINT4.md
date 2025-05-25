# Sprint 4 - App Implementation and Definition

Kotlin app: https://github.com/ISIS3510-Grupo33-20251/group33_kotlin

Dart app: https://github.com/ISIS3510-Grupo33-20251/group33_dart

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
### Free Tier

Users on the free plan will have access to:

- Authentication and basic user management.
- Note creation and editing.
- Flashcard generation using AI from class notes (limited number per month).
- Friend management and geolocation-based nearby friends feature.
- Scheduling meetings and events.
- Core kanban board usage (limited number of boards and tasks).
- Basic reminders and notifications.

### Premium Tier (Individual Subscription)

Users who upgrade to a premium plan will benefit from:

- Unlimited note storage and document editing.
- Unlimited AI-generated flashcards.
- Unlimited Kanban boards and tasks, with advanced filtering and progress tracking.
- Advanced grade calculator.
- Priority friend proximity updates and offline caching of location data.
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
- Which subject has the lowest average grade?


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

## Micro-Optimization Strategy FLutter in Kanbanboard

This section details the process of identifying, implementing, and verifying a micro-optimization strategy within the Kanban board implementation, focusing on improving the perceived performance of the task editing operation.

### Design, Implement, and Justify at Least One Micro-optimization Strategy

#### Problem Identification

Users reported a noticeable delay when editing and saving tasks on the Kanban board. This latency negatively impacted the user experience, making the application feel sluggish during a common interaction.

#### Profiling Methodology

To understand and quantify the performance issue, a simple, targeted profiling method was implemented using Flutter's built-in `Stopwatch` class. This approach was chosen for its ability to precisely time a specific block of code corresponding to the user-perceived latency point – the duration from pressing the "Save" button in the edit task dialog to the completion of the update process and subsequent UI refresh.

The application was executed in **profile mode** (`flutter run --profile`), which provides performance characteristics closer to a release build than debug mode, minimizing the overhead of debugging tools on timing measurements.

A `Stopwatch` instance was started just before initiating the task update logic within the "Save" button's `onPressed` callback and stopped after the process concluded. The elapsed time was recorded and displayed within the application via a `SnackBar` and logged to the console. Additionally, these times were aggregated into a simple in-memory storage (`_operationTimes`) and displayed in a dedicated "Performance Statistics" dialog within the app (accessed via the speed icon in the AppBar), allowing for easy calculation of average, minimum, and maximum durations across multiple samples.

This methodology, while not a replacement for comprehensive tools like Flutter DevTools' timeline or performance tabs, is highly effective for pinpointing and quantifying the time spent in a specific, suspected bottleneck operation like the task update flow.

#### Performance Before Optimization

Profiling the `edit_task` operation before any specific optimization revealed a significant performance bottleneck.

Based on the gathered data, the average time to complete a task edit operation was approximately **4526.88ms (around 4.5 seconds)** over 8 samples. This confirmed a significant delay in the process, contributing to a poor user experience.

<img src="https://github.com/user-attachments/assets/63feb578-153b-4a81-981b-0c80d1908b3b" width="300">

*Caption: Performance Statistics before the task edit optimization, showing an average edit time of ~4.5 seconds.*

Analysis of the code revealed that after successfully updating a task on the backend, the application was fetching the *entire list* of Kanban tasks again (`await _fetchKanbanTasks(_kanbanId!)`) to refresh the UI. This full data reload involved a network request and subsequent processing and rebuilding of the entire task list, which was the primary source of the observed delay.

#### Micro-Optimization Strategy: Local State Update

The chosen micro-optimization strategy was to eliminate the unnecessary full reload of tasks after an edit operation. Instead of refetching all tasks from the backend, the application would:

1.  Update the task on the backend (this network call is still necessary).
2.  Upon successful backend update, modify the corresponding task object directly in the local `tasks` list held in memory.
3.  Update the derived cache (`_tasksByStatus`) to reflect the change in the local list.
4.  Trigger a `setState` call to rebuild only the necessary parts of the UI affected by the local state change (specifically, the list views which now read from the updated local list/cache).

This approach significantly reduces the work required after the backend call, replacing a costly network operation and full list processing with a quick, in-memory manipulation and a more targeted UI update.

#### Code Snippets: Before and After Optimization

Here is the relevant code section within the "Save" button's `onPressed` callback in `lib/presentation/kanban/kanban_view.dart`, showing the change:

**Code Before Optimization:**

```dart
// ... (existing code for form validation, backendPriority, etc.) ...
try {
  // ... backend update call ...
  await _apiService.updateKanbanTaskOnBackend(
    id: task.id,
    title: _titleController.text,
    description: _descriptionController.text,
    dueDate: dueDateTime,
    priority: backendPriority,
    status: backendStatus, // status might change based on backend logic, but often remains the same after simple edits
    userId: userId,
  );
  // Refresh list after edit - THIS WAS THE BOTTLENECK
  if (_kanbanId != null) {
    await _fetchKanbanTasks(_kanbanId!);
  }
} catch (e) {
// ... error handling ...
}
// ... (stopwatch stop, logging, etc.)
```
*Citation: ```606:624:lib/presentation/kanban/kanban_view.dart``` (Approximate lines before optimization)*

**Code After Optimization:**

```dart
// ... (existing code for form validation, backendPriority, etc.) ...
try {
  // ... backend update call ...
  await _apiService.updateKanbanTaskOnBackend(
    id: task.id,
    title: _titleController.text,
    description: _descriptionController.text,
    dueDate: dueDateTime,
    priority: backendPriority,
    status: backendStatus, // status might change based on backend logic, but often remains the same after simple edits
    userId: userId,
  );
  // Optimization: Actualizar solo la tarea localmente
  setState(() {
    // Remove the old task object from the list
    tasks.removeWhere((t) => t.id == task.id);
    // Create a new task object with updated details from the form
    final updatedTask = KanbanTask(
      id: task.id,
      title: _titleController.text,
      description: _descriptionController.text,
      status: task.status, // Assuming status doesn't change on simple edit
      createdAt: task.createdAt,
      dueDate: dueDateTime,
      subject: _subjectController.text,
      priority: _selectedPriority,
    );
    // Add the updated task object back to the list
    tasks.add(updatedTask);
    // Update the status cache for efficient column display
    _updateTasksCache();
  });
} catch (e) {
// ... error handling ...
}
// ... (stopwatch stop, logging, etc.)
```
*Citation: ```606:635:lib/presentation/kanban/kanban_view.dart``` (Approximate lines after optimization)*

#### Performance Results After Optimization

After implementing the local state update strategy and running the profiling again, the performance metrics for the `edit_task` operation showed a dramatic improvement.

<img src="https://github.com/user-attachments/assets/9ad9578f-8c28-45c5-898d-49633df3a03e" width="300">

*Caption: Performance Statistics after the task edit optimization, showing a drastically reduced average edit time of ~0.65 seconds.*

The average time for the `edit_task` operation decreased to approximately **647.50ms (around 0.65 seconds)** over 8 samples. This represents a significant reduction in latency (over 85% improvement on average) for a critical user interaction.

#### Justification of the Choice of Optimization

The local state update approach was chosen and justified for the following reasons:

1.  **Directly Addresses Bottleneck**: The core issue was the full list refetch. Updating the local state directly bypasses this costly step.
2.  **Significant Performance Gain**: As demonstrated by the profiling results, this specific change yielded a substantial improvement in the operation's speed.
3.  **Improved Responsiveness**: The user perceives an almost immediate update upon saving, leading to a much smoother and more satisfying experience.
4.  **Maintains Data Consistency**: The backend is still updated first, ensuring data integrity. The local update reflects the changes made, keeping the UI synchronized.
5.  **Simplicity**: The implementation involves standard list manipulation and state management practices in Flutter, making it relatively easy to implement and maintain.
6.  **Targeted Impact**: This optimization specifically targets the edit operation's performance without requiring a complete overhaul of the data fetching or state management architecture.

### Calculator Optimizations

<img width="358" alt="Screenshot 2025-05-23 at 11 22 50 PM" src="https://github.com/user-attachments/assets/3ec86c31-d0a6-459a-b3e7-9b3c9a00f5ca" />
<img width="358" alt="Screenshot 2025-05-23 at 11 26 29 PM" src="https://github.com/user-attachments/assets/42be3b37-ea0b-4221-bc30-7b7d93527f03" />


For the calculator functionality there were two main optimizations performed.

Micro-optimization 1:

Before:
<img width="582" alt="Screenshot 2025-05-23 at 11 31 15 PM" src="https://github.com/user-attachments/assets/8b24adc2-2437-4d18-bbcf-eca518ec1d34" />

After:

<img width="582" alt="Screenshot 2025-05-23 at 11 31 47 PM" src="https://github.com/user-attachments/assets/73579fe7-11f0-45f3-86d2-e65d1cee9e4b" />

This optimization improves both readability and efficiency by combining the creation and configuration of TextEditingController instances in a single step. By initializing and adding listeners inline using the cascade operator (..), we reduce repetitive code and ensure that the logic remains encapsulated and easier to maintain within the setState block. This pattern also minimizes potential errors from separating controller setup and listener binding.

Micro-optimization 2:

Before:

<img width="558" alt="Screenshot 2025-05-23 at 11 36 57 PM" src="https://github.com/user-attachments/assets/79ba8e18-35ed-464d-8309-96b372ffb2c0" />

After:

<img width="558" alt="Screenshot 2025-05-23 at 11 37 27 PM" src="https://github.com/user-attachments/assets/ce9eb448-f835-43b6-a2a0-3819fa11396a" />

Moving calculation logic outside the setState block enhances performance and code clarity. setState should only be used to update the UI, not to perform complex logic. By isolating the result computation first and then updating the state in a single call, we reduce unnecessary UI rebuilds and make the code easier to debug and test. This approach aligns better with Flutter's best practices for reactive UI updates.

Performance Before:

<img width="1407" alt="Screenshot 2025-05-23 at 11 27 03 PM" src="https://github.com/user-attachments/assets/0240827c-a9fc-4769-b704-dea55844d45f" />

<img width="1407" alt="Screenshot 2025-05-23 at 11 27 41 PM" src="https://github.com/user-attachments/assets/df7b99f7-ad99-4c31-967d-b2069af4b1b6" />

Performance After:

<img width="1406" alt="Screenshot 2025-05-23 at 11 38 49 PM" src="https://github.com/user-attachments/assets/59c24179-9b3e-46cc-bccc-10e93906b001" />

<img width="1288" alt="Screenshot 2025-05-23 at 11 38 37 PM" src="https://github.com/user-attachments/assets/bc77cf8a-9300-49f6-9aea-981b5a804038" />

The performance improvements in GPU and storage are evident from the graphs, which show a significant increase in rendering speed and data throughput. GPU enhancements have led to smoother animations and faster graphical computations, reducing frame drops and improving user experience in graphics-intensive tasks. Meanwhile, storage performance has improved through faster read/write speeds and reduced latency, which is especially noticeable in quicker app launches and faster data loading times. Together, these upgrades contribute to a more responsive and efficient system, capable of handling demanding workloads with ease.
 
 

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
| 5 | "Which subject has the lowest average grade?"   | 2    | Identifies academic areas where performance is weakest, enabling targeted interventions. Supports progress tracking, personalized study planning, and performance improvement strategies. |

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

IN  the Flutter app, the cache was used so that the user could see their reminders in case they lost connection, these way they would see what tasks they had to complete. 
 
<img width="479" alt="Captura de pantalla 2025-05-24 a la(s) 1 02 23 a m" src="https://github.com/user-attachments/assets/278ef611-5a77-4206-956b-cb90823440e2" />

## Kanban Application Strategies Overview

This section outlines the key strategies implemented in this Flutter Kanban application to handle connectivity, local storage, concurrency, and caching, ensuring a robust and responsive user experience, including offline capabilities.

### 1. Eventual Connectivity Strategy

*   **Purpose:** To enable users to interact with the Kanban board even when offline and automatically synchronize their changes with the backend once network connectivity is re-established. This ensures data consistency over time.
*   **Implementation:**
    *   **Connectivity Monitoring:** The `connectivity_plus` package is used to track network status (`_isOffline` state variable).
    *   **View Routing:** The main `KanbanView` dynamically renders either `KanbanViewOnline` or `KanbanViewOffline` based on the `_isOffline` status.
    *   **Offline Operations:** When offline, all task manipulations (create, edit, delete, status change) update a local copy of tasks and queue the intended actions in a local storage queue.
    *   **Action Queue:** A list of pending operations is stored locally. Each item in the queue describes the `action` (e.g., 'add', 'edit', 'delete') and the `task` data involved.
    *   **Synchronization:** When the app detects a transition from offline to online, the `_processSyncQueue` method is triggered.
    *   **Processing Queue:** `_processSyncQueue` iterates through the local action queue, attempting to execute each action against the backend API (`ApiServiceAdapter`).
        ```dart
        Future<void> _processSyncQueue() async {
          final queue = await _localService.loadActionQueue();
          if (queue.isEmpty || _kanbanId == null) return;
          bool anySynced = false;
          for (final action in List<Map<String, dynamic>>.from(queue)) {
            try {
              if (action['action'] == 'add') {
                // Logic to create task in backend
                final taskJson = action['task'] as Map<String, dynamic>;
                final backendTask = await _apiService.createKanbanTaskOnBackend(
                  // ... task details from taskJson ...
                );
                await _apiService.addTaskToKanban(_kanbanId!, backendTask['_id']);
                anySynced = true;
              } else if (action['action'] == 'delete') {
                // Logic to delete task in backend
                final taskJson = action['task'] as Map<String, dynamic>;
                final taskId = taskJson['id'];
                await _apiService.removeTaskFromKanban(_kanbanId!, taskId);
                await _apiService.deleteKanbanTaskOnBackend(taskId);
                anySynced = true;
              } else if (action['action'] == 'edit') {
                 // Logic to update task in backend
                 final taskJson = action['task'] as Map<String, dynamic>;
                 await _apiService.updateKanbanTaskOnBackend(
                   id: taskJson['id'],
                   // ... updated task details from taskJson ...
                 );
                 anySynced = true;
              }
              // If backend call is successful, remove from queue
              queue.remove(action);
              await _localService.saveActionQueue(queue);
            } catch (_) {
              // If backend call fails, keep in queue for retry
              continue;
            }
          }
          if (anySynced) {
            // After successful sync, refresh tasks from backend
            await _fetchKanbanTasks(_kanbanId!);
            // Show sync success message
            _scaffoldMessengerKey.currentState?.showSnackBar(
              const SnackBar(content: Text('Changes synced with the server.')),
            );
          }
        }
        ```
    *   **Kanban ID Persistence:** The board ID is saved locally to ensure the offline view can load the correct board's local data.
*   **Limitations/Future Improvements:** Robust conflict resolution (e.g., if a task is edited offline and deleted online before syncing) and handling of status/move actions in the sync queue could be enhanced.

### 2. Local Storage Strategy

*   **Purpose:** To store application data persistently on the device, enabling offline access and queuing of changes.
*   **Implementation:**
    *   **Hive Database:** A lightweight, pure-Dart key-value database is used for local persistence.
    *   **`KanbanLocalService`:** A dedicated class to manage all interactions with Hive.
    *   **Hive Boxes:**
        *   `kanban_tasks`: Stores `KanbanTask` objects (serialized to JSON). Provides `saveTasks(List<KanbanTask>)` and `loadTasks()` methods.
        *   `kanban_action_queue`: Stores `Map<String, dynamic>` representing pending actions. Provides `saveActionQueue(List<Map<String, dynamic>>)` and `loadActionQueue()` methods. Includes type safety handling for loaded data.
        *   `kanban_id`: Stores the current Kanban board ID. Provides `saveKanbanId(String)` and `loadKanbanId()` methods.
    *   **Type Safety:** `loadActionQueue` specifically includes mapping logic to ensure loaded data is correctly cast to `Map<String, dynamic>`.
*   **Data Stored:** Task data (as JSON) and action details.
*   **Limitations/Future Improvements:** For very large datasets, strategies like pagination or using a database better suited for structured queries might be considered.

### 3. Multi-threading Strategy

*   **Purpose:** To maintain a responsive user interface by performing blocking operations (like network requests or database I/O) without freezing the main UI thread.
*   **Implementation:**
    *   **Asynchronous Programming (`async`/`await`):** Dart's core concurrency model is leveraged.
    *   Network calls (`ApiServiceAdapter` methods) and Hive database operations (`KanbanLocalService` methods) are asynchronous.
    *   `await` is used to pause execution within `async` functions until an asynchronous operation completes, without blocking the entire application.
*   **Note:** This primarily provides non-blocking I/O. For CPU-intensive tasks that might block the thread (not common in this UI-focused app), Dart Isolates would be used for true parallel execution.
*   **Limitations/Future Improvements:** No significant CPU-bound tasks are present, so Isolates are not currently necessary.

### 4. Caching Strategy

*   **Purpose:** To store frequently accessed data in memory, reducing the need for repeated fetching from slower sources (local storage, network) and improving UI rendering speed.
*   **Implementation:**
    *   **In-Memory Map:** A `Map<String, List<KanbanTask>> _tasksByStatus` is used to store tasks organized by their status ('todo', 'in_progress', 'done').
    *   **Population:** The `_updateTasksCache()` method populates this map whenever the main `tasks` list is updated (after fetching from backend or loading from local storage).
    *   **Usage:** The `_buildColumn` widget directly accesses this cache to get the list of tasks for a specific column, avoiding repeated filtering of the main `tasks` list.
*   **Limitations/Future Improvements:** This cache is simple and rebuilds entirely when the main task list changes. More advanced caching could involve targeted updates to the cache, time-based invalidation, or a multi-layer caching system (memory + disk).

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
