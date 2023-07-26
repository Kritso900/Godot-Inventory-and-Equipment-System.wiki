In the example scene, use the left, right, and down arrow keys to create items.
Click on items to pick them up and click again to place them.
Place and pickup items from the equipment slots to equip/unequip them.

### DD_Inventory Controller
This script is autoloaded, allowing it to be accessed from any script, if using the Tab List inventory then disable this Autoload.
It controls the movement of DD_GridItems on the grid of the drag drop inventory.

### DD_Grid Controller
This script is used for the grid of the drag drop inventory.
It controls the hover panel that displays if the item can be placed in the hovered location, it also controls creating items.
Multiple can exist in one scene, allowing for additional storages

### DD_Grid Tile
This script is attached to each tile that makes up the grid of DD_Grid Controller.
It displays debug information, making the grid's workings clear.

### DD_Grid Item
This script is used for the items in the grid inventory, they can be moved and equipped with the mouse.

### DD_Equip Slot
This script is attached to the equip slots, when an item is equipped or unequipped its DD_Grid Item is destroyed / created.

### DD_Player Stats
This script controls the stat panel, which displays stats affected by the currently equipped items.