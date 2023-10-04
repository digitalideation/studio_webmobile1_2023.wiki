- [Tileset](#tileset)
  - [Übung GPX Track über Mapbox Studio hochladen](#übung-gpx-track-über-mapbox-studio-hochladen)
- [Dataset](#dataset)
  - [Übung Dataset erstellen](#übung-dataset-erstellen)
  - [Heatmap Baumdichte](#heatmap-baumdichte)
  - [Custom Markers](#custom-markers)
  - [Track animieren](#track-animieren)
  - [GeoJSON Editor](#geojson-editor)
  - [3D Karten](#3d-karten)
  - [Terrain nach Höhe einfärben](#terrain-nach-höhe-einfärben)

# Tileset
Ein Tileset ist eine Sammlung von Raster- oder Vektordaten, die in ein einheitliches Gitter aus quadratischen Kacheln in 22 voreingestellten Zoomstufen aufgeteilt sind. <br/>
Wie man Tilesets erstellt:<br/>
Klickt auf Neues Tileset, um deinen Track hochzuladen. Mapbox rendert Vektorkacheln (Vector Tiles) aus deinen Daten, so dass du daraus Stile erstellen kannst.
Wie man Tilesets verwendet: <br/>
Sobald deine Vektorkacheln fertig sind, kannst du sie zu einem neuen oder bestehenden Stil hinzufügen. Öffne  zunächst deinen Stil im Stileditor. Als nächstes kannst du entweder eine neue Ebene mit diesem Tileset als Quelle erstellen, oder du kannst die Datenquelle einer bestehenden Ebene in dieses Tileset ändern. <br/>
Tilesets könnt ihr aus folgenden Dateiformaten erstellen: MBTiles-, KML-, GPX-, GeoJSON-, Shapefile- (gezippt), CSV-Datei oder GeoTIFF-Datei. Die Tracks aus Retrace sind GPX Dateien. Du kannst sie testweise in einem Editor öffnen, du wirst sehen, die Struktur ist die einer XML Datei.

## Übung GPX Track über Mapbox Studio hochladen
* Neues Tileset erstellen
* Lade einen gpx-Track hoch Bsp.: https://raw.githubusercontent.com/digitalideation/studio_webmobile1_2021/main/mapbox-standalone-examples/assets/Monstein.gpx
* Spur in Stil einbetten:
* Gehe zu Stil oder erstelle einen Stil
* Neue Ebene hinzufügen
* Quelle auswählen, Spur auswählen
* Linie als Typ wählen (der Standard ist Füllung)
* Zu Stil wechseln und Stil bearbeiten (Farbe, Blur, Strichdicke etc.)
Videotutorial: https://www.loom.com/share/09b000d7e6d34563ab3b72417c009213
* Eine Musterlösung für die Einbindung im Code gibt es [hier](https://github.com/digitalideation/studio_webmobile1_2023/tree/main/mapbox-solution), wobei das ganze Styling im Mapbox-Studio ist und hier nicht einsehbar ist.

# Dataset
Ein Dataset ist eine bearbeitbare Sammlung von GeoJSON-Features. Ihr könnt den Dataset-Editor von Mapbox Studio oder die Datasets-API, um Datasets zu erstellen und zu bearbeiten. Dabei könnt ihr selber zeichnen oder bestehende Sets importieren -> Datasets müssen in Tilesets exportiert werden, um im Stileditor gestaltet werden zu können.

## Übung Dataset erstellen
* Importiere einen Auszug aus dem Baumkataster der Stadt Zürich als GeoJSON (*). File: https://raw.githubusercontent.com/digitalideation/studio_webmobile1_2021/main/mapbox-standalone-examples/assets/gsz.baumkataster_baumstandorte.json <br/>
Nach dem Import kannst du jeden Punkt untersuchen und sehen, was dazu erfasst ist, z.Bsp. Pflanzjahr und Kronendurchmesser. 
* Aus dem Dataset machst du ein Tileset, Klick auf Dataset => Export to Tileset
* Erstelle einen neuen Blank Stil und eine neue Ebene, wähle die Bäume als Source
* Gehe auf Stil und wähle 'Stile across Data range' um die Grösse der Punkte abhängig vom Kronendurchmesser zu machen
* Wähle Color und 'Stile across Data range' um die Farbe der Punkte abhängig vom Kronendurchmesser zu machen
* Erstelle nochmals eine neue Ebene, wähle die Bäume als Source, diesmal wählst du "Symbol" als Type und erstellst einen Filter, um die Bäume, deren Durchmesser eine bestimmte Grösse überschreitet, mit einem Label zu versehen
* Überlege nun, welche Informationslayer du noch hinzufügen möchtest, um diese Karte als Zeichnung zu ergänzen (betrachte sie auch als Zeichnung, nicht nur als Information)

(*) Das gesamte File findest du hier, aber MapBox erlaubt pro Upload bis zu 5MB
https://www.stadt-zuerich.ch/geodaten/download/Baumkataster?format=10009
***

Mehr GeoJSON findest du hier:
* https://opendata.swiss/de/group/geography/?res_format=JSON

* ein Tutorial, wie du das GeoJSON über die API einbinden könntest und Labels über hover anzeigen, findest du hier: https://docs.mapbox.com/help/tutorials/create-interactive-hover-effects-with-mapbox-gl-js/

Videotutorial: https://www.loom.com/share/4566e85d5a0b4834afb8371976f78a4c
***
## Heatmap Baumdichte 
Ein Tutorial zur Einbindung von geojson über die SDK. Erstellung einer Heatmap basierend auf Baumdichte und Alter.
https://docs.mapbox.com/help/tutorials/make-a-heatmap-with-mapbox-gl-js/


## Custom Markers
[https://docs.mapbox.com/help/tutorials/custom-markers-gl-js/](https://docs.mapbox.com/help/tutorials/custom-markers-gl-js/)

## Track animieren
Track animieren: [https://docs.mapbox.com/mapbox-gl-js/example/animate-a-line/](https://docs.mapbox.com/mapbox-gl-js/example/animate-a-line/)

## GeoJSON Editor
Hier kannst du GeoJSON Datein erstellen, anzeigen und editieren: [https://www.youtube.com/@accessify-me/videos](https://www.youtube.com/@accessify-me/videos)

## 3D Karten
Für jeden Style kannst du im Mapbox Studio im Menü "Global" 3D Terrain einschalten. Die ist auch programmatisch möglich: https://docs.mapbox.com/mapbox-gl-js/example/add-terrain/


## Terrain nach Höhe einfärben
Um das Terrain nach Höhe einzufärben, erstelle einen neuen Layer vom Typ "Data visualization". Wähle als Data source "contour" (aus Mapbox Terrain V2) aus. Wähle als "ele" als data field aus, das nach Color gemappt wird. Wähle die Farben aus, die den jeweiligen Metern über (oder unter) Meer enstprechen sollen. Wenn du fliessend Farbübergänge willst, wähle "continous" als data type, für harte Übergänge wähle "Bucketed".

