# FAQ

### Which game systems does it work with?

All of them. The module doesn't need or assume any system. The screenshots in this wiki were taken in a dnd5e world, using dnd5e's token art for the portraits.

### Which Foundry versions?

v13 and v14.

### I can't find my maps in the Journal sidebar.

That's on purpose. Collections are journal entries, but the module keeps them out of the sidebar list so they don't clutter it. Press **Relationship Maps** at the top of the Journal sidebar, then **Collections** on the map window's title bar to switch between them.

### A player says the map is empty, or they can't see it.

New maps start out hidden from players. The GM shows a map by pressing the eye at the right of the map tabs. See [Collections and maps](Collections-and-Maps#hiding-and-showing-a-map).

### A player can't make a collection.

Making a collection needs the **Trusted Player** role or higher, because it makes a journal entry. Once a collection exists, any player can add maps to it and draw on the maps they can see. See [Who can do what](Who-Can-Do-What).

### Where did the New person button go?

Since 1.3.3 it's in the **Add someone** window, at the left of its footer. When everyone is already on the map, **Add someone** goes straight to it. See [People](People#making-a-new-person).

### A player doesn't have the New person button.

**New person** follows Foundry's own **Create New Actors** permission. Give their role that permission in **Game Settings → Configure Permissions**.

### I don't have the Pop out button.

**Pop out** needs Foundry v14. Foundry v13 has no pop-out of its own. See [Pop out](Pop-Out).

### I don't have the Show on a Scene button.

It's hidden when the game canvas is turned off on your computer (**Disable Game Canvas** in Foundry's settings), since no Scene can be drawn there. See [Maps on Scenes](Maps-on-Scenes).

### A player can't go to a map's Scene.

Only the GM can make a map's Scene. Once it exists, players can go to it, unless the GM has made the Scene private. See [Maps on Scenes](Maps-on-Scenes#putting-a-map-on-a-scene).

### My saved picture has empty circles in it.

Those portraits' images couldn't be put in the picture: the file is gone or isn't a picture, or it's kept on a website that won't lend it. You're told how many were left out. See [Save a picture](Save-a-Picture#if-somethings-missing).

### My chip's own icon shows as a solid block.

The image has no transparent background, so the whole of it is filled with the chip's colour. Use a PNG, WebP or SVG with a transparent background. See [Labels and chips](Labels-and-Chips#your-own-icon).

### Can players see what's on a hidden map?

Not in the window. But hidden maps are hidden from view, not encrypted: like anything hidden in Foundry, a determined player with the browser console can still read them. Don't put anything on a hidden map that would spoil the game if it leaked.

### Does deleting a person from a map delete their actor?

No. Taking someone off a map, deleting a map, or deleting a whole collection never touches anybody's actor.

### What happens to a map if its actor is deleted?

The portrait stays on the map, marked as a deleted actor, so the lines around it still make sense. It keeps the latest name and picture the actor had. Its sheet can no longer be opened.

### Can I undo something another player did?

No. Undo only ever takes back your own changes on a map. See [Selecting and moving](Selecting-and-Moving#undo-and-redo).

### Two players moved the same person at once. Who wins?

Each change is saved as it's made, and the last one saved is what everyone sees. Changes to different people, lines or groups don't overwrite each other.

### Where do I report a bug?

On the [issue tracker](https://github.com/PrinceWitherdick/relationship-map-pwd/issues).
