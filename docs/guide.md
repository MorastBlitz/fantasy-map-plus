# User guide

English · [Deutsch](guide.de.md) · [Back to the README](../README.md)

- [Maps](#maps)
- [Toolbar](#toolbar)
- [Markers and regions](#markers-and-regions)
- [Sidebar](#sidebar)
- [Relations](#relations)
- [Local maps](#local-maps)
- [Layers](#layers)
- [Scale and distances](#scale-and-distances)
- [Links from notes](#links-from-notes)
- [Map previews](#map-previews)
- [Commands and settings](#commands-and-settings)
- [Moving from the original Fantasy Map](#moving-from-the-original-fantasy-map)
- [Troubleshooting](#troubleshooting)

"Place" in this guide means a marker or a region. The plugin itself calls both "feature".

## Maps

**Create:** choose **Create new map** from the map icon in the ribbon. **Browse** lists all PNG, JPEG and WebP images in your
vault. The first entry, **Browse for external image...**, copies an image from outside into your vault.

**Open:** choose **Open map**. Local maps are listed with an arrow and the name of the map they belong to.

**Delete:** choose **Delete map**. This also deletes all local maps below it and cannot be undone. The image files stay in your vault.

If you rename or move an image or a linked note inside Obsidian, the plugin updates its path.

## Toolbar

The toolbar is at the bottom right of the map, from top to bottom:

| Tool | Purpose |
| --- | --- |
| Set Scale | Calibrate the scale using two points |
| Measure Distance | Measure a route |
| Manage Layers | Add, rename and delete layers |
| Draw Marker | Place a marker |
| Draw Rectangle | Draw a rectangular region |
| Draw Polygon | Draw a region point by point; click the first point to close it |
| Edit shape vertices | Reshape regions, **not saved** |
| Move shapes | Move regions, **not saved** |
| Delete shapes | Remove places from the display, **not saved** |
| Zoom in, Zoom out | Change the zoom |

A second click on an active tool switches it off. The three tools marked "not saved" only change the display until the map is
reloaded. While one of them or a drawing tool is active, places cannot be selected.

## Markers and regions

There are two ways to add a marker: right-click the map and choose **Add marker here**, or use the toolbar. Regions are drawn with
the rectangle or polygon tool. A form then opens:

| Field | Meaning |
| --- | --- |
| Name | Required; shown on the map |
| Color | Color of the marker or region |
| Ring | Dashed ring around the place, with its own color and radius. The radius is in the unit of the scale, or in pixels without one. |
| Description | Short text below the name in the sidebar |
| Main note | Note whose content the sidebar shows |
| Additional notes | More notes, shown as links |
| Tags | Your own or from your vault |
| Relations | Connections to other places on this map |
| Local Map | A map that can be opened from this place |
| Layer | Layer the place belongs to |

To move a marker, simply drag it with the mouse. The new position is saved.

## Sidebar

Clicking a place opens the sidebar and dims all places not related to it. Clicking an empty spot on the map closes it.

- **Edit** opens the form again, **Delete** removes the place for good.
- **Relation** adds a relation.
- **Copy link** copies a link to this place for use in notes.
- **Open Local Map** appears if a local map is attached.
- **Open** next to the main note opens it. Clicking a tag searches your vault for it.

## Relations

Click **Relation** in the sidebar, choose the other place and enter a label if you like, such as "ally" or "trade route". When a
place is selected, its relations appear as arrows. The sidebar lists outgoing ones under **Relations** and incoming ones under
**Referenced by**. Click a name to jump there.

## Local maps

Open a place with **Edit** and choose **Link Local Map**. Under **New Map** you create a new one, under **Existing Map** you choose
one that does not belong to another map yet. Then save the place.

**Open Local Map** in the sidebar takes you there, and the button with the arrow at the top left takes you back. Local maps can
have local maps of their own.

## Layers

Every place belongs to a layer, for example "Cities", "Trade routes" or "Game master only". **Manage Layers** in the toolbar adds,
renames and deletes them. **Deleting a layer deletes all places on it.**

Use the layers icon at the top right to show or hide layers. All of them are visible again when the map is reloaded. To move a
place to another layer, open it with **Edit**.

## Scale and distances

1. Choose **Set Scale** and click two points whose distance you know.
2. Enter the distance and choose a unit: km, miles, m, ft or leagues.

A scale bar then appears at the bottom left and adapts to the zoom. With **Measure Distance** you click any number of points; the
map shows the length of each section and the total. Without a scale, distances are given in pixels.

## Links from notes

There are three ways to create a link:

- **From a place:** **Copy link** in the sidebar
- **From a map:** **Copy link to current map** from the map icon
- **While writing:** place the cursor in the note and choose **Insert link to map** from the map icon. Then pick a map and a place,
  or the whole map. Selected text becomes the link text.

The styles are:

| Style | Result |
| --- | --- |
| Text link | `[Capital](obsidian://…)` |
| Text link with icon | `[📍 Capital](obsidian://…)`, with 🗺️ for whole maps |
| Map preview | A code block, see below |

### Writing links by hand

```md
[The Capital](obsidian://fantasy-map?map=World&feature=Capital)
```

| Parameter | Meaning |
| --- | --- |
| `map` | Name or ID of the map, required |
| `feature` | Name or ID of the place, optional |
| `vault` | Name of the vault, optional; useful if you have several |

Upper and lower case do not matter. Write spaces as `%20`, for example `map=Northern%20Province`. If two maps or places have the
same name, the first one is used. Links created by the plugin contain IDs, so they still work after you rename something.

Links work in Reading view and in Live Preview. In source mode, hold Cmd (Mac) or Ctrl while clicking.

## Map previews

````md
```fantasy-map
map: World
feature: Capital
height: 250
view: full
```
````

| Line | Meaning |
| --- | --- |
| `map` | Name or ID of the map, required |
| `feature` | Name or ID of the place. Without it, the preview shows the whole map. |
| `height` | Height in pixels; otherwise the value from the settings is used |
| `view: full` | Shows the whole map and still highlights the place |

Clicking the preview opens the map. Spaces in names need no special treatment here.

## Commands and settings

All commands are in the command palette, where you can also assign shortcuts to them:

| Command | Purpose |
| --- | --- |
| Fantasy Map Plus: Open map | Choose and open a map |
| Fantasy Map Plus: Create new map | Create a map |
| Fantasy Map Plus: Delete map | Delete a map |
| Fantasy Map Plus: Insert link to map | Insert a link at the cursor |
| Fantasy Map Plus: Copy link to current map | Copy a link to the open map |

| Setting | Meaning | Default |
| --- | --- | --- |
| Link style | Style of new links, or ask each time | Ask each time |
| Preview height | Height of previews in pixels | 300 |
| About this plugin | Version and links to this guide, the project on GitHub and the license | |

## Moving from the original Fantasy Map

Both plugins use the same data format for maps, but they cannot be switched on at the same time.

1. Switch off **Fantasy Map** in the settings and quit Obsidian.
2. In your vault, copy `.obsidian/plugins/fantasy-map/data.json` to `.obsidian/plugins/fantasy-map-plus/data.json`. **This replaces
   any maps you have already created in Fantasy Map Plus.**
3. Start Obsidian and switch on **Fantasy Map Plus**.

Keep the old file until you have checked your maps.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| "Map image not found" | The image was moved or deleted outside Obsidian. Choose it again with **Browse for image…**; your places are kept. |
| "Map … not found" or "Feature … not found" | The name in the link is wrong, or the map or place was renamed or deleted. Copy the link again. |
| "Note not found" in the sidebar | The linked note no longer exists at this path. Choose it again with **Edit**. |
| A region is back in its old shape | Changes with the toolbar tools are not saved, see [Toolbar](#toolbar). |
| A link does nothing in source mode | Hold Cmd or Ctrl while clicking. |
