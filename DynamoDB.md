This simply describes the data structure of the inventory. You can use `this.attributes` to access the entire database object. There are different objects within this high level object. Right now, there are the following objects: 'items', 'reagents', 'plates', 'reminders'.
### Items
This object stores all items. It is a simple key:value mapping where the key is a string storing the item name and the value is a float that stores how many of the item are in the inventory.
### Reagents
This object stores all reagents. It is a simple key:value mapping where the key is a string storing the reagent name and the value is a float that stores how much of the item is in the inventory. Currently stored and reported in mL.
### Plates
This object stores all plates. Each plate contains an array objects of form `{"reagent": string, "amount": float}` where the string is the reagent name and the float is the amount placed (in mL). If the user adds another reagent to the plate, a new object is pushed to the array, even if the reagent is already in the plate. If the plate is labeled, the object will contain a name key which maps to a color value.
### Reminders
This object stores all reminders. It is a simple key:value mapping where the key is either a string representing either a reagent or item and the value is the value below which a text will be send reminding the user to purchase more.