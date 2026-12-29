# Fantasy Map Plus

[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

English · [Deutsch](README.de.md)

An [Obsidian](https://obsidian.md) plugin that turns any image in your vault into an interactive campaign map, with markers,
regions and links in both directions: from the map to your notes and from your notes to the map.

<img src="docs/showcase.png" width="100%" alt="Screenshot of a hand-drawn fantasy map in Obsidian: the region Duchy of Karador is selected, arrows labeled enemy and vassal connect it to three markers, and the sidebar on the left shows its note, tags and relations">

<sub>A selected region with its note, tags and relations. The screenshot comes from the original plugin; the sidebar now also has a "Copy link" button.</sub>

This is a fork of [Fantasy Map](https://github.com/sotirangelo/obsidian-fantasy-map) by sotirangelo. **Fantasy Map Plus adds the
links from notes to maps**, including map previews inside a note.

## What it does

- **Maps** from any PNG, JPEG or WebP image: worlds, cities, dungeons
- **Markers and regions** with color, description, notes, tags and an optional ring around them
- **Relations** between places, drawn as labeled arrows
- **Local maps**: attach a city map to a marker on the world map, open it from there and go back up
- **Layers** to group places and show or hide them
- **Scale and distances**: calibrate once, then measure routes over several points

### New in Fantasy Map Plus

- **Links from notes** that open a map and select a place, in Reading view and while editing
- **Map previews** in a note: a clickable excerpt with the place highlighted
- **Three link styles**, set once or chosen each time
- **A menu on the ribbon icon** with all functions, and a settings page

## What you need

| | |
| --- | --- |
| **Obsidian** | Version 1.12.4 or later |
| **A map** | An image file; it can be in your vault already or be imported when you create the map |

The plugin's interface is in English.

## Installing

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/MorastBlitz/fantasy-map-plus/releases/latest).
2. In your vault, create the folder `.obsidian/plugins/fantasy-map-plus` and put the three files into it. `.obsidian` is a hidden
   folder; on a Mac, Cmd+Shift+. shows it in Finder.
3. Restart Obsidian and switch on **Fantasy Map Plus** under Settings > Community plugins.

To update, replace the three files. Your maps are in `data.json` in the same folder, so leave that file alone.

**Already using the original Fantasy Map?** Switch it off first; the two cannot run at the same time. The
[user guide](docs/guide.md#moving-from-the-original-fantasy-map) explains how to bring your maps along.

## Your first map

1. Click the map icon in the ribbon on the left and choose **Create new map**.
2. Enter a name and pick an image with **Browse**.
3. Right-click a place on the map and choose **Add marker here**. The first time, the plugin asks for the name of a layer.
4. Fill in the name, link a note if you like, and save.
5. Click the marker, then **Copy link** in the sidebar, and paste the link into any note.

Everything else is in the **[user guide](docs/guide.md)**.

## Links and previews in notes

A link opens the map, selects the place and moves the map to it. Names work as well as IDs, so you can write links by hand:

```md
[The Capital](obsidian://fantasy-map?map=World&feature=Capital)
```

A preview is a code block:

````md
```fantasy-map
map: World
feature: Capital
```
````

## Your data

Maps, places and settings are stored in `.obsidian/plugins/fantasy-map-plus/data.json` in your vault, and the images stay where
they are. Back up this file along with your notes. The plugin sends nothing over the network.

## Known limits

- **Changes to regions with the toolbar are not saved.** Reshaping, moving or deleting with the three tools below the divider only
  lasts until the map is reloaded. To delete for good, use **Delete** in the sidebar; to change a shape, draw it again. Dragging
  markers is saved.
- Relations only connect places on the same map.
- One map is open at a time; opening another replaces it in the same tab.

## Development

To build the plugin yourself, you need [Git](https://git-scm.com) and [Node.js](https://nodejs.org) 22:

```sh
git clone https://github.com/MorastBlitz/fantasy-map-plus && cd fantasy-map-plus
npx pnpm@11.5.0 install --frozen-lockfile
npx pnpm@11.5.0 build
```

This creates `main.js` and `styles.css` in the project folder.

| Command | Purpose |
| --- | --- |
| `npx pnpm@11.5.0 dev` | Build and rebuild on every change |
| `npx pnpm@11.5.0 build` | Build for use |
| `npx pnpm@11.5.0 typecheck` | Check types |
| `npx pnpm@11.5.0 lint` | Check code style |

| Folder | Contents |
| --- | --- |
| `src/map/` | Map view, layers, places, scale and measuring |
| `src/modals/`, `src/components/` | Dialogs, toolbar and sidebar (Svelte) |
| `src/links.ts`, `src/editorLinks.ts`, `src/preview.ts` | Links and previews in notes |
| `src/schemas.ts` | Format of the stored data |

## Credits

- [Fantasy Map](https://github.com/sotirangelo/obsidian-fantasy-map) by sotirangelo (MIT) is the plugin this one is based on.
- [Leaflet](https://leafletjs.com) (BSD-2-Clause) displays the map, [Leaflet-Geoman](https://github.com/geoman-io/leaflet-geoman) (MIT) provides the drawing tools.
- [Svelte](https://svelte.dev) (MIT) and [Valibot](https://valibot.dev) (MIT) are used for the interface and for checking the stored data.

## License

[MIT License](LICENSE), for the original plugin as well as for the additions. The license does not cover your map images: if you
share maps made by others, their terms apply. Fantasy Map Plus is a community project and not affiliated with Obsidian.
