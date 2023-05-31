# Questie Character
QuestieCharacter is a class that extends the KinematicBody2D of the engine and represents a character created using the Character Editor.

## Inspector
From the inspector, you can specify:

- `Character Type`: the type of character that this object represents as an enumeration.
- `Is Player`: defines whether this character represents the player.

> Note: You need to compile and reload the project to see the list of characters assignable to the `Character Type`.

## Methods
- `get_id()`: get the character identifier as string
- `get_data()`: try to get the `character data` - if none is found return `NULL`

---

# How to create a new character
1. Create a `QuestieCharacter` node
2. add a `CollisionShape2D `node as child
3. (Optional) add a `Sprite `node as child
4. Done