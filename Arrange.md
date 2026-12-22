# Arrange

**Arrange** lays a map out for you. The lines pull the people they join together, while everyone pushes everyone else away, until the map settles. It works the way a graph view in a notes app lays itself out.

![The Court laid out by Arrange: the people pulled together by their lines, and the Arrange bar at the top right with the Pull dial at 100%, Put back and Keep](images/arrange.webp)

## Using it

Press **Arrange** under the map. On a map's Scene, it's in the Scene controls and in **Map tools** (see [Maps on Scenes](Maps-on-Scenes)).

The map comes to rest in about three seconds. Until you press **Keep**, it moves people **on your screen only**. Nothing is saved, and nobody else at the table sees it.

While it runs:

- **Drag anyone** and the rest follow.
- **Pan and zoom** as usual. The layout stays put.

A small bar over the map holds the rest:

| Control | What it does |
|---|---|
| **Pull** dial | How hard each line pulls its two people together, from 0% to 200%. Less spreads the map out, to about twice as wide at 0%. More draws close friends close. Press **−** or **+** to step it, or click the percentage to put it back to 100%. |
| **Put back** | Stops arranging and returns everyone to where they were. Nothing is saved. |
| **Keep** | Saves where everyone now stands, for the whole table, as one undo step. |

Pressing **Arrange** again does the same as **Put back**.

## How it lays the map out

- Members of a group are drawn towards each other. Nobody ends up inside the outline of a group they're not in, though groups that share people may still overlap.
- Faces never end up on top of one another.
- People with no lines at all are drawn in to just round the map, rather than left far out at its edge. A higher Pull draws them in with everyone else.
- Up to a Pull of 120%, two people joined by a line are kept far enough apart for the words on it to show whole. Above that, everyone is drawn closer still and the words start to be cut short, with the whole caption in the line's tooltip. A very long caption (about 60 characters or more) is cut short at any Pull.
- The map is laid out in what you can see of it when you press **Arrange**, so the people it moves stay on screen. In the map window, that's what the window shows. On a map's Scene, it's the part of the canvas clear of Foundry's controls, sidebar and hotbar. A map too big for that spills past its edges rather than being crushed into it. Stepping the Pull lays it out again in what you can see then.
- With reduced motion turned on in your system, the map jumps straight to where it settles.

## While Arrange is on

- **Undo and Redo wait** until you press **Put back** or **Keep**. So do resizing a group and sliding a line's words, which would otherwise be worked out on your layout and saved for everyone.
- Someone **another player moves** in the meantime stays where they put them, and **Keep** leaves them there.
- If **Keep** can't be saved, Arrange stays on with your layout so you can try again.
