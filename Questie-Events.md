# Questie Events
This class **must be added to the game scene** as a child of the root node, at the same level as `QuestieClass`, as it contains the events for the proper functioning of game quests when using the `Quest Editor`.

> The events in this class are not called automatically; therefore, it is up to the developer to implement them when required.

## Events
- `kill(character_id: **String**, is_player: **bool**)`: called to notify that a character has been killed
- `talk(character_id: **String**)`: called to notify the talk action to the quest system
- `interact_item(item_id: **String**)`: called to notify the item interaction to the quest system
- `interact_character(character_id: **String**)`: called to notify a character interaction to the quest system

# Example
```
# check if enemy is killed
var killed = health == 0
if not killed: continue

# call kill event to notify kill quest
var questie_events = get_node("../QuestieEvents)
var character_id = get_id()
questie_events.connect("kill", character_id, is_player)

# free character
queue_free()
```