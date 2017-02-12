### Task Tree Builder

The Task Tree Builder is a class following the builder concept allowing you to easily build Behaviour Trees in your application. 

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