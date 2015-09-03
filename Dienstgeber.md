# WBA2SS15BastianBeckersFranke

## User-Ressource

### Attribute

* ID
* Username
* Email
* Passwort
* Erfahrungen
* (Firmen-ID)

### Subressourcen

nicht vorhanden.

### Beschreibung

Ein User stellt eine Entität dar. Die Attribute des Users beschränken sich auf ein Minimum. So sind die IDs für die Speicherung wichtig, der Username und das Passwort zum Einloggen, die Firmen-ID zum Zuordnen zu einer Firma und damit einhergehender Bearbeitungsmöglichkeit, sowie den Erfahrungen die, die Belüftung eines Dienstplans erleichtern soll.


## Firmen-Ressource

### Attribute

* ID
* Name
* Passwort

### Subressourcen

nicht vorhanden

### Beschreibung

Eine Firma stellt eine Entität dar, die der Bearbeitung und Erstellung von Usern und Veranstaltungen, mit ihrer Unterressource Dienstplan, dient. Die Attribute der Firma beschränken sich auf ein Minimum. So sind die IDs für die Speicherung wichtig, sowie der Name und Passwort zum Einloggen.

## Event-Ressource

### Attribute

* ID
* Name
* dateStart
* dateEnd
* (Firmen-ID)

### Subressourcen

(Dienstplan)

### Beschreibung

Ein Event stellt eine Entität dar, die als Mitarbeiter von Firmen und somit als Arbeiter für Dienstpläne zur Verfügung stehen. Die Attribute des Events beschränken sich auf ein Minimum. So sind die IDs für die Speicherung wichtig, die Firmen-ID zum Zuordnen zu einer Firma und damit einhergehender Bearbeitungsmöglichkeit, sowie der Name, dateStart und dateEnd zur Werbung für die Veranstaltung.

## Dienstplan-Ressource

### Attribute

### Subressourcen

nicht vorhanden

### Beschreibung

Ein Event stellt eine Entität dar.

## API endpoints

### User endpoints
Ressource | Methode | content-type (req) | content-type (res) | Semantik
--- | --- | --- | --- | ---
/user | GET | empty | application/json | returns all user as json object-array
/user | POST | application/json | empty | create new user
/user/:id | GET | empty | application/json | returns single user
/user/:id | PUT | application/json | empty | update an existing user
/user/:id | DELETE | empty | empty | delete an existing user

### Company endpoints
Ressource | Methode | content-type (req) | content-type (res) | Semantik
--- | --- | --- | --- | ---
/companys | GET | empty | application/json | returns all companies as json object-array
/companys | POST | application/json | empty | create new company
/companys/:id | GET | empty | application/json | returns single company
/companys/:id | PUT | application/json | empty | update an existing company
/companys/:id | DELETE | empty | empty | delete an existing company

### Event endpoints
Ressource | Methode | content-type (req) | content-type (res) | Semantik
--- | --- | --- | --- | ---
/event | GET | empty | application/json | returns all events as json object-array
/event | POST | application/json | empty | create new event
/event/:eventid | GET | empty | empty | returns single event
/event/:eventid | PUT | application/json | empty | update an existing event
/event/:eventid | DELETE | empty | empty | delete an existing event

### Dienstplan endpoints
Ressource | Methode | content-type (req) | content-type (res) | Semantik
--- | --- | --- | --- | ---
/event/:eventid | POST | application/json | empty | create new event entry
/event/:eventid/:entryid | GET | empty | application/json | returns single event entry
/event/:eventid/:entryid | PUT | application/json | empty | update an existing event entry
/event/:eventid/:entryid | DELETE | empty | empty | delete an existing event entry