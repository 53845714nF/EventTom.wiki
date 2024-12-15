Dokumentation für EvenTom nach dem [arc42 Template](https://www.arc42.de/overview/)

Die Ergebnisse des ATAM werden für die Kapitel 6-8 benötigt.

# 1 Einführung und Ziele

Das Eventmanagement-System **EventTom** wird entwickelt, um die Planung, Verwaltung und Durchführung von Events zu vereinfachen. Die Software soll zentrale Funktionen wie Ticketverkauf, Kunden- und Mitarbeitermanagement sowie die Verwaltung von Veranstaltungen und deren Ausstattung bieten. Ein besonderes Alleinstellungsmerkmal ist das **Benachrichtigungsmanagement**, welches den Benutzern sofort aktuelle Daten zur Verfügung stellt.

## 1.1 Ziele der Architektur
- **Mandantenfähigkeit**: EventTom soll mehrere Mandanten gleichzeitig unterstützen.
- **Modularität und Flexibilität**: Die Architektur muss flexibel und wartbar sein. Insbesondere sollen die GUI und die Anwendungslogik unabhängig voneinander entwickelt, geändert und ausgetauscht werden können.
- **Verwendung bewährter Architekturmuster**: Das System basiert auf einer **MV***-Architektur, um klare Trennung der Verantwortlichkeiten zu gewährleisten.
- **Prototypische Umsetzung**: Die Machbarkeit der Anforderungen wird durch die Entwicklung eines Prototyps demonstriert, einschließlich:
  - Implementierung einer grafischen Benutzeroberfläche (GUI).
  - Entwicklung der Anwendungslogik mit Berücksichtigung der Zusammenarbeit zwischen GUI und Backend.
  - Berücksichtigung der Persistierung, auch wenn diese im Prototyp nur minimal umgesetzt wird.

## 1.2 Hauptnutzen
- **Effizientes Management von Events**: Durch sofortige Aktualisierung und Verfügbarkeit von Informationen.
- **Verbesserte Benutzerfreundlichkeit und Anpassbarkeit**: Durch klare Modularisierung.
- **Zukunftssicherheit**: Durch die Möglichkeit, neue GUIs und Funktionen schnell zu integrieren.

Die Architektur von EventTom zielt darauf ab, ein robustes, erweiterbares und modernes Eventmanagement-System bereitzustellen, das den Anforderungen verschiedener Benutzergruppen (z. B. Kunden, Eventmanager) gerecht wird.


# 2 Lösungsstrategie

Die Architektur von EventTom wurde so gestaltet, dass sie flexibel, modular und wartbar ist. Um diese Anforderungen zu erfüllen, basiert das System auf einer klaren Trennung zwischen Frontend und Backend sowie auf bewährten Technologien und Architekturmustern.

## 2.1 Trennung von Frontend und Backend
Das System trennt Frontend und Backend vollständig voneinander. Diese Trennung ermöglicht, dass das grafische Benutzerinterface (GUI) unabhängig von der Backend-Logik ausgetauscht oder aktualisiert werden kann, ohne andere Teile der Anwendung zu beeinträchtigen. Frontend, Backend und Datenbank bilden im abstrakteren Sinn eine Model-View-Controller Architektur.

## 2.2 Kommunikation zwischen Frontend und Backend
Für die Kommunikation zwischen Frontend und Backend wird eine standardisierte **REST API** verwendet. Zusätzlich werden **WebSockets** eingesetzt, um Echtzeitaktualisierungen zu gewährleisten. Diese Technologien stellen sicher, dass Benutzer stets über Änderungen, wie beispielsweise die Verfügbarkeit von Tickets, in Echtzeit informiert werden.

## 2.3 Frontend: Vue.js
Das Frontend wird mit **Vue.js** realisiert. Diese JavaScript-Bibliothek wurde aufgrund ihrer Einfachheit, umfangreichen Dokumentation und dem großen Ökosystem an Bibliotheken ausgewählt. Vue.js basiert auf der **Model-View-ViewModel (MVVM)**-Architektur.

## 2.4 Backend: FastAPI
Das Backend basiert auf **FastAPI**, einem modernen Framework, das auf der Programmiersprache Python aufbaut. FastAPI bietet eine hohe Performance durch die Verwendung des ASGI-Standards und unterstützt nativ Echtzeitkommunikation über WebSockets. Weitere Vorteile von FastAPI sind:
- **Automatische API-Dokumentation**: OpenAPI-Spezifikationen werden direkt generiert, was die Integration erleichtert.
- **Hohe Geschwindigkeit und Effizienz**: FastAPI gehört zu den performanteren Python-Frameworks.

## 2.5 Datenbank: PostgreSQL
Die Daten werden in einer **PostgreSQL-Datenbank** gespeichert. Diese Technologie wurde aufgrund ihrer hohen Zuverlässigkeit, Skalierbarkeit und Unterstützung für strukturierte Daten ausgewählt. PostgreSQL ermöglicht effiziente Datenverarbeitung, einschließlich komplexer Abfragen und Transaktionen.

# 3 Bausteinsicht

## 3.1 Schnittstellen

# 4 Laufzeitsicht

# 5. Querschnittliche Konzepte

Da Frontend und Backend getrennt entwickelt wurden, gibt es jeweils spezifische Konzepte, die in den Bereichen berücksichtigt wurden. Es gibt jedoch auch grundlegende Prinzipien, die das gesamte System betreffen. Nachfolgend werden grundlegende Konzepte erläutert, gefolgt von Konzepten des Frontends und des Backends.

## 5.1 Generelle Konzepte

- **DRY (Don’t Repeat Yourself)**: Code-Duplizierungen werden vermieden, um die Wartbarkeit zu erhöhen und Fehlerquellen zu minimieren.
- **KISS (Keep It Simple, Stupid)**: Das System wird so einfach wie möglich gehalten, um unnötige Komplexität zu vermeiden und die Verständlichkeit zu fördern.
- **Dokumentation**: Jede wichtige Funktion und jedes Modul wird durch **README-Dateien** dokumentiert, um die Wartbarkeit des Systems zu verbessern. Diese Dokumentationen sollen sicherstellen, dass zukünftige Entwickler schnell in das System einsteigen können.
- **Kommentierung des Codes**: Funktionen und wichtige Logik werden ausführlich kommentiert, um sicherzustellen, dass neue Entwickler schnell die Struktur und Funktionsweise des Codes verstehen können und der Code insgesamt leichter lesbar bleibt.

## 5.2 Frontend

Das Frontend von EventTom wurde mit Vue.js entwickelt, wobei verschiedene Konzepte berücksichtigt wurden, um den Code modular, wartbar und testbar zu halten.

### 5.2.1 Dateibenennung
- Dateien für **Unterseiten** enden immer auf **...View** (z. B. `EventPageView.vue`), um klar zu kennzeichnen, dass es sich um eine vollständige Seite handelt.
- **Komponenten** erhalten einen Suffix, der beschreibt, was sie tun, z. B. **...Form**, **...Card** (z. B. `TicketForm.vue` oder `EventCard.vue`).
- Unterseiten und Komponenten sind in getrennten Ordnern organisiert. Die Dateinamen beginnen mit Abkürzungen, die die Rolle des Benutzers kennzeichnen, für die die Seite oder Komponente sichtbar ist, z. B. **A** für Admin, **C** für Customer, **EM** für EventManager und **EC** für EventCreator (z. B. `AUserList` für das Dashboard eines Kunden).
- Komponenten für eine Seite befinden sich immer in einem Ordner, der nach der Seite benannt ist, was die Struktur übersichtlich hält.

### 5.2.2 Testbarkeit und Modularität
- Komponenten sind so konzipiert, dass sie jeweils nur eine Funktion erfüllen (Single Responsibility Principle). Jede Komponente ist dafür verantwortlich, eine einzelne Ansicht oder Funktion zu verwalten, ohne unnötige Logik zu enthalten.
- **Standardkomponenten** wie Buttons, Input-Felder oder Header und Footer wurden im Voraus definiert, um die Wiederverwendbarkeit zu fördern.
- **Logik** wird aus den Komponenten in **Services** ausgelagert. Dadurch wird der Code modularer, besser testbar und einfacher wartbar. Die Komponenten sind verantwortlich dafür, Objekte zu aktualisieren und darzustellen, wissen aber nicht, wie die Daten in den Services verarbeitet werden.
- **Tests** befinden sich in einem eigenen Ordner, der die Struktur des Projekts widerspiegelt. Für Tests wird das Framework **Vitest** verwendet.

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

TODO

# 6. Architekturentscheidungen

In diesem Kapitel werden die wichtigsten Architekturentscheidungen für das EventTom-System dokumentiert. Diese Entscheidungen betreffen die Kommunikationsschnittstellen, die Wahl der Technologien und Architekturmuster sowie die Strukturierung des Systems. Jede Entscheidung wird mit ihrer Motivation, den Konsequenzen und möglichen Optimierungspotenzialen erläutert.

## 6.1 Kommunikationsschnittstellen

### 6.1.1 Entscheidung: Verwendung von REST API
- **Kontext**: REST ist eine weit verbreitete Technologie für die Kommunikation zwischen Frontend und Backend. Es bietet eine klare Trennung und Flexibilität.
- **Entscheidung**: Es wurde beschlossen, REST als Kommunikationsschnittstelle zwischen Frontend und Backend zu nutzen.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Lose Kopplung zwischen Frontend und Backend, was die Wartbarkeit erhöht und den Austausch von Komponenten vereinfacht.
  - **Negativ**: Für Echtzeitdaten ist REST nicht ideal, da es keine dauerhafte Verbindung aufrechterhält und keine Echtzeitaktualisierungen ermöglicht.
  - **Neutral**: Eine klare Trennung zwischen den Systemteilen erleichtert die Skalierung und Wartung.
  
### 6.1.2 Entscheidung: Verwendung von WebSockets für Echtzeitkommunikation
- **Kontext**: Das System benötigt Echtzeit-Updates, z. B. für Benachrichtigungen oder Chats, was REST allein nicht ausreichend abdeckt.
- **Entscheidung**: Die Entscheidung fiel auf die Verwendung von WebSockets für die Echtzeitkommunikation.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: WebSockets ermöglichen eine ständige Verbindung und schnelle Datenaktualisierungen, wodurch Echtzeit-Interaktionen ermöglicht werden.
  - **Negativ**: Erhöhte Komplexität und zusätzlicher Overhead, da WebSocket-Verbindungen ständig offen bleiben müssen.
  - **Neutral**: Ergänzt die REST API und sorgt für eine bessere Benutzererfahrung bei Echtzeitanforderungen.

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
- **Kontext**: Vue.js bietet eine flexible und leichtgewichtige Lösung für die Entwicklung des Frontends und ist besonders gut geeignet für das MVVM-Pattern.
- **Entscheidung**: Es wurde entschieden, Vue.js als Frontend-Technologie zu verwenden.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Vue.js bietet eine klare Trennung zwischen View, ViewModel und Model, was die Testbarkeit und Wartbarkeit fördert.
  - **Negativ**: Für sehr komplexe Anwendungen könnte Vue.js mit vielen Abhängigkeiten und Komponenten an seine Grenzen stoßen.
  - **Neutral**: Die Integration mit REST und WebSockets ist problemlos, und Vue.js unterstützt moderne Frontend-Features wie Komponenten und Data Binding.

### 6.3.2 Entscheidung: Verwendung von MVVM (Model-View-ViewModel)
- **Kontext**: MVVM ist ein geeignetes Architekturpattern für die Trennung von Logik und Darstellung im Frontend.
- **Entscheidung**: MVVM wird im Frontend genutzt, um eine klare Trennung zwischen der Präsentationslogik (View), der Geschäftslogik (ViewModel) und den Daten (Model) zu ermöglichen.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Verbessert die Wartbarkeit und Testbarkeit des Systems, da die Geschäftslogik vom View getrennt ist.
  - **Negativ**: Könnte für kleinere Projekte oder Prototypen zu viel Overhead verursachen.
  - **Neutral**: Der Code bleibt modular und leichter erweiterbar.

### 6.3.3 Entscheidung: Verwendung von LocalStorage für State Management im Frontend
- **Kontext**: Für den Prototypen war es notwendig, den aktuellen Benutzerstatus (z. B. Rolle, Authentifizierungs-Token) einfach und schnell zu speichern.
- **Entscheidung**: Der Zustand der Anwendung wird im LocalStorage gespeichert und mit Pinia verwaltet.
- **Status**: Akzeptiert (für den Prototyp)
- **Konsequenzen**:
  - **Positiv**: Einfache Implementierung und schnelle Entwicklung des Prototyps.
  - **Negativ**: LocalStorage ist **nicht sicher** für die Speicherung sensibler Daten, da es im Browser zugänglich ist und keine Verschlüsselung bietet.
  - **Neutral**: Für den Prototypen ausreichend, aber in einer Produktionsumgebung sollte ein serverseitiges Management bevorzugt werden.

## 6.4 Backend-Architektur

### 6.4.1 Entscheidung: Verwendung von FastAPI für das Backend
- **Kontext**: FastAPI bietet eine hohe Performance, eine saubere API-Definition und ist gut geeignet für die Entwicklung von Web-APIs.
- **Entscheidung**: Es wurde entschieden, FastAPI für das Backend zu verwenden.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: FastAPI bietet eine hohe Performance und ist einfach zu verwenden. Die automatische Dokumentation (OpenAPI) spart Zeit und Aufwand.
  - **Negativ**: FastAPI ist noch relativ neu, was bedeutet, dass es in einigen Bereichen möglicherweise weniger ausgereift ist als ältere Frameworks.
  - **Neutral**: FastAPI ist in der Python-Community gut etabliert und hat eine starke Dokumentation und ein aktives Support-Netzwerk.

### 6.4.2 Entscheidung: Verwendung von SQLAlchemy als ORM
- **Kontext**: SQLAlchemy bietet eine leistungsfähige und flexible Möglichkeit, auf Datenbanken zuzugreifen und ermöglicht eine einfache Integration in FastAPI.
- **Entscheidung**: SQLAlchemy wird als ORM für den Datenzugriff im Backend verwendet.
- **Status**: Akzeptiert
- **Konsequenzen**:
  - **Positiv**: Ermöglicht eine saubere Trennung zwischen Datenmodell und Datenbankabfragen, fördert die Wartbarkeit und erleichtert das Testen.
  - **Negativ**: Ein zusätzliches Abstraktionslayer kann bei komplexen Datenabfragen zu Performance-Einbußen führen.
  - **Neutral**: SQLAlchemy ist gut dokumentiert und weit verbreitet, was die Entwicklung und Wartung vereinfacht.

## 6.5 Gesamtabstimmung und Optimierungspotenziale

### 6.5.1 Optimierungspotenziale
1. **State Management im Frontend**: Langfristig sollte das State Management auf den Server verlagert werden, um die Sicherheit zu erhöhen und die Verwaltung von Benutzerrollen und Authentifizierung sicherer zu gestalten.
2. **WebSocket-Evaluierung**: Der tatsächliche Bedarf an Echtzeitkommunikation sollte regelmäßig überprüft werden, um sicherzustellen, dass WebSockets sinnvoll eingesetzt werden und nicht unnötig Ressourcen verbrauchen.

### 6.5.2 Zusammenfassung der Entscheidungen
Die Architekturentscheidungen für EventTom resultieren in einer flexiblen, modularen und wartbaren Architektur. Die Wahl von REST API, FastAPI und Vue.js sorgt für eine moderne und zukunftssichere Basis, während einige Prototypen-Entscheidungen (z. B. LocalStorage für State Management) in der Produktionsumgebung überdacht werden sollten.

# 7 Qualitätsanforderungen

# 8 Risiken und technische Schulden 