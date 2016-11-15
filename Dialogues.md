### Dialogues

Dialogues is a must-have-features for every game engine. They allow you to create complex converstations with options to give your player a more immersive game player. 

_The Dialouges Resource API is currently work in progress and is only supporting [Yarn](https://github.com/InfiniteAmmoInc/Yarn). When the API is feature finished and completly designed I will start to add additional formats as well as support for more software._

#### Parsing Dialogues

To parse and load a dialogue it only takes a couple lines of code.

```
String startNode = "Start"; // Name of the start node.
String input = /** The input to parse. **/;

YarnJsonParser parser = new YarnJsonParser(); // Instance of the parser
Dialogue<String> dialogue = parser.parse(startNode, input); 

```

And that's it.