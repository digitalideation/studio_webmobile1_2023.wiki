- [Übung ausgewählte Checks durchführen](#übung-ausgewählte-checks-durchführen)
- [Start Checking](#start-checking)
  - [1. Alternativtexte für Bilder](#1-alternativtexte-für-bilder)
  - [2. Farbkontraste](#2-farbkontraste)
  - [3. Textgrössen](#3-textgrössen)
  - [4. Volle Funktionalität per Tastatur](#4-volle-funktionalität-per-tastatur)
  - [5. Formulare, Labels und Fehlermeldungen](#5-formulare-labels-und-fehlermeldungen)
  - [6. HTML Architektur und Semantik](#6-html-architektur-und-semantik)
  - [7. Fazit eurer Stichproben Tests](#7-fazit-eurer-stichproben-tests)
  - [Weiterführende Ressourcen](#weiterführende-ressourcen)
    - [Quellen](#quellen)

# Übung ausgewählte Checks durchführen
Die folgenden Checks geben dir einen praktischen Einblick in Aspekte, die bei einer Zertifizierung getestet werden. <br/> 
Zweck dieser ausgewählten praktischen Checks ist es, dass ihr Aspekte von HTML/CSS kennenlernt, die für die Accessiblity relevant sind – die Tests sind jedoch nicht vollständig. 
> Eine vollständige Checkliste (V2.0) nach Konformitätsstufen (A, AA, AAA) der Stiftung <a href="https://access-for-all.ch/">Access for all</a> findet ihr übrigens hier: https://www.accessibility-checklist.ch/ <br/>


Du testest hier sieben ausgewählte Punkte, pro Punkt ist eine kurze Erklärung aufgeführt und eine Testanweisung. Die Tests beziehen einige Tools mit ein. Die genannten gelten für den Chrome Browser, es ist am einfachsten, wenn ihr die Tests mit Chrome macht. Macht die Tests zu zweit und tauscht euch über die Ergebnisse aus. 

<br/>
Nimm eine Site von öffentlicher Hand (*), z.Bsp.: 

* Deine Herkunftsgemeinde
* https://www.stadtluzern.ch/
* https://www.zg.ch/behoerden/gemeinden/risch-rotkreuz 
* eine Fachhochschule oder Universität
* http://www.hslu.ch
* https://www.zhdk.ch/
* https://www.uzh.ch/
* ein Museum
* https://www.fotomuseum.ch/
* https://museum-gestaltung.ch/de/
* ...
 <br/>

(* Die Websites und mobilen Anwendungen des schweizerischen Gemeinwesens 
<b>müssen gesetzlich die Kriterien auf Konformitätsstufe AA </b> der WCAG 2.1 erfüllen.) 


***
# Start Checking
## 1. Alternativtexte für Bilder
Textalternativen ("alt text") vermitteln den Zweck eines Bildes, einschließlich Bildern, Illustrationen, Diagrammen usw. Textalternativen werden von Personen verwendet, die das Bild nicht sehen können, auch Suchmaschinen indexieren den alt text. (Zum Beispiel können blinde Menschen, die Bildschirmlesegeräte benutzen, den Alternativtext vorlesen lassen; und Menschen, die Bilder ausgeschaltet haben, um das Herunterladen zu beschleunigen oder Bandbreite zu sparen, können den Alternativtext sehen). <br/>
Normalerweise sieht man den Alt-Text nicht auf einer Webseite, er befindet sich im Markup:

```html
<img src="pfadzumbild.png" alt="hier kommt der alternative Text hin" />
```
Jedes Bild sollte das `alt`Attribut im Markup enthalten. Aber dekorative Grafiken oder Layoutgrafiken haben leere alt-Attribute oder werden auf andere Weise vor assistierenden Technologien (z.B. Screen-Reader) verborgen. <br/>

<b>@Todo</b> <br/>
Prüfe auf einer einzelnen Page deiner Testsite, ob alle Bilder ein alt Attribut besitzen und ob die Beschreibung auf die Funktion des Bildes passt. Developer Tools, rechts-klick auf das Bild zeigt euch den Source Code zum Bild an. <br/>
Oder installiere diese Erweiterung:
<a href="https://chrispederick.com/work/web-developer/ " target="_blank">https://chrispederick.com/work/web-developer/ </a>
<br/>
<img src="resources/disable-styles.png" width="600"/> <br/>
Nach Installation klickst du in die Erweiterung. Im Pop-Up wählst du 'Disable Images' und 'Display Alt Attributes'.

***
## 2. Farbkontraste 
Manche Menschen können Text nicht lesen, wenn der Kontrast zwischen Text und Hintergrund nicht ausreichend ist, z. B. hellgrauer Text auf hellem Hintergrund. Oder die Rot-Grün-Schwäche betrifft etwa 9 % aller Männer und weniger als 1 % der Frauen. Betroffene können die Farben Rot und Grün weniger gut wahrnehmen als Normalsichtige, wodurch es zu Verwechslungen kommen kann. Die Accessibility Richtlinien legen Schwellenwerte für den Kontrast von Schriftfarbe zu Hintergrundfarbe fest:
das Kontrastverhältnis der Schriftfarbe zur Hintergrundfarbe sollte mindestens 4,5:1. Bei grosser Schrift (ab 18 Pt oder 14 Pt + fett) gilt ein Verhältnis von mindestens 3:1. <br/>
Folgende Tools testen den Farbkontrast auf einer Website:<br/>
Farbkontraste testen: https://www.tpgi.com/color-contrast-checker/<br/>
Chrome Erweiterung Farbkontraste: https://chrome.google.com/webstore/detail/wcag-color-contrast-check/plnahcmalebffmaghcpcmpaciebdhgdf<br/>
<b>@Todo</b><br/>
Eines der obigen Tools laden und eine Page deiner Site testen. Ist der Farbkontrast überall genug gross? Wo zeigt der Test Probleme an? Schau dir die entsprechende Stelle visuell nochmals an.

***
## 3. Textgrössen
Manche Menschen müssen Webinhalte vergrößern, um sie lesen zu können. Andere müssen andere Aspekte der Textanzeige ändern: Schriftart, Abstand zwischen den Zeilen und mehr. Bei den meisten Browsern können die Benutzer die Textgröße ändern
(über Optionen oder Voreinstellungen). <br/>
Wenn Seiten nicht richtig gestaltet sind, können sie unbrauchbar sein, wenn die Textgröße geändert wird, insbesondere wenn sie durch Nur-Text-Zoom oder Texteinstellungen geändert wird. Manchmal überschneiden sich Spalten und Abschnitte, der Abstand zwischen den Zeilen verschwindet, die Textzeilen werden zu lang oder der Text verschwindet.<br/>
<b>@Todo</b><br/>
Schriftgröße vergrössern (nicht über Zoom, sondern über die Voreinstellungen des Browsers).
Worauf zu achten ist:<br/>
Der Text sollte nicht verschwinden und nicht abgeschnitten werden.
Text, Bilder und andere Inhalte sollen sich nicht überschneiden.
Alle Schaltflächen, Formularfelder und andere Steuerelemente sind sichtbar und nutzbar.<br/>
<img src="resources/zoom-overlap.png" /> <br/>
Beispiel von Überlappung durch das Vergrössern von Text
***

## 4. Volle Funktionalität per Tastatur
Viele Menschen können keine Maus benutzen und sind auf die Tastatur angewiesen, um mit dem Web zu interagieren. Blinde Menschen und einige sehende Menschen mit Mobilitätseinschränkungen verlassen sich auf die Tastatur oder auf unterstützende Technologien und Strategien, die sich auf Tastaturbefehle stützen, wie z. B. die Spracheingabe. Barrierefreie Websites ermöglichen den Zugriff auf alle Inhalte und Funktionen - Links, Formulare, Mediensteuerungen usw. - über eine Tastatur. 
Der <b>Tastaturfokus</b> sollte sichtbar sein und einer inhaltlich-logischen Reihenfolge durch die Seitenelemente folgen. Der sichtbare Tastaturfokus kann ein Rahmen oder eine Hervorhebung sein, der/die sich mit der Tabulatortaste durch die Webseite bewegt. <br/>
<b>@Todo</b><br/>
Klickt in die Adressleiste, legt dann die Maus beiseite und benutzt sie nicht.
Drückt die Tabulatortaste, um euch durch die Elemente auf der Seite zu bewegen. Mit der Umschalttaste kannst du rückwärts blättern. Wenn ein Element den Fokus hat, drücke die Eingabetaste oder die Leertaste, um dieses Element auszuwählen.<br/>
Worauf zu achten ist:<br/>
Alle Seitenfunktionalitäten und Seitenelemente sowie alle Formular-Eingabefelder, Kontrollelemente und Schalter sind mit der Tastatur (Tabulatortaste) erreichbar und bedienbar. Die Reihenfolge der Links ist inhaltlich logisch. 
Für die Bedienung ist keine bestimmte Zeiteinteilung für einzelne Tastenanschläge erforderlich. Der Tastaturfokus ist bei keinem Element der Webseite blockiert (Karten, Videos, Gallerien).
Der Benutzer kann jedes Element mit der Tastatur ansteuern und verlassen.
Der Benutzer wird informiert, wenn andere Tastaturtasten als die üblichen (Tabulator-, Pfeiltasten) verwendet werden.<br/>
<img src="resources/acc-fokus.png" width="300"/> <br/>
Beispiel Tastaturfokus auf der HSLU Site
***

## 5. Formulare, Labels und Fehlermeldungen
Formularfelder und andere Formularsteuerelemente haben in der Regel sichtbare Beschriftungen, wie z. B. "E-Mail-Adresse:" als Beschriftung für ein Textfeld.
Wenn diese Beschriftungen im Markup richtig gekennzeichnet sind, können Benutzer nur mit der Tastatur, mit Spracheingabe und mit Bildschirmlesegeräten mit ihnen interagieren. Außerdem kann die Beschriftung selbst angeklickt werden, um den Fokus auf das entsprechende Formularelement zu setzen. Das for-Attribut des Labels muss genau mit der id des Formularsteuerelements übereinstimmen. <br/>
Markup:
```html
<label for="firstname">First name:</label>
<input type="text" name="firstname" id="firstname"><br/>
```
Andere Varianten von Markup: https://www.w3.org/WAI/tutorials/forms/labels/<br/>
<b>@Todo</b><br/>
Suche Formulare auf der Seite. Ein Formular kann ein einzelnes Textfeld sein, wie z. Bsp. "Suchen", oder ein komplexes Formular mit Textfeldern, Optionsfeldern, Kontrollkästchen, Dropdown-Listen und Schaltflächen. 
Worauf zu achten ist:<br/>
Prüfe, ob jedem Formularsteuerelement eine Beschriftung zugeordnet ist, indem "label", "for" und "id" verwendet wird, wie oben im Markup Beispiel gezeigt. (Dies ist in den meisten Fällen die beste Praxis, wenn auch nicht zwingend erforderlich, da die Beschriftung eines Formularsteuerelements auch auf andere Weise – siehe Link andere Varianten oben – zugeordnet werden kann).<br/>
Prüfe, ob die Beschriftungen richtig positioniert sind. Bei Sprachen, die von links nach rechts geschrieben werden, sollten die Beschriftungen in der Regel so positioniert werden: Links von Textfeldern und Dropdown-Listen und Rechts von Optionsfeldern und Kontrollkästchen.<br/>
Fehlermeldungen: Prüfe, ob eine Textnachricht bereitgestellt wird, die das Feld mit dem Eingabefehler genau bestimmt.
Prüfe, ob es von der Nachricht über fehlende Daten aus einen Link zu jedem Feld gibt, bei dem erforderliche Daten fehlen.

***
## 6. HTML Architektur und Semantik
Eine gute HTML Architektur und semantische Tags sind wichtig für Accessiblity.

Wenn ein Screenreader oder eine andere Art von Hilfsgerät eine Webseite scannt, erhält es Informationen über das Document Object Model (DOM) oder die HTML-Struktur der Seite. Viele Readers verfügen über Funktionen, mit denen der Benutzer auswählen kann, ob er nur die Überschriften der Seite oder nur die Links lesen möchte. Die Bevorzugung von Überschriften und Links ist eine wichtige Maßnahme, um das Surfen im Web für diese Nutzer zu erleichtern.

Mit HTML5 wurden mehrere neue semantische Elemente eingeführt, die logische Abschnitte oder Komponenten einer Webanwendung oder eines Dokuments darstellen. Beispiele von semantischen Elementen:


<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:20%">Tag</th>
<th>Description</th>
</tr>
<tr>
<td><a href="/tags/tag_article.asp">&lt;article&gt;</a></td>
<td>Defines independent, self-contained content</td>
</tr>
<tr>
<td><a href="/tags/tag_aside.asp">&lt;aside&gt;</a></td>
<td>Defines content aside from the page content</td>
</tr>
<tr>
<td><a href="/tags/tag_details.asp">&lt;details&gt;</a></td>
<td>Defines additional details that the user can view or hide</td>
</tr>
<tr>
<td><a href="/tags/tag_figcaption.asp">&lt;figcaption&gt;</a></td>
<td>Defines a caption for a &lt;figure&gt; element</td>
</tr>
<tr>
<td><a href="/tags/tag_figure.asp">&lt;figure&gt;</a></td>
<td>Specifies self-contained content, like illustrations, diagrams, photos, code 
listings, etc.</td>
</tr>
<tr>
<td><a href="/tags/tag_footer.asp">&lt;footer&gt;</a></td>
<td>Defines a footer for a document or section</td>
</tr>
<tr>
<td><a href="/tags/tag_header.asp">&lt;header&gt;</a></td>
<td>Specifies a header for a document or section</td>
</tr>
<tr>
<td><a href="/tags/tag_main.asp">&lt;main&gt;</a></td>
<td>Specifies the main content of a document</td>
</tr>
<tr>
<td><a href="/tags/tag_mark.asp">&lt;mark&gt;</a></td>
<td>Defines marked/highlighted text</td>
</tr>
<tr>
<td><a href="/tags/tag_nav.asp">&lt;nav&gt;</a></td>
<td>Defines navigation links</td>
</tr>
<tr>
<td><a href="/tags/tag_section.asp">&lt;section&gt;</a></td>
<td>Defines a section in a document</td>
</tr>
<tr>
<td><a href="/tags/tag_summary.asp">&lt;summary&gt;</a></td>
<td>Defines a visible heading for a &lt;details&gt; element</td>
</tr>
<tr>
<td><a href="/tags/tag_time.asp">&lt;time&gt;</a></td>
<td>Defines a date/time</td>
</tr>
</tbody></table>
Quelle: https://www.w3schools.com/html/html5_semantic_elements.asp <br/><br/>
Bei dieser grundlegenden Strukturprüfung siehst du dir die Webseite ohne Stile und Layout an.<br/>
<b>@Todo</b><br/>
Check HTML Architektur:<br/>
Installiere diese Erweiterung:
<a href="https://chrispederick.com/work/web-developer/ " target="_blank">https://chrispederick.com/work/web-developer/ </a>
Im Pop-Up der Erweiterung klickst du 'disable all styles'. 
<br/>
<img src="resources/disable-styles.png" width="600"/> <br/>

<br/>Worauf zu achten ist:<br/> Macht die inhaltliche Abfolge Sinn?
Stehen die Überschriften direkt über den Informationen, auf die sie sich beziehen. Prüfe, ob Informationsblöcke klare Überschriften haben. Wenn die Navigation, der Hauptinhalt und andere Abschnitte gute Überschriften haben, ist es für die Benutzer einfacher, sich in den Informationen zurechtzufinden.<br/>
<br/>
Check Semantik:<br/>
Worauf zu achten ist: 
Semantik: Semantische HTML5-Elemente (siehe Tabelle oben) werden korrekt vergeben. Z.Bsp. die Navigation ist mit dem `nav` Tag oder mit der Rolle navigation gekennzeichnet.<br/>

```html
<div role="navigation" aria-label="Main">
  <!-- list of links to main website locations -->
</div>
```

Überschriften sind semantisch korrekt mit dem Überschriften-Element ausgezeichnet.

```html
<h1> bis <h6>
```
 
Listen: Aufzählungen sind semantisch korrekt als Listen formatiert. 
```html
<ul>, <ol>, <dl>
```
Formulare: In umfangreichen Formularen werden inhaltlich zusammengehörige Formularfelder mittels Kombination gruppiert. 

```html
<form action="/action_page.php">
  <fieldset>
    <legend>Personalia:</legend>
    <label for="fname">First name:</label>
    <input type="text" id="fname" name="fname"><br><br>
    <label for="lname">Last name:</label>
    <input type="text" id="lname" name="lname"><br><br>
    <label for="email">Email:</label>
    <input type="email" id="email" name="email"><br><br>
    <label for="birthday">Birthday:</label>
    <input type="date" id="birthday" name="birthday"><br><br>
    <input type="submit" value="Submit">
  </fieldset>
</form>
``` 

## 7. Fazit eurer Stichproben Tests
Tauscht euch zum Abschluss zu zweit aus: wie hat sich eure Site bei den stichprobnartigen Tests bewährt? Was müsste verbessert werden? 

## Weiterführende Ressourcen
* https://www.w3.org/WAI/
* https://www.w3.org/WAI/fundamentals/accessibility-intro/
* https://www.google.com/accessibility/
* https://access-for-all.ch/
* https://www.accessibility-checklist.ch/
* https://www.accessibility-developer-guide.com/
* https://accessuse.eu/de/ 
* https://www.youtube.com/@accessify-me/videos

### Quellen
* https://www.w3.org/WAI
* https://www.w3schools.com/html/html5_semantic_elements.asp
* https://a11y.digitaldialog.swiss/
* https://access-for-all.ch/