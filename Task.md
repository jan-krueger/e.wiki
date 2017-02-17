### Task

A Task is the most basic part of a Behaviour Tree and represents a node of the tree. The Task class itself is just a abstract concept that can be implemented by the user, but the engine already contains some basic tasks, which are useful to get basic stuff starting without wasting time.

The idea is that you are running through the nodes by giving its parent feedback. This topic will be discussed later down the route. 

----
We are using the following example task to explain the concept of an Behaviour Tree to you.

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
    }

}
```

We created a new task called `EchoTask` internally and it expects a message in the constructor which we print out if the task gets called. - This basically works, but is not completed yet and if it is supposed to work properly, you should follow the next chapter.