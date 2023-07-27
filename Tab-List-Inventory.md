When opening this scene, it will create some debug items to interact with.
While in the inventory screen, you can right-click on items to open a context menu and drop them

### TL_Inventory Controller
This script controls the inventory, changing item type displayed by TL_Item List Container, equipment management, stat display, as well as switching between the inventory and equipment screen.

### TL_Item List Container
This script controls the list of TL_Item nodes that is used to display and interact with the inventory

### TL_Item, TL_Item-Text, TL_Item-Stats
This script is used as a base for all items used in the tab list inventory, the stats variant is used when displaying an equip-able item that should display its stats, the text variant is used in all cases where TL_Item-Stats isn't

### TL_Equip Item Slot
This script is used for the equipment slots in the tab list inventory