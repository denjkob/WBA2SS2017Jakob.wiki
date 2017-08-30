In unseren Projekt haben wir ein kleines Verleih System umgesetzt in welchem man Nutzer und Videospiele speichern kann. Die Nutzer können die Videospiele auf der Seite ausleihen mit der Angabe für wie lange sie ein Spiel ausleihen möchten. Über eine externe API werden Infos zu den Videospielen bereitgestellt um sich vorher informieren zu können, ob es sich lohnt ein Spiel auszuleihen. Momentan ist das Projekt so definiert dass ein Admin festlegt, welche Spiele seiner Sammlung er ausleihen möchte und diese in das System einträgt. Nutzer können sich dann zum System hinzufügen über eine Registrierungsseite (siehe Frontend) und danach mit ihrer ID, welche sie bei der Registrierung erhalten sollen ein Spiel ausleihen über die Leih Seite.

## Backend Implementierung
Mit einem REST Client können wie in der REST API Dokumentation beschrieben Benutzer und Spiele hinzugefügt,verändert, gelöscht und geordert werden. Alle Funktionen sind erreichbar und funktioneren problemlos.
Mehr Infos bei der REST API.

## Dienstgeber
Der Dienstgeber stellt im Backend viele der Funktionen bereit die in der REST Modellierung genannt werden. Er ist zuständig für die Konsistenz der Daten und stellt sicher, das falsche Daten nicht abgespeichert werden. Dies ist realisiert durch einen Validator der die gesendeten Daten validiert.

## Dienstnutzer
Im Dienstnutzer werden größtenteils die Daten an den Dienstgeber weitergegeben, allerdings sind hier die externe API sowie das Publish/Subscribe System angebunden und erweitern das System auf Nutzer Seit um wichtige Funktionen.

## Publish/Subscribe
Mithilfe von faye wurde ein Publish Subscribe System im Dienstnutzer implementiert, welches auf verschiedenen Kanälen über verschiedene Veränderungen
Mehr Infos unter der Topic Modellierung.