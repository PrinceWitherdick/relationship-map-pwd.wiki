# Labels and chips

Under each name there's room for a short **label**, such as *Iron Knight* or *Deceased*, and a row of small coloured **chips**, such as *Noble* or *Outcast*.

![The label bar open for Queen Ysolde: Queen of the Vale typed in the box, Italicize ticked, her Noble chip with Add chip beside it, the Above, Below, Left and Right choices with Below picked, and Save](images/labels-chips.webp)

## Giving someone a label

Rest the pointer on someone and click **Add a label** under their name. Clicking their name, or a label that's already there, does the same. A bar opens with a box to type in.

- **Enter** starts a new line, up to three. A long line wraps.
- A label can be up to 120 characters. Where it's cut short on the map, the portrait's tooltip shows it whole.
- **Italicize** sets the label in italics, or upright when it's off. A new label starts the way the last label saved on that map was set.
- An empty label takes the label away.

A label belongs to that person **on that map only**. The same character can be *Squire* on one map and *Deceased* on another, and the actor itself is never changed.

## Moving the name, label and chips

In the same bar, choose **Above**, **Below**, **Left** or **Right** to move someone's name, label and chips together to that side of their portrait. This helps on a busy map where lines run across the words. Group outlines and the map's edges move to make room.

## Saving or throwing away your changes

Everything you change in the bar (the words, the side, italics and chips) shows on the map as you make it, **for you alone**. Then:

- **Save**, or **Ctrl+Enter**, keeps it all for everyone as one undo step.
- **Escape**, the **×**, or clicking away puts everything back as it was.

## Chips

In the label bar, press **Add chip**.

- Pick a chip that's already been made. The list holds every chip used on any map you can see, so a chip made on one map can be worn on another.
- Or choose **New chip…** to make one. Give it a name (up to 24 letters), one of the eight map colours or **A colour of your own**, and an icon if you want one.

Click a chip in the bar to change it, or its **×** to take it off this person. Chips sit in up to two rows under the label. Any that don't fit show as **+N**, and the portrait's tooltip lists them all.

Changing or deleting a chip changes it on every map you can change that uses it. Deleting a chip asks first, and says how many other maps it's on.

### Your own icon

A chip can wear an image of your own instead of one of the built-in icons: a clan's sigil, a sect's mark or a house's crest.

In the chip form, type or paste the image's path in the box under the icons, such as `worlds/my-world/sigil.png`. Or press the image button beside the box to pick one in Foundry's file browser. (The button is there for anyone Foundry lets browse files. Anyone else can still paste a path.)

- The image is drawn as a silhouette in the chip's colour, like the built-in icons. A PNG, WebP or SVG with a **transparent background** works best. An image with no transparent background shows as a solid block, and the form warns you.
- The path has to be one every player can reach: a file in Foundry's data folder, or a web address. The form tells you when a path won't work, such as a file on your own computer, a path with backslashes, or an image that won't load, and it doesn't save it.
- An address on your table's own server, copied from the GM's browser, is kept as the file's path, so every player sees it.

## The Dead chip

A built-in **Dead** chip follows Foundry's own Dead status: the skull in the token HUD, or whatever your game system marks the defeated with.

- Someone added to a map while they're dead arrives wearing it.
- Marking them dead, or bringing them back, puts it on or takes it off on every map they're on.
- You can still take it off by hand.

Marking an unlinked token dead changes only that token, so it doesn't change the map.
