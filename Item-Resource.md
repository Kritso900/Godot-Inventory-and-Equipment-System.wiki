The item resource holds all the item's data such as its name, image, and stats.
The item resource has certain variables that are specific to a style of inventory, these can be either ignored or deleted depending on how you utilise this project.

### itemUiImage
The image that will be used in most places, it is recommended to use a standardised size throughout the project to ensure proper scaling. By default, the project uses a 128x128 sprite.

***

### itemUiImageGrid
The image that will be used inside the grid inventory, by default each grid square is 64x64.
***
### itemName
The name of the item, this will be displayed inside the inventory
***
### itemTooltip
A short description that will be displayed for the item
***

### itemType
The item's type, as defined by GLOBALS, can be used for equip requirements or filtering which items are shown.

***
### itemDragDropGridSize
Size of the item in the drag drop grid, the project comes with example 1x1, 1x2, and 2x3 items.
***
### tabListShowStats
When equiping an item in the Tab List inventory, this decides if the item will show its tooltip or variables such as exampleInt and exampleFloat.
***
### exampleInt
An example int to make future implementation easier, could be used for value, item rarity, etc
***
### exampleFloat
An example float to make future implementation easier, could be used for damage, weight, etc
***
### exampleBool
An example boolean to make future implementation easier, could be used for item unlocked state, if it's a key item, etc
***
### isItemUsable
If true the item can be used as a consumable in the inventory
***
### isKeyItem
If true then all drop/leave/destroy commands will be disabled, ensuring it stays in the player's inventory