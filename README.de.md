# Fantasy Map Plus

[![MIT-Lizenz](https://img.shields.io/badge/Lizenz-MIT-blue)](LICENSE)

[English](README.md) · Deutsch

Ein Plugin für [Obsidian](https://obsidian.md), das aus jedem Bild in deinem Vault eine interaktive Kampagnenkarte macht, mit
Markern, Gebieten und Links in beide Richtungen: von der Karte zu deinen Notizen und von den Notizen zur Karte.

<img src="docs/showcase.png" width="100%" alt="Bildschirmfoto einer handgezeichneten Fantasykarte in Obsidian: Das Gebiet Duchy of Karador ist ausgewählt, Pfeile mit den Beschriftungen enemy und vassal verbinden es mit drei Markern, links zeigt die Seitenleiste Notiz, Tags und Beziehungen">

<sub>Ein ausgewähltes Gebiet mit Notiz, Tags und Beziehungen. Das Bild stammt vom ursprünglichen Plugin; inzwischen gibt es in der Seitenleiste zusätzlich den Knopf „Copy link“.</sub>

Dies ist ein Fork von [Fantasy Map](https://github.com/sotirangelo/obsidian-fantasy-map) von sotirangelo. **Neu in Fantasy Map
Plus sind die Links von Notizen zu Karten**, samt Kartenvorschau direkt in der Notiz.

## Was es kann

- **Karten** aus jedem PNG-, JPEG- oder WebP-Bild: Welten, Städte, Dungeons
- **Marker und Gebiete** mit Farbe, Beschreibung, Notizen, Tags und auf Wunsch einem Ring darum
- **Beziehungen** zwischen Orten, gezeichnet als beschriftete Pfeile
- **Lokale Karten**: einen Stadtplan an einen Marker der Weltkarte hängen, von dort öffnen und wieder zurückgehen
- **Ebenen**, um Orte zu gruppieren und ein- oder auszublenden
- **Maßstab und Entfernungen**: einmal einmessen, dann Strecken über mehrere Punkte messen

### Neu in Fantasy Map Plus

- **Links aus Notizen**, die eine Karte öffnen und einen Ort auswählen, in der Leseansicht und beim Bearbeiten
- **Kartenvorschau** in der Notiz: ein anklickbarer Ausschnitt mit hervorgehobenem Ort
- **Drei Linkarten**, fest eingestellt oder jedes Mal gewählt
- **Ein Menü am Kartensymbol** mit allen Funktionen und eine Einstellungsseite

## Was du brauchst

| | |
| --- | --- |
| **Obsidian** | Version 1.12.4 oder neuer |
| **Eine Karte** | Eine Bilddatei; sie kann schon im Vault liegen oder beim Anlegen der Karte importiert werden |

Die Oberfläche des Plugins ist auf Englisch. Diese Anleitung nennt die Knöpfe deshalb mit ihrem englischen Namen.

## Installieren

1. `main.js`, `manifest.json` und `styles.css` aus dem [neuesten Release](https://github.com/MorastBlitz/fantasy-map-plus/releases/latest) herunterladen.
2. Im Vault den Ordner `.obsidian/plugins/fantasy-map-plus` anlegen und die drei Dateien hineinlegen. `.obsidian` ist ein
   versteckter Ordner; auf dem Mac blendet ihn Cmd+Umschalt+. im Finder ein.
3. Obsidian neu starten und **Fantasy Map Plus** in den Einstellungen unter „Community-Plugins“ einschalten.

Zum Aktualisieren ersetzt du die drei Dateien. Deine Karten liegen im selben Ordner in `data.json`, diese Datei also nicht anfassen.

**Du nutzt schon das ursprüngliche Fantasy Map?** Schalte es vorher aus; beide zusammen laufen nicht. Wie du deine Karten
mitnimmst, steht in der [Anleitung](docs/guide.de.md#umstieg-vom-ursprünglichen-fantasy-map).

## Deine erste Karte

1. Links in der Leiste auf das Kartensymbol klicken und **Create new map** wählen.
2. Einen Namen eingeben und mit **Browse** ein Bild aussuchen.
3. Mit der rechten Maustaste auf einen Ort klicken und **Add marker here** wählen. Beim ersten Mal fragt das Plugin nach dem Namen einer Ebene.
4. Den Namen eintragen, auf Wunsch eine Notiz verknüpfen und speichern.
5. Den Marker anklicken, in der Seitenleiste **Copy link** wählen und den Link in eine beliebige Notiz einfügen.

Alles Weitere steht in der **[Anleitung](docs/guide.de.md)**.

## Links und Vorschauen in Notizen

Ein Link öffnet die Karte, wählt den Ort aus und verschiebt die Karte dorthin. Namen gehen genauso wie IDs, du kannst Links also
auch von Hand schreiben:

```md
[Die Hauptstadt](obsidian://fantasy-map?map=Welt&feature=Hauptstadt)
```

Eine Vorschau ist ein Codeblock:

````md
```fantasy-map
map: Welt
feature: Hauptstadt
```
````

## Deine Daten

Karten, Orte und Einstellungen liegen in deinem Vault in `.obsidian/plugins/fantasy-map-plus/data.json`, die Bilder bleiben, wo
sie sind. Sichere diese Datei zusammen mit deinen Notizen. Das Plugin sendet nichts ins Netz.

## Bekannte Grenzen

- **Änderungen an Gebieten über die Werkzeugleiste werden nicht gespeichert.** Umformen, Verschieben und Löschen mit den drei
  Werkzeugen unter dem Trennstrich halten nur, bis die Karte neu geladen wird. Endgültig löschst du mit **Delete** in der
  Seitenleiste; für eine andere Form zeichnest du das Gebiet neu. Das Ziehen von Markern wird gespeichert.
- Beziehungen verbinden nur Orte auf derselben Karte.
- Es ist immer nur eine Karte offen; eine andere ersetzt sie im selben Tab.

## Entwicklung

Zum Selberbauen brauchst du [Git](https://git-scm.com) und [Node.js](https://nodejs.org) 22:

```sh
git clone https://github.com/MorastBlitz/fantasy-map-plus && cd fantasy-map-plus
npx pnpm@11.5.0 install --frozen-lockfile
npx pnpm@11.5.0 build
```

Danach liegen `main.js` und `styles.css` im Projektordner.

| Befehl | Zweck |
| --- | --- |
| `npx pnpm@11.5.0 dev` | Bauen und bei jeder Änderung neu bauen |
| `npx pnpm@11.5.0 build` | Bauen für den Einsatz |
| `npx pnpm@11.5.0 typecheck` | Typen prüfen |
| `npx pnpm@11.5.0 lint` | Codestil prüfen |

| Ordner | Inhalt |
| --- | --- |
| `src/map/` | Kartenansicht, Ebenen, Orte, Maßstab und Messen |
| `src/modals/`, `src/components/` | Dialoge, Werkzeugleiste und Seitenleiste (Svelte) |
| `src/links.ts`, `src/editorLinks.ts`, `src/preview.ts` | Links und Vorschauen in Notizen |
| `src/schemas.ts` | Format der gespeicherten Daten |

## Dank

- [Fantasy Map](https://github.com/sotirangelo/obsidian-fantasy-map) von sotirangelo (MIT) ist die Grundlage dieses Plugins.
- [Leaflet](https://leafletjs.com) (BSD-2-Clause) zeigt die Karte an, [Leaflet-Geoman](https://github.com/geoman-io/leaflet-geoman) (MIT) liefert die Zeichenwerkzeuge.
- [Svelte](https://svelte.dev) (MIT) und [Valibot](https://valibot.dev) (MIT) stecken in der Oberfläche und in der Prüfung der gespeicherten Daten.

## Lizenz

[MIT-Lizenz](LICENSE), für das ursprüngliche Plugin ebenso wie für die Ergänzungen. Deine Kartenbilder fallen nicht darunter: Wenn
du Karten anderer weitergibst, gelten deren Bedingungen. Fantasy Map Plus ist ein Community-Projekt ohne Verbindung zu Obsidian.
