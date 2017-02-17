### Task Status

A tasks gives feedback to its parent so that it can determine if it should keep going in this path or if changes are required.

| Status | Description | Method |
|:------:|-------------| :----- |
| FRESH  | This is base status of a task. It means that the task never run or it has been reset to be now back in its base status. | Task#reset() |
| RUNNING | This is the status if the task is currently running or needs to be run again by its parent. | Task#running() | 
| FAILED | This is the status if the task failed and returned so to its parent. | Task#fail() |
| SUCCEEDED | This is the status if the task succeeded and returned so to its parent. | Task#success() |
| CANCELLED | This is the status of the task has been terminated by an ancestor. | Task#fail() |

----------

What is currently missing is the return of our task status. This is easily achiveable by adding just one line of code to our example.

```java
import de.SweetCode.e.resources.routines.Task;

public class EchoTask extends Task {

    private String message;

    public EchoTask(String message) {
        super("EchoTask");
        this.message = message;
    }

    @Override
    public void run() {
        System.out.println(this.message);
        this.success();
    }

}
```

In this case our task always succeeds, but you can of course return various status codes depending on your requirements.