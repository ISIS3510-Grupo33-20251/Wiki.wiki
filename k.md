# Micro-Optimization Strategy: Kanban Task Editing Performance

This document details a micro-optimization applied to the Kanban board feature to improve the performance and responsiveness of the task editing operation.

## Problem Identification

Users reported a noticeable delay when editing and saving tasks on the Kanban board. This latency negatively impacted the user experience, making the application feel sluggish during a common interaction.

## Profiling Methodology

To understand and quantify the performance issue, a simple, targeted profiling method was implemented using Flutter's `Stopwatch` class. This allowed for precise measurement of the time taken for the "Save" action within the edit task dialog.

The application was run in **profile mode** (`flutter run --profile`) to obtain realistic performance data. A `Stopwatch` was started when the user tapped the "Save" button and stopped after the backend update and subsequent UI refresh logic completed.

The elapsed time in milliseconds was recorded and displayed:
- In the application via a `SnackBar`.
- In the console output.
- Aggregated into a list of samples (`_operationTimes`) and displayed in an in-app "Performance Statistics" dialog (accessed via the speed icon in the AppBar), providing average, minimum, and maximum times.

This approach provided clear data on the duration of the specific operation causing the perceived delay.

## Performance Before Optimization

Profiling the `edit_task` operation before any specific optimization revealed a significant performance bottleneck.

Based on the gathered data, the average time to complete a task edit operation was approximately **4.5 seconds**.

![Performance Before Optimization](![image](https://github.com/user-attachments/assets/21af3b2a-f0df-4881-adaf-7b3248ffba42))
*Caption: Performance Statistics before the task edit optimization, showing an average edit time of ~4.5 seconds.*

Analysis of the codebase indicated that after successfully updating the task data on the backend, the application was refetching the *entire list of tasks* from the server (`await _fetchKanbanTasks(_kanbanId!)`). This full data reload, including network latency and processing, was the primary contributor to the observed delay.

## Micro-Optimization Strategy: Local State Update

The implemented micro-optimization aimed to eliminate the performance cost of refetching all tasks after a single edit. The strategy is as follows:

1.  The application still performs the necessary network call to update the task on the backend.
2.  Upon receiving a successful response from the backend, instead of fetching the entire task list again, the application directly updates the corresponding task object within the local in-memory list (`tasks`).
3.  The cache (`_tasksByStatus`), which is used to efficiently display tasks by column, is also updated to reflect the change in the local list.
4.  A `setState` call is triggered, prompting Flutter to rebuild only the widgets affected by the changes in the local `tasks` list and `_tasksByStatus` cache, which is a much faster operation than rebuilding based on a full data reload.

This strategy ensures data consistency with the backend while drastically reducing the time spent on UI updates after an edit.

## Code Snippets: Before and After Optimization

Here is the relevant code section within the "Save" button's `onPressed` callback in `lib/presentation/kanban/kanban_view.dart`, showing the change:

**Code Before Optimization:**

```dart
// ... (backend update call)
await _apiService.updateKanbanTaskOnBackend(...);

// Refresh list after edit - THIS WAS THE BOTTLENECK
if (_kanbanId != null) {
  await _fetchKanbanTasks(_kanbanId!);
}
// ... (stopwatch, logging, etc.)
```

**Code After Optimization:**

```dart
// ... (backend update call)
await _apiService.updateKanbanTaskOnBackend(...);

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
// ... (stopwatch, logging, etc.)
```

## Performance Results After Optimization

After implementing the local state update strategy and running the profiling again, the performance metrics for the `edit_task` operation showed a dramatic improvement.

![Performance After Optimization](
![image](https://github.com/user-attachments/assets/a37235ef-8d7d-4eea-a65a-04ac21ba5933)
)
*Caption: Performance Statistics after the task edit optimization, showing a drastically reduced average edit time of ~0.65 seconds.*

The average time for the `edit_task` operation decreased to approximately **647.50ms (around 0.65 seconds)** over 8 samples. This represents a significant reduction in latency (over 85% improvement on average) for a critical user interaction.

## Justification of the Choice of Optimization

The local state update approach was chosen and justified for the following reasons:

1.  **Directly Addresses Bottleneck**: The core issue was the full list refetch. Updating the local state directly bypasses this costly step.
2.  **Significant Performance Gain**: As demonstrated by the profiling results, this specific change yielded a substantial improvement in the operation's speed.
3.  **Improved Responsiveness**: The user perceives an almost immediate update upon saving, leading to a much smoother and more satisfying experience.
4.  **Maintains Data Consistency**: The backend is still updated first, ensuring data integrity. The local update reflects the changes made, keeping the UI synchronized.
5.  **Simplicity**: The implementation involves standard list manipulation and state management practices in Flutter, making it relatively easy to implement and maintain.
6.  **Targeted Impact**: This optimization specifically targets the edit operation's performance without requiring a complete overhaul of the data fetching or state management architecture.

In summary, by replacing a full backend data reload with a direct local state update, the performance of editing Kanban tasks was micro-optimized effectively, resulting in a significantly more responsive user interface. The profiling methodology clearly demonstrated the positive impact of this targeted optimization.