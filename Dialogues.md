### Dialogues

Dialogues is a must-have-features for every game engine. They allow you to create complex converstations with options to give your player a more immersive game player. 

_The Dialouges Resource API is currently work in progress and is only supporting [Yarn](https://github.com/InfiniteAmmoInc/Yarn). When the API is feature finished and completly designed I will start to add additional formats as well as support for more software._

#### Parsing Dialogues

To parse and load a dialogue it only takes a couple lines of code.

```java
String startNode = "Start"; // Name of the start node.
String input = /** The input to parse. **/;

YarnJsonParser parser = new YarnJsonParser(); // Instance of the parser
Dialogue<String> dialogue = parser.parse(startNode, input); 
```

And that's it.

#### DialogueConditions

Dialogue Conditions are a powerful tool. They allow you to limit the options available for a player at runtime. To allow this you have to implement some basic methods.

1. Well, first of all you need a `DialogueConditions` class. You can just create a new class and implement it, in this example the class is called `TestConditions`.
```java
public class TestConditions implements DialogueConditions {

}
```    

2. And now you are going to create methods. These methods can be later used as conditions to active certain options. - To create a new condition method you just create a new method return a `boolean` and adding the annotation `DialogueCondition` and its unique identifier.

```java
public class TestConditions implements DialogueConditions {

    @DialogueCondition(id = "random")
    public boolean random() {
        return Math.random() <= 0.1F;
    }

}
```  

We now have a condition allowing us to limit the appearance of a option by a 10% random change generator. If we wanna limit or change the behaviour of a conditon we can request the engine to pass some arguments to the function when calling it. This is pretty simple and easy to add. 

```java
public class TestConditions implements DialogueConditions {

    @DialogueCondition(id = "random")
    public boolean random(
        @DialogueConditionOption(fieldName = "from") DialogueNode<String> fromNode
    ) {
        double random = Math.random(); 
        if(fromNode.getIdentifier.equals("Start")) {
            return random <= 0.5
        } 
        return random <= 0.1F;
    }

}
```    
In this example we tell the API to pass the condition option with the name "from" to the method when calling it. The `from` condition option gives you the node the option currently checked is part of. - You can request multiple options at the same time in the same method. 

To connect the conditions with your dialogue, you just have to pass an instance of `DialogueConditions` as third argument of the parse method.

```java
Dialogue<String> dialogue = parser.parse(startNode, input, new TestConditions());
```

#### Dialogue Condition Option

Dialogue Condition Options allow you to pass if necessary additional information to your condition method. The API currently supports the following options:

| fieldName | Description | Type |
|:---------:|-------------|:----:|
| from      | The `DialogueNode` the `OptionPointer` belongs to and is currently calling it. | DialogueNode |
| to        | The `DialogueNode` the `OptionPointer` is pointing at. The next node if this option is selected. | DialogueNode |
| option    | The `DialogueOptionPointer` is the option. | DialogueOptionPointer |  