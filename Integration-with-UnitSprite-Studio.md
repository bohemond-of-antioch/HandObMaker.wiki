# Basic usage
1. Start UnitSprite Studio
1. Load a Spritesheet that supports items (Currently 0 and 1)
1. Select one of the secondary frames that represent the unit hodling an item
1. Click HandObMaker in the Item section (nothing happens at this time)
1. Start HandOb Maker
1. Load up a BigOb
1. Either click "Send" as needed or check the "Send Automatically" checkbox to send at every update
1. Adjust the HandOb options as needed, changes can be seen in the UnitSprite Studio
# Technical details
The applications use the Clipboard for inter process communication.
* Don't expect great performance
* Your clipboard is in danger of being cleared when using the integration. Beware!