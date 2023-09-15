# Item Tag Component
`Questie Tag` is an object that assists developers in identifying an object created through the object creation editor after compilation.

## Properties
- **item**: This property provides a list containing all objects compiled using the game object creation editor.

## Methods
- `get_item_id`: return the item identifier 
- `get_data`: Retrieve Data from Ittems Database for the Specified Item

> The following methods serve as wrappers for all operations that can already be performed using the object's data:

- `get_display_name`: Returns the name of the object.
- `get_icon`: Returns the icon of the object.
- `get_icon_path`: Returns the complete path from the res:// directory for the icon.
- `get_description`: Provides the description of the object.
- `get_is_unique`: If it returns TRUE, then it's a unique object.
- `get_min_damage`: Returns the minimum damage value provided by the object.
- `get_max_damage`: Returns the maximum damage value provided by the object.
- `get_min_defense`: Returns the minimum defense value provided by the object.
- `get_min_healing`: Returns the minimum healing value provided by the object.
- `get_max_healing`: Returns the maximum healing value provided by the object.
- `get_sell_price`: Returns the selling price of the object.
- `get_purchase_price`: Returns the purchase price of the object through a vendor.
- `interact`: Sends a signal that communicates to quests that an interaction with this object has occurred.

# Example Usage
```
# get the item tag
var item_id = questie_item.get_item_id()
var item_data = questie_item.get_data()
```
