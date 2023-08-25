# Data sources and formats <!-- omit in toc -->

- [Types of data](#types-of-data)
  - [Unstructured data](#unstructured-data)
  - [Structured data](#structured-data)
  - [Semi-structured data](#semi-structured-data)
- [Meta-data](#meta-data)
- [Sources](#sources)
  - [Use open data](#use-open-data)
  - [Record or collect](#record-or-collect)
  - [Extract](#extract)
- [Formats](#formats)
  - [JSON](#json)
  - [XML](#xml)
  - [CSV](#csv)
  - [GeoJSON](#geojson)
  - [GPX](#gpx)
- [Your tasks](#your-tasks)
- [Tools](#tools)

## Types of data
### Unstructured data
  - Does not have a predefined data model or schema. Instead, it is often text-heavy. 
  - Is harder to process by an algorithm.
  - Is very common

*Examples*

Text documents, photos, videos.

Source: [HSLU website](https://www.hslu.ch/en/lucerne-university-of-applied-sciences-and-arts/about-us/portrait/history/)


> History of the Lucerne University of Applied Sciences and Arts  History in brief
>
>Established in 1997, the Lucerne University of Applied Sciences and Arts is the applied university of the six Central Swiss cantons Lucerne, Uri, Schwyz, Obwalden, Nidwalden and Zug. It is by a clear margin the largest educational institution in the region.
>
>1996: the Federal University of Applied Sciences Act, the legal framework underpinning Switzerland’s applied universities, comes into force. Its objective is to implement a dual education system in Switzerland at tertiary level and boost the country’s economic performance and innovation. The applied universities will be created by converting and merging existing professional colleges in the various Swiss regions. Central Switzerland files a formal request with the Federal Department of Economic Affairs for the establishment and running of the Fachhochschule Zentralschweiz (FHZ – University of Applied Sciences of Central Switzerland), beginning in the 1997/1998 academic year.  


Read more on [Wikipedia](https://en.wikipedia.org/wiki/Unstructured_data).

### Structured data
- Follows a fixed schema (e.g. a relational model) and is highly organized
- Can easily be processed by an algorithm
- May be supported by query languages such as SQL
- Is typically tailored to a specific use case.

*Examples*

The content of a relational database, spreadsheets.

| ID Person | Name     | Vorname | Strasse        | PLZ  | Ort   | E-Mail                        | Tel Mobile       | Studienjahrgang | Vertiefung       | Ausbildungsform | Matrikel-Nr. |
| --------- | -------- | ------- | -------------- | ---- | ----- | ----------------------------- | ---------------- | --------------- | ---------------- | --------------- | ------------ |
| 1542457   | Muster | Max | Haupstrasse 22 | 6032 | Emmen | muster.max@stud.hslu.ch | +41 ******** | I.BSCI\_DI.2101 | Digital Ideation | Vollzeitstudium | 21-xx-xxx   |
| 1542457   | Muster | Alice | Dorfstrasse 1 | 6343 | Rotkreuz | muster.alice@stud.hslu.ch | +41 ******** | I.BSCI\_DI.2101 | Digital Ideation | Vollzeitstudium | 21-xx-xxx   |

Read more on [Wikipedia](https://en.wikipedia.org/wiki/Data_model)

### Semi-structured data
- Does not have a fixed schema, but still has some structure, such as tags.
- Is more flexible than structured data.


*Examples*
 
HTML documents, JSON, XML, emails (which include meta-data such as the sender, receiver etc.), markdown documents

```html
    <!doctype html>
    <html>
    <head>
    <title>Why you should study Digital Ideation</title>
    <meta name="description" content="Reasons for studying Digital Ideation">
    </head>
    <body>
        <h1>Why you should study Digital Ideation</h1>

        <ul>
            <li>You will have the best peers</li>
            <li>The projects are so much fun</li>
        </ul>
    </body>
    </html>

```


Read more on [Wikipedia](https://en.wikipedia.org/wiki/Semi-structured_data)

## Meta-data
Meta-data provides information about data. It can include the author of the data, the creation or update date, the version, size, or quality.

## Sources
### Use open data
*"Open data is data that is openly accessible, exploitable, editable and shared by anyone for any purpose, even commercially. Open data is licensed under an open license."* (Source: [Wikipedia](https://en.wikipedia.org/wiki/Open_data)). Some data is published on [https://opendata.swiss/de](https://opendata.swiss/de) by the fedederal, cantonal or municipal governments in Switzerland.

Open data comes in many forms and formats. Typically it is structured or semi-structured.
- *Files*: data can be downloaded in bulk as a file, for example a zip, csv, json. This is fine for data that changes rarely.
- *Webservices*: data can be requested programmatically and on-demand. The result is often in json or xml. This is a good solution for data that changes often, for example the current lake temperatures or when only a small part of the data is needed. A commmon type of webservice is a REST API.

Let us start a **collection of data sources** in this [document](https://docs.google.com/document/d/1ijMmVlom_C062FBuoj5Fs5td0DkQqzLaz7gp4SMY-ww/edit?usp=sharing). Please add yours to share them  with the class.
    
### Record or collect
Record or collect your own data (e.g. with a smartwatch, a GPS tracking device or an app on your phone)

### Extract
Extract structured data from unstructured or semi-structured data.
- Automatically from unstructured or semi-structureed data, for example the location from photos or scraping a website. Tools based on large language models such as ChatGPT can help with this task. If you do use them, carefully check the resulting structured data.
- Manually, turning unstructured data into structured or semi-structured data. For example by reading a myth and creating location entities in a database.

## Formats
Below are some data formats that are commonly used for open data, with a special focus on formats for storing geographical data. Other formats are possible. Most of these formats can be easily parsed by the common programming languages or there exist libraries that do so.

### JSON
JavaScript Object Notation (JSON) is an open standard data exchange and file format. It was derived from JavaScript, but many other programming languages can handle it. JSON is often used in REST APIs. As a JavaScript user, be aware that in JSON notation, all object keys must use double quotes, while JavaScript also allows single or no quotes for keys. Also for strings, only double quotes are allowed.
   

Bathing water quality in Thurgau. Source: [opendata.swiss](https://opendata.swiss/de/dataset/gewasserqualitat-an-offentlichen-badeplatzen-im-kanton-thurgau)

```json
[
    {
        "erhebungsdatum": "2019-05-14",
        "objectid": 1,
        "psid": 2481,
        "badeplatz": "\"Arbon Seebad\"",
        "gewaesser": "\"Bodensee\"",
        "probennr": 286518,
        "qualitaetsklasse": "A"
    },
    {
        "erhebungsdatum": "2019-05-14",
        "objectid": 4,
        "psid": 6446,
        "badeplatz": "\"Wiedehorn Badeplatz\"",
        "gewaesser": "\"Bodensee\"",
        "probennr": 286519,
        "qualitaetsklasse": "B"
    }
]
```


### XML
Extensible Markup Language (XML) is a markup language and file format for storing, transmitting, and reconstructing arbitrary data. XML can be used with a schema system. It is a commonly used format for transmitting data through web services. It is also used to store documents, for example for the open document format (ODF) or vector graphics (SVG).

Water temperatures. Source: [opendata.swiss](https://opendata.swiss/de/dataset/wassertemperaturen-freibader)


```xml
<?xml version="1.0" encoding="UTF-8"?>
<bathinfos>
    <baths>
        <bath>
            <title>Flussbad Au-Höngg</title>
            <temperatureWater>25</temperatureWater>
            <poiid>flb6938</poiid>
            <dateModified><![CDATA[Fr, 22.07.2023 12:47]]></dateModified>
            <openClosedTextPlain><![CDATA[offen Bad ist gut besucht]]></openClosedTextPlain>
            <urlPage>https://www.stadt-zuerich.ch/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_au_hoengg.html</urlPage>
            <pathPage>/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_au_hoengg</pathPage>
            <urlAddressAndOpeningHours>https://www.stadt-zuerich.ch/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_au_hoengg/jcr:content/mainparsys/texttitleimage.html</urlAddressAndOpeningHours>
        </bath>
        <bath>
            <title>Flussbad Oberer Letten</title>
            <temperatureWater>25</temperatureWater>
            <poiid>flb6939</poiid>
            <dateModified><![CDATA[Fr, 22.07.2023 14:21]]></dateModified>
            <openClosedTextPlain><![CDATA[offen Bad ist sehr gut besucht.]]></openClosedTextPlain>
            <urlPage>https://www.stadt-zuerich.ch/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_oberer_letten.html</urlPage>
            <pathPage>/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_oberer_letten</pathPage>
            <urlAddressAndOpeningHours>https://www.stadt-zuerich.ch/content/ssd/de/index/sport/schwimmen/sommerbaeder/flussbad_oberer_letten/jcr:content/mainparsys/texttitleimage.html</urlAddressAndOpeningHours>
        </bath>
    </baths>
</bathinfos>   
```

### CSV
Comma-separated values (CSV) is text-based file format that is not fully standardized. CSV can used to store tabular data. Each line in the CSV files corresponds to one row in the table. Columns are often separated with comma, but sometimes other delimiters, such as semi-colons, are used. Each row needs to have the same number of columns Sometimes, the first row in a CSV files represents the table header. CSVs can be easily loaded into Excel.

Bathing water quality in Thurgau (same as the json example, this time in csv). Source: [opedata.swiss](https://opendata.swiss/de/dataset/gewasserqualitat-an-offentlichen-badeplatzen-im-kanton-thurgau)

```cs
erhebungsdatum;objectid;psid;badeplatz;gewaesser;probennr;qualitaetsklasse
2019-05-14;1;2481;"""Arbon Seebad""";"""Bodensee""";286518;A
2019-05-14;4;6446;"""Wiedehorn Badeplatz""";"""Bodensee""";286519;B
```

Formated as a table (for example with Excel).

| erhebungsdatum | objectid | psid | badeplatz             | gewaesser  | probennr | qualitaetsklasse |
| -------------- | -------- | ---- | --------------------- | ---------- | -------- | ---------------- |
| 14.05.2019     | 1        | 2481 | "Arbon Seebad"        | "Bodensee" | 286518   | A                |
| 14.05.2019     | 4        | 6446 | "Wiedehorn Badeplatz" | "Bodensee" | 286519   | B                |


### GeoJSON
GeoJSON is an open [standard](https://geojson.org/) file format for representing map data based on JSON. *"GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon. Geometric objects with additional properties are Feature objects. Sets of features are contained by FeatureCollection objects."*

```json
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [125.6, 10.1]
    },
    "properties": {
        "name": "Dinagat Islands"
    }
}
```
### GPX
GPS Exchange Format (GPX) is an XML-based file format for GPS data. It can be used to describe waypoints, tracks, and routes. GPX tracks are often produced in route-planning applications and can be loaded onto GPS devices or smartwatches.

Source: Example track exported from [Switzerland Mobility](https://map.mountainbikeland.ch).

```xml
<?xml version="1.0" encoding="utf-8"?>
<gpx version="1.1" creator="MySchweizMobil - https://map.schweizmobil.ch/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns="http://www.topografix.com/GPX/1/1" xsi:schemaLocation="http://www.topografix.com/GPX/1/1 http://www.topografix.com/GPX/1/1/gpx.xsd">
    <metadata>
        <name>Aelggi</name>
        <bounds minlat="46.77225931617431" minlon="8.163926132488996" maxlat="46.84572110977024" maxlon="8.241820299997926" />
    </metadata>
    <trk>
        <name>Aelggi</name>
        <trkseg>
            <trkpt lat="46.83668910898268" lon="8.186133088544011">
                <ele>484.1099853515625</ele>
            </trkpt>
            <trkpt lat="46.83833410893567" lon="8.1874900883995">
                <ele>484.21998596191406</ele>
            </trkpt>
            <trkpt lat="46.83978811069392" lon="8.192561089992523">
                <ele>492.3199920654297</ele>
            </trkpt>
            <trkpt lat="46.840864109573886" lon="8.194474088959396">
                <ele>486.5</ele>
            </trkpt>
            <trkpt lat="46.84183610929176" lon="8.197371088899672">
                <ele>485.4599914550781</ele>
            </trkpt>
        </trkseg>
    </trk>
</gpx>                
```

## Your tasks
- Model your commute to Emmenbrücke in the JSON format. It should contain at a minimum your starting location, the destination, the mode of transportation, all intermediate stops and the expected duration of the trip. All locations should contain coordinates. 
- Now transform your JSON data to an XML format.
- Use ChatGPT to extract JSON data from the extract [about HSLU above](#unstructured-data). What would you want to extract and how do you have the prompt the tool? Try to add in additional information, such as the capital of each canton mentioned in the text or the outline of a canton as GeoJSON. Is the output correct?

## Tools
- [Mapbox](https://www.mapbox.com/) to display geo data in GeoJSON, GPX, or KML format.
- Microsoft Excel to display and analyse CSV data
- [Postman](https://www.postman.com/) to access webservices
- [Hoppscotch](https://hoppscotch.io/) alternative to Postman, open-source and web-based.
- [Visual studio code](https://code.visualstudio.com/) to pretty print JSON or XML documents.
- [geojson.io](https://geojson.io) to create, display and edit GeoJSON