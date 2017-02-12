### Composites

Composites are ready-to-use `Tasks` provided by the engine.

| Name | Description |
| :--- | :---------- |
| TaskAlwaysFail | The will fail no matter the wrapped tasks fails or succeeds. |
| TaskAlwaysSucceed | The task will always succeed no matter the wrapped task succeeds or fails. | 
| TaskInverter | The task succeeds if the wrapped task fails and fails if it succeeds. | 
| TaskLoop | The task runs its wrapped tasks `n` times. The status of its child doesn't matter. |
| TaskRandomSelector |  TaskRandomSelector is a selector task's variant that runs its children in a random order until one of it succeeds. |
| TaskRandomSequence | A TaskRandomSequence is a sequence task's variant that runs its children in a random order until one of it fails. |
| TaskSelector | A selector is a task that runs each of its child behaviors in turn. It will return immediately with a success status code when one of its children runs successfully. As long as its children are failing, it will keep on trying. If it runs out of children completely, it will return a failure status code. |
| TaskSequence |  A sequence is a task that runs each of its child behaviors in turn. It will return immediately with a failure status code when one of its children fails. As long as its children are succeeding, it will keep on running the tasks. If it runs out of children completely, it will return a succeeded status code.
| TaskUntilFails | The task runs its children until it fails. |
| TaskUntilSucceeds | The task runs its children until it succeeds. |