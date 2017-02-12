### Task Tree Builder

The Task Tree Builder is a class following the builder concept allowing you to easily build Behaviour Trees in your application. 


| Method | Description |
| :----- | :---------- |
| `randomSelector(String)` | Adds a `TaskRandomSelector` as child to the current node. |
| `randomSequenece(String)` | Adds a `TaskRandomSequence` as child to the current node. |
| `selector(String)` | Adds a `TaskSelector` as child to the current node. |
| `sequence(String)` | Adds a `TaskSequence` as child to the current node. |
| `alwaysFail(String)` | Adds a `TaskAlwaysFail` as child to the current node. |
| `alwaysSucceed(String)` | Adds a `TaskAlwaysSucceed` as child to the current node. |
| `untilFails(String)` | Adds a `TaskUntilFails` as child to the current node. |
| `untilSucceeds(String)` | Adds a `TaskUntilSucceeds` as child to the current node. |
| `loop(String, int)` | Adds a `TaskLoop` as child to the current node. |
| `child(Task)` | Allows you to add a custom task to the Behaviour Tree. |
| `filter(Predicate<Task>)` | Allows you to add a filter ("if-statement") to the task to add running conditions. |
| `end()` | Goes one up to the parent of the currently selected node. |
| `build()` | Returns the `Task` which is the root of the behaviour tree. |
-----------

Here is an example using our EchoTask class, which I am going to example: 
```java
Random random = new Random();
Task tree = TaskTreeBuilder.create(new TaskRandomSelector<>("start"))
            .filter(e -> (5 > 3))
            .child(new EchoTask("Go to the store"))
            .randomSelector("GoHomeSelector") // Go home
                .sequence("DoHomeworkSequence") // do homework
                    .filter(e -> random.nextBoolean())
                    .child(new EchoTask("Open & read books"))
                    .child(new EchoTask("Create some valuable notices"))
                    .child(new EchoTask("Done with homeworks"))
                .end()
                .child(new EchoTask("Take a shower"))
                .randomSelector("WatchTVSelector") // Watch TV
                     .child(new EchoTask("Watch old TV shows"))
                     .child(new EchoTask("Watch Netflix"))
                     .child(new EchoTask("Watch Amazon Prime"))
                     .child(new EchoTask("Watch Twitch"))
                 .end()
            .end()
        .build();
```

1. We are creating a new `TaskRandomSelector` and the root of it is a `TaskRandomSelector` called `start`. 
2. Then we add a filter which says that we only wanna run `start` if `5 > 3`; since this is always true, we always run this task.
3. Then we add our first child, which is again a `TaskRandomSelector` wrapped in the `randomSelector(String)` method.
4. We add a `TaskSequence` called `DoHomeworkSequjence`, a `EchoTask` with the parameter `Take a shower` and a `TaskRandomSelector` called `WatchTVSelector` as childs of `GoHomeSelector`.
5. Then we add various `EchoTasks` to `DoHomeworkSequence` and `WatchTVSelector`. - The ``DoHomeworkSequence` has also a filter using a random boolean to determine if we wanna do our homeworks or not.
6. Then we use the `end()` method to say that we stop adding childs to the current task and we wanna go back to its parent. 
7. We call `build()` to give us the ready to use tree.


If we now call `tree.start()` then these are possible outputs:
```
Go to the store
Open & read books
Create some valuable notices
Done with homeworks
```
or
```
Go to the store
Take a shower
```
or
```
Go to the store
Watch old TV shows
```
and more.

