Some classes aren't in the sub-namespaces, but are in the main namespace, either because they're pretty important or because they have to interface with so many different things that it doesn't make sense for them to be in any particular sub-namespace.

## Important Classes ##

- `Player` : **`Person`** 

The main `Player` class inherits from person, and has a number of interesting features. The `Player`'s holdall will either create or auto-assigns a temporary & local `Holdall` when the player has no backpack, to simulate coatpockets or hands. `Player` also interfaces with the movement controllers, deals with damage & death, and almost all other operations in the entire game. It is one of the few classes which is included in the main namespace, due to its importance and its involvement in many of the other namespaces' systems.

---

- `Terminal` : **`class`**

One of the most important classes in the whole engine. `Terminal` manages player input, and logs `Message`s from any and all sources through its `static` method `Log`, and all its overloads. This includes overloads for `Thing`s, `Message`s, etc.

---


