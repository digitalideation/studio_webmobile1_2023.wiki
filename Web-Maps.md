# Web Map Einführung
Lest dieses Tutorial als Einstieg ins Thema Web Maps:<br/>
https://mappa.js.org/docs/introduction-to-web-maps.html<br/>
**Kapitel 1. A very very quick history of web maps**
Gibt einen ganz kurzen Überblick der technologischen Entwicklung der Web Maps während der letzten gut 20 Jahren. <br/> Wichtiges Stichwort : Vector Tiles, https://en.wikipedia.org/wiki/Vector_tiles
Zudem gibt es einen Einblick in das Thema Projektion und eine Aufstellung der gängigsten Projektionen.<br/><br/>
Ein Projekt zu Projektionen, Weltkonzeption und Macht: https://www.worldmapgenerator.com/de/
<br/>


# Mapbox Einführung
<i>Mapbox technology originated with a team of web developers who wanted to answer this question: How can we draw a map dynamically, inside a web browser, instead of downloading static map tiles rendered on a server? They wanted to embed dynamic, interactive, customizable maps on webpages and mobile devices, and they combined vector tiles and 3D rendering technology to create a solution.<br/>
With the creation of Mapbox GL and our open source Mapbox Style Specification, a world of dynamic mapping applications opened up, and Mapbox became a company devoted to creating tools that put these capabilities in the hands of developers.</i><br/>
https://docs.mapbox.com/help/getting-started/?size=n_10_n
<br/>

## Zugriff über JavaScript SDK (Software Development Kit)
https://docs.mapbox.com/mapbox-gl-js/guides/

## Zugriff über Mapbox Studio
https://studio.mapbox.com/

Beide Links bieten Zugriff auf das Styling (https://docs.mapbox.com/mapbox-gl-js/style-spec/). Mapbox GL JS tut dies über eine JavaScript SDK und Mapbox Studio über einen Online Editor. 
In unserem Modul werden die Informatiker eher mit Mapbox GL JS, die Designer eher mit dem Studio arbeiten. 
Die Tutorials hier sind gekennzeichnet, ob sie Code (API) beinhalten oder Mapbox Studio (noCode): https://docs.mapbox.com/help/tutorials/<br/>

# Eure Intro Aufgaben
## Designer
### Mapbox Studio 
Mapbox Studio ist die Mapbox-Anwendung zur Verwaltung von Geodaten und zum Entwerfen benutzerdefinierter Kartenstile. Ihr verwendet Mapbox Studio, um eine Karte nach deinen genauen Vorgaben zu erstellen und zu gestalten, indem du deine eigenen Daten hochlädst und bearbeitest, von Mapbox bereitgestellte Tilesets verwendest, benutzerdefinierte Schriftarten und Symbole hinzufügst oder die integrierten Kartenstile der Vorlage verfeinerst. 
Insta: https://www.instagram.com/mapbox/?igshid=1s1rfku4d50oq

### Überblick
Verschafft euch hier einen ersten Überblick:: https://docs.mapbox.com/studio-manual/overview/ <br/>
Access Token generieren: https://account.mapbox.com/access-tokens/ <br/>
Studio: https://studio.mapbox.com/ <br/>

### Einstieg Praxis
Create a custom style: https://docs.mapbox.com/help/tutorials/create-a-custom-style/<br/><br/>
In diesem Tutorial erfahrt ihr, wie ihr einen benutzerdefinierten Stil im Mapbox Studio-Style-Editor erstellen. 
<br/>
Binde deinen Stil in eine Website ein, dieses Beispiel zeigt dir, wie: https://docs.mapbox.com/mapbox-gl-js/example/simple-map/ .
Du musst das Access Token und den Stil mit deinen Angaben ersetzen. Über die Zusatzangaben pitch und bearing kannst du die Karte in 3D Ansicht darstellen, ein Beispiel hier: https://docs.mapbox.com/mapbox-gl-js/example/3d-buildings/

### Weitere Tutorials zu Mapbox Studio
https://docs.mapbox.com/studio-manual/help/#tutorials
### Examples Studio
https://docs.mapbox.com/studio-manual/examples/

## Informatiker
Ein Mapbox-Stil ist ein Dokument, das das visuelle Erscheinungsbild einer Karte definiert: welche Daten gezeichnet werden sollen, die Reihenfolge, in der sie eingezeichnet werden sollen, und wie die Daten beim Zeichnen zu gestalten sind. Ein Stildokument ist ein JSON-Objekt mit einer bestimmten Stammebene und verschachtelten Eigenschaften. Diese Seite unten gibt euch einen Überblick über die Stilspezifikation, verschafft euch hier einen ersten Überblick. Zielpublikum: Entwickler, welche die stylebezogenen Features der SDK benutzen wollen oder Designer, die styles programmatisch und nicht über mapbox Studio festlegen wollen. 
### Überblick
https://docs.mapbox.com/mapbox-gl-js/style-spec/<br/>
Diese Seite dokumentiert die API, verschafft euch auch hier einen ersten Überblick: https://docs.mapbox.com/mapbox-gl-js/api/ <br/>

### Einstieg Praxis
Integriert Mapbox GL JS, entweder über die CDN oder über das mapbox-gl package. https://docs.mapbox.com/mapbox-gl-js/guides/install/ <br/>
Access Token generieren: https://account.mapbox.com/access-tokens/ <br/>
Pickt euch eines der Beginner Tutorials mit JavaScript unter https://docs.mapbox.com/help/tutorials/?product=Mapbox+GL+JS heraus und arbeitet es durch. <br/>
### Examples Mapbox GL JS
https://docs.mapbox.com/mapbox-gl-js/example/  


*** 
# Weiteres Material, Übungen
* Datenformate: GPX File, GEOJSON. Je eine Übung zu beiden Formaten im Mapbox Studio. 
<a href="https://github.com/digitalideation/studio_webmobile1_2022/wiki/praxis-mapbox">Praxis Mapbox (GPX, GeoJSON)</a>
* Alte Karten über QGIS georeferenzieren und einbetten <a href="https://github.com/digitalideation/studio_webmobile1_2022/wiki/qgis">QGIS, MapBox</a>