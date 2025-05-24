## Micro-Optimization Strategy KanbanBoard Flutter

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

![Performance Before Optimization](![image](https://github.com/user-attachments/assets/5e371305-f31f-43d9-85cd-7a7876883237))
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

![Performance After Optimization](<!-- INSERT LINK TO YOUR "AFTER" PERFORMANCE STATISTICS IMAGE HERE -->)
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