API Analyse im Rahmen der Aufgabe "Dienste im Netz" vom 08.05.2017

# Analyse des Web Services „Offene Daten Köln“

## Welche Organisation bietet den Service an?
Powered by Stadt Köln and DKAN, a project of NuCivic.
(Quelle: https://www.offenedaten-koeln.de/, Letzter Aufruf 20.5.2017)

DKAN is an open source open data platform with a full suite of cataloging, publishing and visualization features that allows organizations to easily share data with the public.
(Quelle: http://getdkan.com/features/ , Letzter Aufruf 20.5.2017)

## Was ist die hauptsächliche Funktionalität des Service?
Der Service bietet die Abfrage von verschiedensten Datensätzen rund um Köln an, sei es zur Bevölkerung, dem Glasflaschenverbot in Köln oder welche Schulen in Köln vertreten sind in welcher Form. Zudem kann man den Status des Services selbst abrufen.

## Was sind die wesentlichen Elemente des Domänenmodells?
### Dataset API : 
Diese API bezieht sich auf das Portal und dessen Inhalte im Allgemeinen. So ist es möglich, den Zustand des Portals auszulesen bis hin zu einer Ausgabe aller vorhandenen Datensätze.
### Datastore API :
Diese API bezieht sich auf Datensätze, die von uns in den internen Datastore geladen wurden. Der Datastore bietet die Möglichkeit, (zurzeit nur CSV) Dateien in einem json Format aufrufbar zu machen. Dies ermöglicht das direkte arbeiten mit den einzelnen Ressourcen, ohne diese herunterladen zu müssen.
(Quelle: https://www.offenedaten-koeln.de/blog/dkan-api-howto, Letzter Aufruf 20.5.2017)

## Was sind wesentliche Elemente des Vertrages: z.B. Kosten, Datenschutz, Nutzungsrechte?
Die Betreiber der Seite www.offenedaten-koeln.de nutzen die Webpräsenz zur Förderung der “Open Data Aktivitäten” in Köln und stellen zu diesem Zweck Informationen und Daten in maschinenlesbarer Form, für die weitere Nutzung durch die Bevölkerung und die Wirtschaft zur Verfügung, um Umfang und Möglichkeiten dieses Angebotes zu eruieren.
Die Weiterverwendung soll durch standardisierte und transparente Nutzungsbedingungen vereinfacht werden.

Die Namensnennung der Stadt Köln als Rechteinhaber hat in folgender Weise zu erfolgen: “Datenquelle: Stadt Köln – offenedaten-koeln.de”
 	Die Bevölkerung soll über neue Anwendungen und Services informiert werden, 	die Daten dieser Plattform verwenden. Die Stadt Köln ist berechtigt, 	Informationen über solche Anwendungen und Services zu veröffentlichen und für eine Berichterstattung zu verwenden. Der Stadt Köln ist eine Veröffentlichung (Verlinkung) der Anwendungen und Services im Rahmen des Webauftritts www.offenedaten-koeln.de gestattet.
   Es gelten die allgemeinen Regeln, dass Daten und Informationen dieser 	Plattform nicht für Anwendungen oder Veröffentlichungen verwendet werden, 	die kriminelle, illegale, rassistische, diskriminierende, verleumderische, 	pornographische, sexistische oder homophobe Aktivitäten unterstützen oder 	zu solchen Aktivitäten anstiften.
   Es wird vorbehaltlos akzeptiert, dass die Schnittstelle bei technischen 	Problemen oder in notwendigen Wartungsfenstern nicht verfügbar ist. Alle	Informationen zu und aus diesem Service erfolgen ohne jegliche Gewähr und	 Haftungsansprüche.
Die Autoren von offene Daten Köln sind aufgerufen, alle Inhalte, die sie zu dieser Website beisteuern, nach bestem Wissen zu erstellen. Die Inhalte der Webseite entstehen gemeinschaftlich, offen und ohne direkte redaktionelle Begleitung. Praktisch jeder Inhalt kann jederzeit durch jedermann verändert werden. Insbesondere können Werke, die unter dem Verdacht stehen, Urheber-, Verwertungs-, Persönlichkeits- oder sonstige Rechte zu verletzen, unmittelbar ohne Rücksprache jederzeit korrigiert bzw. gelöscht werden. Jeder Benutzer ist für die von ihm erstellten Beiträge selbst in vollem Umfang verantwortlich. Einen Ausschluss einzelner Benutzer behält sich offenedaten-koeln.de ausdrücklich vor.
Wir weisen ausdrücklich darauf hin, dass wir keine Garantie für Aktualität und Vollständigkeit der aufgeführten Inhalte (insbesondere Datensätze) übernehmen.
(Quelle: https://www.offenedaten-koeln.de/nutzungsbedingungen, Letzter Aufruf 20.5.2017)

## URIs für Endpunkt und Dokumentation
Endpunkt: https://www.offenedaten-koeln.de/dataset
Dokumentation: https://www.offenedaten-koeln.de/blog/dkan-api-howto

## Detailierte Beschreibungen von einigen zentralen Funktionen des Service
### Funktion site_read
Beschreibung: Zeigt an, ob das Portal grundsätzlich erreichbar ist
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/site_read
Rückgabetyp: Boolean

### Funktion package_list
Beschreibung: Liefert eine Liste mit allen Datensatz Containern (Dataset)
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/package_list
Rückgabetyp: List of Dictionaries

### Funktion current_package_list_with_ressources
Beschreibung: Liefert eine Liste mit allen Datensatz Containern (Dataset) und den beinhaltenden Dateien (Ressourcen)
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/current_package_list_with_resources
Rückgabetyp: List of Dictionaries

### Funktion package_show
Beschreibung: Liefert die Metadaten eines Datasets und dessen Ressourcen
Parameter: id
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/package_show?id=vornamen
Rückgabetyp: Dictionary

### Funktion resource_show
Beschreibung: Liefert die Metadaten einer Ressource
Parameter: id
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/resource_show?id=99fb632a-bb8f-4139-807f-78f284e9c4a6
Rückgabetyp: Dictionary

### Funktion group_list
Beschreibung: Liefert die Namen der angelegten Gruppen (Beteiligte)
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/group_list
Rückgabetyp: List of strings

### Funktion group_package_show
Beschreibung: Liefert alle Datasets und Ressourcen einer Gruppe (Beteiligte)
Beispielaufruf:http://offenedaten-koeln.de/api/3/action/group_package_show?id=cbb1845a-1277-49a8-835c-b7316e566408
Rückgabetyp: List of Dictionaries

### Parameter: limit
Beschreibung: Beschränkt die Ausgabe auf die angegebene Anzahl der Treffer. Standardmäßig werden 100 Treffer zurückgegeben, dieser Wert kann über den Parameter limit erweitert oder eingegrenzt werden. Es wird gerade bei größeren Dateien empfohlen eine Ausgabe von 100 Treffern nicht zu überschreiten sondern bei Bedarf an weiteren Treffern den Parameter offset zu benutzen.
Beispielaufruf: http://offenedaten-koeln.de/api/action/datastore/search.json?resource_id=4b35bd42-a198-4a5a-b48b-9ba5be441833&limit=10
Rückgabetyp: Dictionary
 
### Parameter: offset
Beschreibung: Beschreibt den Versatz an Treffern => die nächsten {n} Treffer.
Beispielaufruf: http://offenedaten-koeln.de/api/action/datastore/search.json?resource_id=4b35bd42-a198-4a5a-b48b-9ba5be441833&offset=10
Rückgabetyp: Dictionary

### Parameter: fields
Beschreibung: Komma separierte Zeichenketten. Schränkt die Ausgabe auf die gewünschten Felder ein.
Beispielaufruf: http://offenedaten-koeln.de/api/action/datastore/search.json?resource_id=4b35bd42-a198-4a5a-b48b-9ba5be441833&fields=vorname,anzahl

### Parameter: filters
Beschreibung: Konditionen, die man auf Felder anwenden kann, um die Trefferliste geeignet einzuschränken
Beispielaufruf: http://offenedaten-koeln.de/api/action/datastore/search.json?resource_id=4b35bd42-a198-4a5a-b48b-9ba5be441833&filters[vorname]=Paul,Anna

### Parameter: query
Beschreibung: Sucht nach dem gelisteten Feld in der Ressource
Beispielaufruf: http://offenedaten-koeln.de/api/action/datastore/search.json?resource_id=4b35bd42-a198-4a5a-b48b-9ba5be441833&query=Maria

Hinweis: alle Parameter sind untereinander kombinierbar.
Z.B.: Die ersten 10 weiblichen Vornamen, wobei nur die Felder Vorname und Anzahl ausgegeben werden sollen =>

(Quelle https://www.offenedaten-koeln.de/blog/dkan-api-howto , Letzter Aufruf 20.5.2017)
