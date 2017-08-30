Durch faye ist in unserem Projekt eine Publish/Subscribe Kommunikation realisiert. Den Clienten zum Subscriben und Verfolgen der Kanäle gibt es im faye Ordner unseres Projekts eine [client.js](https://github.com/denjkob/WBA2SS2017Jakob/blob/master/faye/client.js).
## Kanäle
Folgende Kanäle können abonniert werden:
### /messages/new
Auf diesem Kanal werden Nachrichten zu neu angelegten Ressourcen ausgegeben. Beispiel: Ein neuer User wurde registriert.
### /messages/changes
Auf diesem Kanal werden Nachrichten zu Änderungen der Ressourcen ausgegeben. Beispiel: Die Daten einen Nutzers wurden verändert.
### /messages/delete
Auf diesem Kanal werden Nachrichten zur Löschung von Ressourcen ausgegeben. Beispiel: Ein Videospiel wurde gelöscht und ist nicht mehr zum Ausleihen verfügbar.
### /messages/orders
Auf diesem Kanal werden Informationen ausgegeben wenn ein Videospiel ausgeliehen wurde oder wieder freigegeben ist.

Um alle Kanäle zu abonnieren können auch /messages/* und /messages/** genutzt werden.