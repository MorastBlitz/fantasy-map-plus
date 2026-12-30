# Anleitung

[English](guide.md) · Deutsch · [Zurück zur README](../README.de.md)

- [Karten](#karten)
- [Werkzeugleiste](#werkzeugleiste)
- [Marker und Gebiete](#marker-und-gebiete)
- [Seitenleiste](#seitenleiste)
- [Beziehungen](#beziehungen)
- [Lokale Karten](#lokale-karten)
- [Ebenen](#ebenen)
- [Maßstab und Entfernungen](#maßstab-und-entfernungen)
- [Links aus Notizen](#links-aus-notizen)
- [Kartenvorschau](#kartenvorschau)
- [Befehle und Einstellungen](#befehle-und-einstellungen)
- [Umstieg vom ursprünglichen Fantasy Map](#umstieg-vom-ursprünglichen-fantasy-map)
- [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

„Ort“ steht in dieser Anleitung für einen Marker oder ein Gebiet. Das Plugin selbst nennt beides „feature“.

## Karten

**Anlegen:** Am Kartensymbol in der linken Leiste **Create new map** wählen. **Browse** listet alle PNG-, JPEG- und WebP-Bilder in
deinem Vault auf. Der erste Eintrag, **Browse for external image...**, kopiert ein Bild von außerhalb in den Vault.

**Öffnen:** **Open map** wählen. Lokale Karten stehen dort mit einem Pfeil und dem Namen der Karte, zu der sie gehören.

**Löschen:** **Delete map** wählen. Das löscht auch alle lokalen Karten darunter und lässt sich nicht rückgängig machen. Die
Bilddateien bleiben im Vault.

Wenn du ein Bild oder eine verknüpfte Notiz in Obsidian umbenennst oder verschiebst, passt das Plugin den Pfad an.

## Werkzeugleiste

Die Werkzeugleiste liegt unten rechts auf der Karte, von oben nach unten:

| Werkzeug | Zweck |
| --- | --- |
| Set Scale | Maßstab mit zwei Punkten einmessen |
| Measure Distance | Eine Strecke messen |
| Manage Layers | Ebenen anlegen, umbenennen und löschen |
| Draw Marker | Einen Marker setzen |
| Draw Rectangle | Ein rechteckiges Gebiet zeichnen |
| Draw Polygon | Ein Gebiet Punkt für Punkt zeichnen; ein Klick auf den ersten Punkt schließt es |
| Edit shape vertices | Gebiete umformen, **wird nicht gespeichert** |
| Move shapes | Gebiete verschieben, **wird nicht gespeichert** |
| Delete shapes | Orte aus der Anzeige entfernen, **wird nicht gespeichert** |
| Zoom in, Zoom out | Vergrößern und verkleinern |

Ein zweiter Klick auf ein aktives Werkzeug schaltet es aus. Die drei Werkzeuge mit „wird nicht gespeichert“ ändern nur die
Anzeige, bis die Karte neu geladen wird. Solange eines davon oder ein Zeichenwerkzeug aktiv ist, lassen sich keine Orte auswählen.

## Marker und Gebiete

Einen Marker setzt du per Rechtsklick auf die Karte mit **Add marker here** oder über die Werkzeugleiste. Gebiete zeichnest du mit
dem Rechteck- oder dem Polygonwerkzeug. Danach öffnet sich ein Formular:

| Feld | Bedeutung |
| --- | --- |
| Name | Pflichtfeld; steht auf der Karte |
| Color | Farbe des Markers oder Gebiets |
| Ring | Gestrichelter Ring um den Ort mit eigener Farbe und eigenem Radius. Der Radius gilt in der Einheit des Maßstabs, ohne Maßstab in Pixeln. |
| Description | Kurzer Text unter dem Namen in der Seitenleiste |
| Main note | Notiz, deren Inhalt die Seitenleiste zeigt |
| Additional notes | Weitere Notizen, als Links angezeigt |
| Tags | Eigene oder aus deinem Vault |
| Relations | Verbindungen zu anderen Orten auf dieser Karte |
| Local Map | Eine Karte, die sich von diesem Ort aus öffnen lässt |
| Layer | Ebene, zu der der Ort gehört |

Einen Marker verschiebst du, indem du ihn einfach mit der Maus ziehst. Die neue Position wird gespeichert.

## Seitenleiste

Ein Klick auf einen Ort öffnet die Seitenleiste und blendet alle Orte ab, die nichts mit ihm zu tun haben. Ein Klick auf eine freie
Stelle der Karte schließt sie wieder.

- **Edit** öffnet das Formular noch einmal, **Delete** löscht den Ort endgültig.
- **Relation** fügt eine Beziehung hinzu.
- **Copy link** kopiert einen Link zu diesem Ort für deine Notizen.
- **Open Local Map** erscheint, wenn eine lokale Karte angehängt ist.
- **Open** neben der Hauptnotiz öffnet sie. Ein Klick auf einen Tag sucht im Vault danach.

## Beziehungen

In der Seitenleiste auf **Relation** klicken, den anderen Ort wählen und auf Wunsch eine Beschriftung eingeben, etwa „verbündet“
oder „Handelsweg“. Ist ein Ort ausgewählt, erscheinen seine Beziehungen als Pfeile. Die Seitenleiste führt ausgehende unter
**Relations** auf und eingehende unter **Referenced by**. Ein Klick auf einen Namen springt dorthin.

## Lokale Karten

Einen Ort mit **Edit** öffnen und **Link Local Map** wählen. Unter **New Map** legst du eine neue Karte an, unter **Existing Map**
wählst du eine, die noch zu keiner anderen Karte gehört. Danach den Ort speichern.

**Open Local Map** in der Seitenleiste bringt dich hin, der Knopf mit dem Pfeil oben links wieder zurück. Lokale Karten können
selbst wieder lokale Karten haben.

## Ebenen

Jeder Ort gehört zu einer Ebene, zum Beispiel „Städte“, „Handelswege“ oder „Nur Spielleitung“. **Manage Layers** in der
Werkzeugleiste legt sie an, benennt sie um und löscht sie. **Mit einer Ebene werden alle Orte darauf gelöscht.**

Über das Ebenensymbol oben rechts blendest du Ebenen ein und aus. Beim nächsten Laden der Karte sind wieder alle sichtbar. Um einen
Ort auf eine andere Ebene zu legen, öffnest du ihn mit **Edit**.

## Maßstab und Entfernungen

1. **Set Scale** wählen und zwei Punkte anklicken, deren Entfernung du kennst.
2. Die Entfernung eingeben und eine Einheit wählen: km, miles (Meilen), m, ft (Fuß) oder leagues (Wegstunden).

Unten links erscheint dann eine Maßstabsleiste, die sich dem Zoom anpasst. Mit **Measure Distance** klickst du beliebig viele
Punkte an; die Karte zeigt die Länge jedes Abschnitts und die Summe. Ohne Maßstab werden Entfernungen in Pixeln angegeben.

## Links aus Notizen

Einen Link bekommst du auf drei Wegen:

- **Von einem Ort:** **Copy link** in der Seitenleiste
- **Von einer Karte:** **Copy link to current map** am Kartensymbol
- **Beim Schreiben:** den Cursor in die Notiz setzen und am Kartensymbol **Insert link to map** wählen. Dann eine Karte und einen
  Ort aussuchen oder die ganze Karte. Markierter Text wird zum Linktext.

Es gibt diese Linkarten:

| Linkart | Ergebnis |
| --- | --- |
| Text link | `[Hauptstadt](obsidian://…)` |
| Text link with icon | `[📍 Hauptstadt](obsidian://…)`, bei ganzen Karten mit 🗺️ |
| Map preview | Ein Codeblock, siehe unten |

### Links von Hand schreiben

```md
[Die Hauptstadt](obsidian://fantasy-map?map=Welt&feature=Hauptstadt)
```

| Parameter | Bedeutung |
| --- | --- |
| `map` | Name oder ID der Karte, Pflicht |
| `feature` | Name oder ID des Ortes, optional |
| `vault` | Name des Vaults, optional; nützlich, wenn du mehrere hast |

Groß- und Kleinschreibung spielt keine Rolle. Leerzeichen schreibst du als `%20`, zum Beispiel `map=Ferner%20Norden`. Heißen zwei
Karten oder Orte gleich, gilt der erste Treffer. Vom Plugin erzeugte Links enthalten IDs und funktionieren deshalb auch nach dem
Umbenennen.

Links funktionieren in der Leseansicht und in der Live-Vorschau. Im Quellmodus beim Klicken Cmd (Mac) oder Strg gedrückt halten.

## Kartenvorschau

````md
```fantasy-map
map: Welt
feature: Hauptstadt
height: 250
view: full
```
````

| Zeile | Bedeutung |
| --- | --- |
| `map` | Name oder ID der Karte, Pflicht |
| `feature` | Name oder ID des Ortes. Ohne diese Zeile zeigt die Vorschau die ganze Karte. |
| `height` | Höhe in Pixeln; sonst gilt der Wert aus den Einstellungen |
| `view: full` | Zeigt die ganze Karte und hebt den Ort trotzdem hervor |

Ein Klick auf die Vorschau öffnet die Karte. Leerzeichen in Namen sind hier ohne Weiteres möglich.

## Befehle und Einstellungen

Alle Befehle stehen in der Befehlspalette; dort kannst du ihnen auch Tastenkürzel geben:

| Befehl | Zweck |
| --- | --- |
| Fantasy Map Plus: Open map | Eine Karte auswählen und öffnen |
| Fantasy Map Plus: Create new map | Eine Karte anlegen |
| Fantasy Map Plus: Delete map | Eine Karte löschen |
| Fantasy Map Plus: Insert link to map | Einen Link an der Cursorposition einfügen |
| Fantasy Map Plus: Copy link to current map | Einen Link zur offenen Karte kopieren |

| Einstellung | Bedeutung | Vorgabe |
| --- | --- | --- |
| Link style | Art neuer Links oder jedes Mal fragen | Ask each time |
| Preview height | Höhe der Vorschau in Pixeln | 300 |
| About this plugin | Version und Links zur englischen Anleitung, zum Projekt auf GitHub und zur Lizenz | |

## Umstieg vom ursprünglichen Fantasy Map

Beide Plugins speichern Karten im selben Format, lassen sich aber nicht gleichzeitig einschalten.

1. **Fantasy Map** in den Einstellungen ausschalten und Obsidian beenden.
2. Im Vault `.obsidian/plugins/fantasy-map/data.json` nach `.obsidian/plugins/fantasy-map-plus/data.json` kopieren. **Das ersetzt
   Karten, die du in Fantasy Map Plus schon angelegt hast.**
3. Obsidian starten und **Fantasy Map Plus** einschalten.

Behalte die alte Datei, bis du deine Karten geprüft hast.

## Wenn etwas nicht klappt

| Problem | Lösung |
| --- | --- |
| „Map image not found“ | Das Bild wurde außerhalb von Obsidian verschoben oder gelöscht. Mit **Browse for image…** neu auswählen; deine Orte bleiben erhalten. |
| „Map … not found“ oder „Feature … not found“ | Der Name im Link stimmt nicht, oder Karte oder Ort wurde umbenannt oder gelöscht. Den Link neu kopieren. |
| „Note not found“ in der Seitenleiste | Die verknüpfte Notiz gibt es unter diesem Pfad nicht mehr. Mit **Edit** neu auswählen. |
| Ein Gebiet hat wieder seine alte Form | Änderungen mit den Werkzeugen der Leiste werden nicht gespeichert, siehe [Werkzeugleiste](#werkzeugleiste). |
| Ein Link tut im Quellmodus nichts | Beim Klicken Cmd oder Strg gedrückt halten. |
