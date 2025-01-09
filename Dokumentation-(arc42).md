Dokumentation für EvenTom nach dem [arc42 Template](https://www.arc42.de/overview/)

# 1 Einführung und Ziele

Das Eventmanagement-System **EvenTom** soll die Planung, Verwaltung und Durchführung von Events vereinfachen. Das System soll den Ticketverkauf inklusive Bezahlvorgang, Kunden- und Mitarbeitermanagement sowie die Verwaltung von Veranstaltungen und deren Ausstattung ermöglichen.

## 1.1 Übersicht über die Anforderungen

[[/images/UseCases.png|Bild Architekturentwurf]]

F1 | erstelle Event | neues Event erstellen, das aktiven Kunden in Echtzeit angezeigt wird
F2 | wähle Event | Event aus einer Auflistung aller verfügbaren Events mit Echtzeit-Anzeige noch verfügbarer Tickets auswählen
F3 | kaufe Ticket | ein oder mehrere Tickets zu einem Event kaufen, woraufhin Event-Anzeigen anderer Kunden aktualisiert und zugehörige Event-Manager benachrichtigt werden
F3.1 | löse Gutschein ein | einen Gutschein beim Kauf einlösen, um den Gesamtpreis zu reduzieren

Für die volle Übersicht über alle funktionalen Anforderungen an EvenTom, siehe das Anforderungsdokument.

## 1.2 Qualitätsziele

Übersichtlichkeit | Kunden sollten beim Ticketkauf alle Angaben zum Kauf schnell finden können. Beim Ticketkauf mit Gutschein sollten Kunden zwischen verschiedenen Darstellungen für die Visualisierung des Preisvorteils wählen können. Beim Auflisten der Events sollten Eventmanager zwischen verschiedenen Darstellungen für die Visualisierung der Abweichung der Anzahl verkaufter Tickets vom Schwellwert wählen können.
Echtzeit-Anzeige | Die Anzeige von kritischen Informationen (etwa verfügbare Tickets, Auflistung von Events) sollten bei Veränderungen der Datenlage in Echtzeit aktualisiert werden.
Änderbarkeit | Komponenten des Systems sollten sich in wenigen Stunden erfolgreich ändern und testen lassen. 

## 1.3 Stakeholder

Projektteam | Arne Allwardt, Abdelrahman Moustafa Abdelrahman, Sebastian Feustel, Robin Wagner | Klar strukturierte Architektur, um das System effizient implementieren zu können. 
Prüferin | Prof. Schmidt | Übersicht über Architektur zum Abgleich der Projektergebnisse mit den Erwartungen.
Benutzer | * | Intuitives und funktionales System zur maximalen Kundenzufriedenheit.

# 2 Lösungsstrategie

1. Das System trennt Frontend und Backend vollständig voneinander. Konkret stellt das Backend Dienste über REST-Schnittstellen bereit, die vom Frontend aufgerufen werden. So kann das grafische Benutzerinterface (GUI) unabhängig von der Backend-Logik ausgetauscht oder aktualisiert werden, ohne andere Teile der Anwendung zu beeinträchtigen. 
2. Frontend und Backend sind zusätzlich über WebSockets verbunden, um Echtzeit-Datenupdates vom Backend zum Frontend zu senden. So werden Benutzer stets über Änderungen in Echtzeit informiert, bspw. bei der Verfügbarkeit von Tickets.
3. Das Frontend wurde mit der JavaScript-Bibliothek Vue.js realisiert. Sie wurde aufgrund ihrer Einfachheit, ihrer umfangreichen Dokumentation und dem großen Ökosystem an kompatiblen Bibliotheken ausgewählt. Vue.js basiert auf der Model-View-ViewModel-Architektur (MVVM), was die Änderbarkeit des Frontends verbessert.
4. Die Backend-Logik wurde mit der Programmiersprache Python umgesetzt. Sie ermöglicht aufgrund ihrer leicht zu verstehenden Syntax und der starken Erweiterbarkeit eine schnelle Entwicklung.
5. Das Backend basiert auf FastAPI, einem modernen Web-Framework für Python. FastAPI bietet eine hohe Performance durch die Verwendung des ASGI-Standards und unterstützt Echtzeitkommunikation über WebSockets. OpenAPI-Spezifikationen werden automatisch generiert, was die Änderbarkeit des Systems verbessert.
6. Daten werden in einer PostgreSQL-Datenbank gespeichert. Diese Technologie wurde aufgrund ihrer hohen Zuverlässigkeit, Skalierbarkeit und Unterstützung für strukturierte Daten ausgewählt. 
7. Für objektrelationale Abbildungen (ORM) wird das Python-Framework SQLModel verwendet. Es vereinfacht Interaktionen mit SQL-Datenbanken über Python-Code und wurde von denselben Entwicklern wie FastAPI entwickelt. Daher ist SQLModel die naheliegendste Wahl für ORM-Frameworks in FastAPI-Anwendungen.

# 3 Bausteinsicht

## 3.1 Gesamtsystem

[[/images/Bausteinsicht 1.svg|Bausteinsicht Gesamtsystem]]

EvenTom basiert auf einer klaren Trennung zwischen Client und Server. Clients nutzen das Frontend in Form einer Web-GUI zur Nutzung von EvenTom. Dieses sendet Anfragen an den Backend-Server, der die EvenTom-Anwendungslogik bereitstellt und dabei eine Datenbank zur Persistierung der Daten verwendet.

### Blackboxes

- **Frontend:** Präsentation von EvenTom über eine Web-GUI. Nimmt Benutzereingaben entgegen, sendet passende Anfragen zum Backend und stellt die JSON-Antwort des Backends dar.
- **Backend**: Verantwortlich für die Geschäftslogik der Anwendung. Verarbeitet Daten, führt komplexe Operationen aus und kommuniziert mit der Datenbank.
- **Datenbank**: Speichert die Daten der Anwendung dauerhaft. Diese Komponente ist für die Speicherung und das Management der Daten zuständig.

### Interfaces

- **Web-GUI**: Dies ist die grafische Benutzeroberfläche der Anwendung, die über einen Webbrowser zugänglich ist. Hier interagieren die Benutzer mit der Anwendung.
- **OAuth**: Verwendetes Authentifizierungsprotokoll. Es stellt sicher, dass nur autorisierte Benutzer Zugriff auf bestimmte Dienste haben. 
- **REST-API**: Ein API-Dienst, der es ermöglicht, über HTTP-Protokolle Daten zwischen Frontend und Backend zu senden und zu empfangen.
- **WebSocket**: Ermöglicht eine bidirektionale Kommunikation in Echtzeit zwischen Frontend und Backend. Wird verwendet, um Benutzern Live-Updates zu kritischen Informationen (z. B. verkaufte Tickets) weiterzuleiten.
- **SQL**: Abfragesprache, die verwendet wird, um mit der Datenbank zu interagieren. SQL wird verwendet, um Tabellen zu erstellen und Datensätze abzurufen, einzufügen, zu aktualisieren oder zu löschen.

## 3.2 Level 2

[[/images/Bausteinsicht 2.svg|Bausteinsicht Ebene 2]]

### Blackboxes

- **Views**: Präsentationsebene, die UI-Komponenten nutzt, um Daten anzuzeigen und Eingaben vom Nutzer entgegenzunehmen.
- **Components**: Wiederverwendbare UI-Komponenten (z. B. Anzeigen, Formularfelder), die in den Views verwendet werden.
- **Services**: Service-Klassen, die die Logik des Frontends kapseln, insbesondere API-Aufrufe.
- **API**: Hauptsächliche Anwendungslogik von EvenTom. Verarbeitung und Beantwortung von REST-Anfragen. Senden von Live-Updates über WebSockets. 
- **CRUD**: Datenbankzugriffsmethoden zum Erstellen, Lesen, Aktualisieren und Löschen von Datensätzen (Create, Read, Update, Delete). 
- **Models**: Definiert die Datenbank-Schemas und stellt verschiedene Modellvariationen für die einzelnen Tabellen bereit.
- **SQLModel**: Python-Framework für das ORM. Verwendet die Models zur Erstellung der Tabellen.

### Interfaces

- **UI-Komponenten**: Views verwenden wiederverwendbare Vue.js-Komponenten.
- **Service-Klassen**: Frontend-Logik ist in Klassenmethoden der Service-Klassen codiert. Die Components verwenden diese.
- **Datenbankzugriffs-Funktionen**: Funktionen aus CRUD bieten der API-Schicht verschiedenste Datenbankzugriffe an.
- **Schemas**: Modellvariationen der Tabellen werden verwendet, um festzulegen, welche Datenobjekte API entgegennimmt und zurückliefert. In CRUD werden die Models als Referenzen für die Tabellen verwendet.
- **DB-Session**: Von SQL-Model bereitgestellte Session für Datenbankzugriffe.

## 3.3 Level 3

### 3.3.1 Services

### 3.3.2 API

[[/images/Bausteinsicht 3.svg|Bausteinsicht Ebene 3]]

#### Komponenten

- **Routes**: Mit FastAPI implementierte REST-Schnittstellen, inklusive Fachlogik. 
- **Websockets**: Aufbau von WebSocket-Verbindungen. Tracking dieser Verbindungen, um das Senden von Updates an alle aktiven Frontends (Broadcasts) zu ermöglichen.

#### Interfaces

- **WebSocket-Manager**: Fachlogik verwendet eine globale Manager-Instanz zum Broadcast-Senden von Updates von kritischen Informationen (z. B. Ticket-Verkauf).

# 4 Laufzeitsicht

Das folgende Diagramm stellt die Interaktionen zwischen den Komponenten des Systems im Szenario "Ticket kaufen" dar. Dieses Beispiel dient als Gesamtüberblick über die wichtigsten Kommunikationen innerhalb von EvenTom. Der generelle Interaktionsablauf ist bei jedem anderen Szenario ähnlich.



Frontend-Blablabla. 

HTTP-Anfragen an den Backend-Server werden vom FastAPI-Router entgegengenommen und interpretiert. Daraufhin wird die entsprechende API-Schnittstelle in Routes angesprochen. In diesem Fall ist das die Route "/tickets/buy", die im Python-Code mit der Funktion buy_ticket assoziiert wird. Der POST-Request-Body, den FastAPI entgegennahm, steht der Funktion als Python-Objekt zur Verfügung. Die Funktion führt die relevante Anwendungslogik aus. An vielen Stellen werden Datenbankzugriffe benötigt: Abfrage der Voucher- und Event-Objekte basierend auf den in der Anfrage angegebenen IDs, Update des aktiven Benutzers mit geringerem Guthaben, Erstellung eines neuen Tickets und Löschen des verwendeten Gutscheins. Für diese werden passende Funktionen aus CRUD aufgerufen. Sie alle besitzen eine Referenz auf eine DB-Session, die für DB-Zugriffe verwendet wird. Diese wird von SQLModel bereitgestellt und stellt eine Schnittstelle von Python-Code zu SQL-Abfragen dar. Nach den CRUD-Aktionen verwendet die Funktion "buy_ticket" die globale ConnectionManager-Instanz, um allen aktiven Frontends über ihre jeweilige WebSocket-Verbindung den Ticketkauf mitzuteilen (nicht im Diagramm). Schließlich wird ein TicketPurchaseResponse-Objekt von der Funktion zurückgegeben. Dieses wird von FastAPI in ein JSON-Objekt konvertiert und im Body einer HTTP-Antwort an das Frontend gesendet.

# 5. Querschnittliche Konzepte

## 5.1 Generelle Konzepte

- **DRY (Don’t Repeat Yourself)**: Code-Duplizierungen werden vermieden, um die Wartbarkeit zu erhöhen und Fehlerquellen zu minimieren.
- **KISS (Keep It Simple, Stupid)**: Das System wird so einfach wie möglich gehalten, um unnötige Komplexität zu vermeiden und die Verständlichkeit zu fördern.
- **Dokumentation**: Wichtige Entwicklungsprozesse (z. B. auszuführende Skripts) werden in README-Dateien dokumentiert, damit zukünftige Entwickler schnell in das System einsteigen können.
- Zur kollaborativen Softwareentwicklung wird GitHub verwendet. 

## 5.2 Frontend

### 5.2.1 Dateibenennung
- Dateien für Unterseiten enden immer auf ...View (z. B. `EventPageView.vue`), um klar zu kennzeichnen, dass es sich um eine vollständige Seite handelt.
- Komponenten erhalten einen Suffix, der beschreibt, was sie tun, z. B. ...Form, ...Card (z. B. `TicketForm.vue` oder `EventCard.vue`).
- Unterseiten und Komponenten sind in getrennten Ordnern organisiert. Die Dateinamen beginnen mit Abkürzungen, die die Rolle des Benutzers kennzeichnen, für die die Seite oder Komponente sichtbar ist, z. B. A für Admin, C für Customer, EM für EventManager und EC für EventCreator (z. B. `AUserList` für das Dashboard eines Kunden).
- Komponenten für eine Seite befinden sich immer in einem Ordner, der nach der Seite benannt ist, was die Struktur übersichtlich hält.

### 5.2.2 Testbarkeit und Modularität
- Komponenten sind so konzipiert, dass sie jeweils nur eine Funktion erfüllen (Single Responsibility Principle). Jede Komponente ist dafür verantwortlich, eine einzelne Ansicht oder Funktion zu verwalten, ohne unnötige Logik zu enthalten.
- Standardkomponenten wie Buttons, Input-Felder oder Header und Footer wurden im Voraus definiert, um die Wiederverwendbarkeit zu fördern.
- Logik wird aus den Komponenten in Services ausgelagert. Dadurch wird der Code modularer, besser testbar und einfacher wartbar. Die Komponenten sind verantwortlich dafür, Objekte zu aktualisieren und darzustellen, wissen aber nicht, wie die Daten in den Services verarbeitet werden.
- Tests befinden sich in einem eigenen Ordner, der die Struktur des Projekts widerspiegelt. Für Tests wird das Framework Vitest verwendet.

### 5.2.3 Dateistruktur
- Jede Datei einer Komponente enthält immer zuerst den `<script setup>`, dann den `<template>` und schließlich den `<style scoped>`-Tag. Diese Struktur sorgt für eine einheitliche Organisation und Lesbarkeit.
- **Services** werden als statische **Klassen** definiert, da sie unabhängig vom Zustand der Anwendung oder einzelner Komponenten fungieren.

### 5.2.4 State Management
- Der **Zustand** der Anwendung bezieht sich hauptsächlich darauf, welche Rolle der aktuell eingeloggt Benutzer hat und welches **Authentication Token** er besitzt. Diese Informationen werden im **LocalStorage** gespeichert und mit **Pinia**, einer State-Management-Bibliothek für Vue.js, verwaltet.
  - **Warum ist das nicht optimal?**
    - Die Speicherung im **LocalStorage** ist **nicht sicher**, da die Daten im Browser des Benutzers gespeichert werden und somit für Angreifer zugänglich sind, wenn der Benutzer das Gerät nicht ausreichend sichert.
    - Es gibt keine **Verschlüsselung** der gespeicherten Daten, was bedeutet, dass das Token leicht abgefangen und missbraucht werden könnte, falls ein Angreifer Zugriff auf den LocalStorage erhält.
    - Für den Prototypen reicht diese Lösung aus, aber in einer produktiven Umgebung sollte eine sicherere Methode wie **HttpOnly Cookies** oder **Token-Authentifizierung** in Verbindung mit sicheren Server-Session-Management-Methoden verwendet werden.

### 5.2.5 Benutzerfreundlichkeit und Usability
- Jede Seite folgt einem ähnlichen **Layout**, um eine konsistente und einfache Benutzererfahrung zu gewährleisten.
- Den verschiedenen Benutzerrollen (Admin, Customer, EventCreator, EventManager) wird jeweils eine **eindeutige Farbgestaltung** zugewiesen. Diese visuelle Unterscheidung hilft den Benutzern, ihre aktuelle Rolle schnell zu erkennen und sich in der Anwendung besser zurechtzufinden.

## 5.3 Backend

### 5.3.1 Sicherheit
- Das Backend verwendet JWT (JSON Web Tokens) zur Authentifizierung. Benutzer müssen sich anmelden, um ein Token zu erhalten, das sie in den Header nachfolgender Anfragen einfügen müssen.
  - Die Autorisierung ist rollenbasiert, mit Rollen wie Admin, Kunde, Event-Manager und Event-Ersteller. Jede Rolle hat spezifische Berechtigungen und Zugriffsrechte.
- SQLModel wird zur Datenvalidierung verwendet. Es stellt sicher, dass die vom Frontend empfangenen Daten gültig sind und dem erwarteten Schema entsprechen.
- Sensible Informationen wie Passwörter werden vor der Speicherung in der Datenbank mit bcrypt gehasht.

### 5.3.2 Architektur- und Designmuster
- Das Backend besteht grundlegend aus zwei Schichten: Businesslogik (in Routes) und Datenbankzugriff (in CRUD). Die Businesslogik-Schicht verwendet keinerlei Frameworks für Datenbankzugriffe, während die Datenbankzugriffs-Schicht konkrete DB-Zugriffe in Form von möglichst kleinen Funktionen anbietet.
- Das Dependency Injection-System von FastAPI wird verwendet, um Abhängigkeiten wie Datenbanksitzungen und Authentifizierung zu verwalten.

### 5.3.3 Entwicklung
- Im Python-Backend werden ruff und mypy für Code-Linting und -Formatierung verwendet, um die Code-Qualität sicherzustellen.
- Unit-Tests werden mit pytest geschrieben und die Testabdeckung wird mit coverage gemessen.
- Datenbankmigrationen werden mit Alembic verwaltet. Migrationen werden erstellt und angewendet, um das Datenbankschema mit den Anwendungsmodellen synchron zu halten.
- GitHub Actions werden verwendet, um bei jedem Commit automatisch Linting und Testing auszuführen.

### 5.3.4 Betrieb
- Das Backend wird mit Docker containerisiert.
- Konfigurationseinstellungen werden mit Umgebungsvariablen in einer .env-Datei verwaltet. 

# 6. Architekturentscheidungen

In diesem Kapitel werden die wichtigsten Architekturentscheidungen für das EventTom-System dokumentiert. Diese Entscheidungen betreffen die Kommunikationsschnittstellen, die Wahl der Technologien und Architekturmuster sowie die Strukturierung des Systems. Jede Entscheidung wird mit ihrer Motivation und den daraus resultierenden Konsequenzen erläutert.

Eine Übersicht über die Architektur kann folgender Abbildung entnommen werden:

[[/images/architecture_draft.png|Bild Architekturentwurf]]

- **Vue.js**: Ist ein bekanntes und bei vielen Entwickler belibtes Javascriptframework. Zudem hatten wir ein Entwickler der schon Erfahrung damit hatte.
- **Vite**: optimiert die Build-Zeit, bittet ein automatischem Laden durch Hot Module Replacement (HMR) und auch einen optimierten finalen Build.
- **axios**: eine schnelle Möglichkeit, HTTP-Anfragen zu erstellen,
- **FastAPI**: eine moderne, schnelle und intuitive Web-Framework, bietet eine automatisierter Dokumentation, eine einfacher Integration von Datenvalidierung. Zudem hatten wir zwei Entwickler im Team mit Python Erfahrung.
- **SQLAlchemy**: mächtiges ORM (Object-Relational Mapping) Framework die Arbeit mit Datenbanken erleichtert, indem es SQL-Abfragen abstrahiert und eine objektorientierte Schnittstelle bietet, die sowohl Flexibilität als auch Effizienz ermöglicht.


## 6.1 Kommunikationsschnittstellen

### 6.1.1 Entscheidung: Verwendung von REST API
- **Kontext**: REST ist eine weit verbreitete Technologie für die Kommunikation zwischen Frontend und Backend. Es bietet eine klare Trennung und Flexibilität.
- **Entscheidung**: Es wurde beschlossen, REST als Kommunikationsschnittstelle zwischen Frontend und Backend zu nutzen.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Lose Kopplung zwischen Frontend und Backend, was die Wartbarkeit erhöht und den Austausch von Komponenten vereinfacht.
  - **Negativ**: Für Echtzeitdaten ist REST nicht ideal, da es keine dauerhafte Verbindung aufrechterhält und keine Echtzeitaktualisierungen ermöglicht.
  
### 6.1.2 Entscheidung: Verwendung von WebSockets für Echtzeitkommunikation
- **Kontext**: Das System benötigt Echtzeit-Updates, z. B. für Benachrichtigungen oder Chats, was REST allein nicht ausreichend abdeckt.
- **Entscheidung**: Die Entscheidung fiel auf die Verwendung von WebSockets für die Echtzeitkommunikation.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: WebSockets ermöglichen eine ständige Verbindung und schnelle Datenaktualisierungen, wodurch Echtzeit-Interaktionen ermöglicht werden. Sie ergänzen die REST API und stellen so eine sinnvolle Erweiterung der Architektur dar.
  - **Negativ**: Erhöhte Komplexität und zusätzlicher Overhead, da WebSocket-Verbindungen ständig offen bleiben müssen.

## 6.2 Client-Server-Kommunikation

### 6.2.1 Entscheidung: Trennung von Frontend und Backend
- **Kontext**: Die Trennung von Frontend und Backend sorgt für Flexibilität, Skalierbarkeit und bessere Wartbarkeit des Systems.
- **Entscheidung**: Das Frontend wird vollständig vom Backend getrennt entwickelt und gehostet.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Unabhängige Teams können an Frontend und Backend arbeiten, was die Entwicklung beschleunigt und die Wartung erleichtert.
  - **Negativ**: Mögliche Latenzen oder Synchronisierungsprobleme zwischen den beiden Systemteilen.
  - **Neutral**: Ermöglicht die Verwendung unterschiedlicher Technologien (z. B. Vue.js für das Frontend, FastAPI für das Backend).

## 6.3 Frontend-Architektur

### 6.3.1 Entscheidung: Verwendung von Vue.js für das Frontend
- **Kontext**: Vue.js bietet eine flexible und leichtgewichtige Lösung für die Entwicklung des Frontends und implementiert das MVVM-Pattern. Die Verwendung von Komponenten sorgt für eine bessere Strukturierung des Projektes in einzelne Bestandteile nach ihren Aufgaben.
- **Entscheidung**: Es wurde entschieden, Vue.js als Frontend-Technologie zu verwenden.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Vue.js bietet eine klare Trennung zwischen View, ViewModel und Model, was die Testbarkeit und Wartbarkeit fördert. Das Data Binding zwischen Model und View durch das ViewModel ermöglicht eine einfache Aktualisierung der Models bzw. der View ohne selbst EventListener implementieren zu müssen. Zusätzlich können Komponenten definiert werden, welche das **Single Responsibility Principle** umsetzen können.
  - **Negativ**: Für sehr komplexe Anwendungen könnte Vue.js mit vielen Abhängigkeiten und Komponenten an seine Grenzen stoßen. Zudem wird die Logik in Komponenten nicht zwangsläufig von der Darstellung getrennt, was allerdings durch die Verwendung von Services umgangen werden kann. 

### 6.3.2 Entscheidung: Verwendung von Pinia im Kombination mit LocalStorage für State Management im Frontend
- **Kontext**: Für den Prototypen war es notwendig, den aktuellen Benutzerstatus (z. B. Rolle, Authentifizierungs-Token) einfach und schnell zu speichern und über die ganze Anwendung hinweg verfügbar zu machen.
- **Entscheidung**: Der Zustand der Anwendung wird im LocalStorage gespeichert und mit Pinia verwaltet.
- **Status**: Akzeptiert (für den Prototyp)
- **Konsequenzen**:
  - **Positiv**: Einfache Implementierung und schnelle Entwicklung des Prototyps. Der Zustand kann im Browser gespeichert werden und Pinia sorgt für Data Binding zwischen Zustand und View.
  - **Negativ**: LocalStorage ist **nicht sicher** für die Speicherung sensibler Daten, da es im Browser zugänglich ist und keine Verschlüsselung bietet.

## 6.4 Backend-Architektur

### 6.4.1 Entscheidung: Verwendung von FastAPI für das Backend
- **Kontext**: FastAPI bietet eine hohe Performance, eine saubere API-Definition und ist gut geeignet für die Entwicklung von Web-APIs.
- **Entscheidung**: Es wurde entschieden, FastAPI für das Backend zu verwenden.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: FastAPI bietet eine hohe Performance und ist einfach zu verwenden. Die automatische Dokumentation (OpenAPI) spart Zeit und Aufwand. Zusätzlich können WebSockets einfach verwendet werden.
  - **Negativ**: FastAPI ist noch relativ neu, was bedeutet, dass es in einigen Bereichen möglicherweise weniger ausgereift ist als ältere Frameworks.
  - **Neutral**: FastAPI ist in der Python-Community gut etabliert und hat eine starke Dokumentation und ein aktives Support-Netzwerk.

### 6.4.2 Entscheidung: Verwendung von SQLAlchemy als ORM
- **Kontext**: SQLAlchemy bietet eine leistungsfähige und flexible Möglichkeit, auf Datenbanken zuzugreifen und ermöglicht eine einfache Integration in FastAPI.
- **Entscheidung**: SQLAlchemy wird als ORM für den Datenzugriff im Backend verwendet.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Ermöglicht eine saubere Trennung zwischen Datenmodell und Datenbankabfragen, fördert die Wartbarkeit und erleichtert das Testen.
  - **Negativ**: Ein zusätzliches Abstraktionslayer kann bei komplexen Datenabfragen zu Performance-Einbußen führen.

# 7 Qualitätsanforderungen

## 7.1 Qualitätsanforderungen

Der folgende Quality Attribute Utility Tree wurde im ATAM erarbeitet und stellt die Qualitätsszenarien aus dem Anforderungsdokument strukturiert dar. Bei jedem Szenario steht die Priorisierung des Kunden (aus dem Anforderungsdokument) und die Abschätzung des Entwicklungsaufwands durch die Entwickler.
[[/images/quality_attribute_utility_tree.png|Bild Quality Attribute Utility Tree]]

## 7.2 Qualitätsszenarien

Nachfolgend werden die Szenarien näher beschrieben, entsprechend des Anforderungsdokuments.

| **Qualitätsattribut** | **Stimulus** | **Kontext** | **Antwort** | **Antwortmetrik** |
|-----------------------|--------------|--------------|-------------|------------------|
| **Modifiability** | Der Entwickler soll ein neues GUI integrieren | Design- und Implementierungsphase | Das GUI ist integriert. | Das GUI ist integriert und erfolgreich getestet in **max. 2 Stunden**. (Voraussetzung: Das „neue“ GUI ist implementiert und getestet. Die Schnittstellen zur Anwendungsebenen sind vorhanden, implementiert und getestet.) Es sollen keine weiteren Komponenten des Systems betroffen sein. |
| **Modifiability** | Der Entwickler ändert ein GUI | Design- und Implementierungsphase | Das GUI ist geändert. | Das GUI ist geändert und erfolgreich getestet in **max. 2 Stunden**. Es sollen keine weiteren Komponenten des Systems, insbesondere GUIs betroffen sein. |
| **Modifiability** | Der Entwickler ändert eine Komponente | Design- und Implementierungsphase | Die Komponente ist geändert. | Die Komponente ist geändert und erfolgreich getestet in **max. 4 Stunden**. Es sollen keine weiteren Komponenten des Systems und auch GUIs betroffen sein. |
| **Testability** | Eine Komponente soll getestet werden. | Implementierungs- oder Wartungsphase | Der Entwickler kann Unit-Tests für die Komponente entwickeln und ausführen | innerhalb **2 Stunden**. Die Tests können automatisch durchgeführt werden. | 
| **Usability** | Tickets kaufen | Normalmodus (1000 Benutzer gleichzeitig) | Der Kauf konnte erfolgreich aufgegeben werden und das Eventmanagement ist benachrichtigt. | Der Anwender findet bei der ersten Benutzung (ohne Anleitung) alle Angaben zum Kauf innerhalb **unter 1 Sekunde**. |
| **Usability** | Gutschein einlösen | Normalmodus | Der Anwender kann den Gutschein und den möglichen Preisvorteil sehen und beurteilen, ob er diesen einlöst | in dem er zwischen **mindestens zwei** verschiedenen Darstellungen (z. B. Hervorhebung von Werten, Diagrammen, ...) wählen kann. | 
| **Usability** | Tickets verkauft | Normalmodus (1000 Benutzer gleichzeitig) | Das Eventmanagement sieht die Abweichung vom Schwellwert für die Anzahl verkaufter Tickets eines Events und kann diese sofort beurteilen | in dem er zwischen **mindestens zwei** verschiedenen Darstellungen (z. B. Hervorhebung von Werten, Diagrammen, ...) wählen kann. |
| **Usability** | Tickets verkauft | Normalmodus (1000 Benutzer gleichzeitig) | Die Anzahl der verfügbaren Tickets des Events ist aktualisiert und | die anderen aktiven Kunden sehen **ohne weitere Interaktion** die neues Anzahl für diesen Event. |
| **Usability** | Event eingegeben | Normalmodus (1000 Benutzer gleichzeitig) | Das Event ist eingegeben und | die aktiven Kunden sehen **ohne weitere Interaktion** dieses neuen Event. | 
| **Security** | Zugriff auf einen bestimmten Service | System ist verfügbar und offen | Der Zugriff wird gewährt. | innerhalb von **0,5 Sekunden** |
| **Modifiability und Portability** | Der Entwickler soll das GUI für eine neue Plattform (PDA, Handy, Internet, Anwendung etc.) integrieren | Design- und Implementierungsphase | Das GUI für die neue Plattform wurde integriert. | Das Portieren auf die neue GUI-Plattform darf inklusive Testen **max. 4 Stunden** dauern. (Voraussetzung: Das „neue“ GUI ist implementiert und getestet.) Es sollen keine weiteren Komponenten des Systems betroffen sein. | 

# 8 Risiken und technische Schulden 

In diesem Kapitel werden die identifizierten Risiken und technischen Schulden für die EventTom-Architektur anhand ausgewählter Anforderungen des im ATAM erarbeiteten _Quality Attiribute Responsibility Tree_ zusammengefasst. Ziel ist es, mögliche Herausforderungen frühzeitig zu erkennen, Maßnahmen zur Risikominderung zu definieren und langfristige Optimierungen vorzuschlagen. 

## 8.1 Sensitivity Points, Risks und Tradeoffs

### Qualitätsattribut 1: Neues GUI ist in 2h integriert
- **Architekturentscheidung**: Trennung von Frontend und Backend via REST API, MVC Architektur
- **Sensitivity Point**: Alle Anforderungen, die der _Modifizierbarkeit_ zugeordnet werden können sind in gewisser Hinsicht sensitivity points. Das liegt daran, dass die einfache Integration eines neuen GUIs eine Trennung von Frontend und Backend fordert und diese Trennung die Modifizierbarkeit deutlich verbessert also einen hohen Einfluss auf diese Anforderungen hat. Zu diesen Anforderungen gehören zum Beispiel _"Änderung am GUI ist in 2h erledigt"_ oder _"Änderung Komponente hat keinen Einfluss auf GUI oder andere Komponente"_
- **Riks**: Die Andwendungsfälle, die der _Interaktivität_ zugeordnet werden wie _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ und _"Kunden sehen neue Events in Echtzeit"_ stellen potenzielle Risiken dar. Das liegt daran, dass die Trennung von Frontend und Backend durch die Verwendung einer REST API zu Latenzen bei der Kommunikation zwischen Frontend und Backend führt.
- **Tradeoff**: Insgesamt werden die Anforderungen für _Modifizierbarkeit_ von der Architekturentscheidung positiv und die der _Interaktivität_ negativ beeinflusst.

### Qualitätsattribut 2: Änderung im GUI ist in 2std beendet
- **Architekturentscheidung**: Verwendung von Vue.js als Frontend Framework
- **Risks**: Vor allem der Anwendungsfall _"Entwickler kann Anwendung in max 4h auf neue Plattform portieren"_ stellt hier eine Risk dar. Das liegt daran, dass sich Vue.js möglicherweise nicht für die Verwendung auf anderen Plattformen eignet, da es für Desktop und mobile Webapps ausgelegt ist.
- **Tradeoff**: Anforderungen der _Modifizierbarkeit_ wie _"Neues GUI ist in 2h integriert"_ profitieren von der Entscheidung, ein leichtegewichtiges und anpassbares Framework wie Vue.js zu verwendent.

### Qualitätsattribut 3: Änderung einer Komponente ist in 4h erledigt
- **Architekturentscheidung**: Verwendung von FastAPI als Backend Framework
- **Sensitivity Point**: TODO
- **Risks**: TODO
- **Tradeoff**: TODO

### Qualitätsattribut 4: Zugriff auf Komponenten nur für berechtigte Nutzer in unter 0,5 Sekunden
- **Architekturentscheidung**: Validierung des Tokens und der Rolle im Backend
- **Sensitivity Point**: Die Architekturentscheidung erhöht die Sicherheit, sorgt aber für Einbuße bei der Perfomance
- **Risks**: Die Validierung des Tokens im Backend ist langsamer, als wenn es direkt im Frontend validiert wird. Daher hat diese Architekturentscheidung eine Auswirkung auf Qualitätsattribute, die von der Performance des Systems abhängen wie _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ und _"Kunden sehen neue Events in Echtzeit"_. Außerdem stellt die Speicherung der Rolle und des Tokens im Frontend im LocalStorage ein gewisses Sicherheitsrisiko dar.
- **Tradeoff**: Da die Sicherheit von dieser Architekturentscheidung positiv und aber die Performance negativ beeinflusst wird handelt es sich um ein Tradeoff zwischen den Qualitätsattributen _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ und _"Kunden sehen neue Events in Echtzeit"_ sowie _"Zugriff auf Komponente nur für berechtigte Nutzer in unter 0,5 Sekunden"_

### Qualitätsattribut 5: Portierung der Anwendung auf neue Plattformen in max. 4 Stunden
- **Architekturentscheidung**: Vue.js als Frontend und FastAPI als Backend Framework in Kombination mit der MVC Architektur und REST API
- **Sensitivity Point**: Die Verwendung einer MVC Architektur erhöht die Modularität, beeinflusst aber die Performance negativ durch die Verwendung der REST API
- **Risks**: Die Aufteilung der Anwendung in MVC erhöht die Latenz, da eine REST API für den Austausch der Daten verwendet wird. Daher hat diese Architekturentscheidung eine Auswirkung auf Qualitätsattribute, die von der Performance des Systems abhängen wie _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ und _"Kunden sehen neue Events in Echtzeit"_.
- **Tradeoff**: Die Verwendung standardisierter Frameworks (Vue.js, FastAPI) reduziert den Anpassungsaufwand, da beide unabhängig voneinander auf die neue Plattform portiert werden können. Zudem haben sie einen positiven Einfluss auf Qualitätsattribute der _Modifizierbarkeit_ wie _"Änderung am GUI ist in 2h erledigt"_ oder _"Änderung Komponente hat keinen Einfluss auf GUI oder andere Komponente"_. Andererseits, beeinflusst der Datenaustausch über die REST API die Performance negativ, da so eine gewisse Latenz entsteht. Zu diesen Qualitätsattributen gehören zum Beispiel _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ und _"Kunden sehen neue Events in Echtzeit"_ sowie _"Zugriff auf Komponente nur für berechtigte Nutzer in unter 0,5 Sekunden"_

### Qualitätsattribut 6: Kunden sehen neue Events in Echtzeit
- **Architekturentscheidungen**: Verwendung von WebSockets und Verwendung von Vue.js als Frontend Framework
- **Sensitivity Points**: Echtzeit-Kommunikation hängt von der Performance der WebSocket-Library und
deren Integration in das Frontend ab.
- **Risks**: Wenn WebSocket nicht effizient implementiert ist, könnten Verzögerungen
auftreten. Daher kann das Qualitätsattribut _"Zugriff auf Komponente nur für berechtigte Nutzer in unter 0,5 Sekunden"_ negativ beeinflusst werden
- **Tradeoff**: WebSockets bieten eine hohe Interaktivität, erhöhen jedoch die Komplexität im Vergleich zu REST. Bei unvorsichtiger Anpassung der Schnittstellen könnte eine Anpassung im Backend unvorhergesehene Auswirkungen auf das Frontend haben. Allerdings kann nur durch die Verwendung von Websockets das Qualitätsattribut _"Kunde sieht Anzahl verfügbarer Tickets in Echtzeit"_ erfüllt werden, da Echtzeitanwendungen nur per REST API nicht möglich sind.

## 8.2 Technische Schulden

### 1. Modularität des Frontends
- **Schuld**: Die Gliederung des Frontends in verschiedene der Komponenten ist für die Integration entscheidend. Eine unzureichende Trennung der Logik und der Darstellung der Komponente selbst kann die Wartbarkeit verringern und unerwartete Nebeneffekte erzeugen.
- **Auswirkung**: Erhöhte Zeit für zukünftige Änderungen und Integrationen.
- **Maßnahme**: Sicherstellung, dass alle Komponenten klar getrennt und gut dokumentiert sind. Zudem sollte die Logik in den Komponenten von der Darstellung getrennt werden.

### 2. State Management im Frontend
- **Schuld**: Die Speicherung von Rollen und Authentifizierungsdaten im LocalStorage ist unsicher.
- **Auswirkung**: Sicherheitsrisiken durch Zugriff auf sensible Daten im Browser.
- **Maßnahme**: Übergang zu einem serverseitigen State Management in der Produktion.

### 3. WebSocket-Integration
- **Schuld**: Eine ineffiziente Integration der WebSocket-Library kann die Performance beeinträchtigen.
- **Auswirkung**: Verzögerungen bei Echtzeitupdates und schlechtere Benutzererfahrung.
- **Maßnahme**: Performance-Tests und Validierung der WebSocket-Implementierung.

## 8.3 Strategien zur Risikominderung

1. **Dokumentation verbessern**: Sicherstellen, dass alle Komponenten und Schnittstellen gut dokumentiert sind, um die Modularität zu gewährleisten.
2. **Testing erweitern**: Automatisierte Tests für State Management, WebSocket-Kommunikation und REST API-Integration einführen.
3. **Sicherheitslücken schließen**: Übergang von Frontend-basierter Rechteverwaltung zu serverseitiger Validierung.
