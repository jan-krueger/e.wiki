### Task Status

A tasks gives feedback to its parent so that it can determine if it should keep going in this path or if changes are required.

| Status | Description |
|:------:|-------------|
| FRESH  | This is base status of a task. It means that the task never run or it has been reset to be now back in its base status. |
| RUNNING | This is the status if the task is currently running or needs to be run again by its parent. |
| FAILED | This is the status if the task failed and returned so to its parent. |
| SUCCEEDED | This is the status if the task succeeded and returned so to its parent. |
| CANCELLED | This is the status of the task has been terminated by an ancestor. | 


