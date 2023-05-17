# Function
Trigger entity used to create a keydoor in Quake2.

# Process
* If the activator does not have the item in their inventory, it will prompt the player they need the item required and play a fail sound.
  * **Lazarus** implements a new parameter, **key_message**, which prints a custom message to the screen if failed.
* If in coop mode, strip the item from *every* client in the server.
  * `TBA power cube hack`

# Parameters
* **item**: the name of an inventory item (usually a key) that needs to be in the activator's inventory to activate [[G_UseTargets]]. **The ent will not work and throw an error if this field is not set or is not found by [[FindItemByClassname]].**
* **target**: the targetname of the ent that is set to be activated by this trigger. **The ent will not work and throw an error if this is not set.**