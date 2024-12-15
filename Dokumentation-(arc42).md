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
Das System trennt Frontend und Backend vollständig voneinander. Diese Trennung ermöglicht, dass das grafische Benutzerinterface (GUI) unabhängig von der Backend-Logik ausgetauscht oder aktualisiert werden kann, ohne andere Teile der Anwendung zu beeinträchtigen.

## 2.2 Kommunikation zwischen Frontend und Backend
Für die Kommunikation zwischen Frontend und Backend wird eine standardisierte **REST API** verwendet. Zusätzlich werden **WebSockets** eingesetzt, um Echtzeitaktualisierungen zu gewährleisten. Diese Technologien stellen sicher, dass Benutzer stets über Änderungen, wie beispielsweise die Verfügbarkeit von Tickets, in Echtzeit informiert werden.

## 2.3 Frontend: Vue.js
Das Frontend wird mit **Vue.js** realisiert. Diese JavaScript-Bibliothek wurde aufgrund ihrer Einfachheit, umfangreichen Dokumentation und dem großen Ökosystem an Bibliotheken ausgewählt. Vue.js basiert auf der **Model-View-ViewModel (MVVM)**-Architektur, was eine klare Trennung zwischen:
- **Modellen** (Datenrepräsentation über einfache POJOs),
- **Logik** (ausgelagert in Services für Wiederverwendbarkeit und bessere Testbarkeit),
- und der **Darstellung** (über modulare Komponenten) ermöglicht.

Die Verwendung von Komponenten untergliedert das Frontend in kleinere, gut definierte Bausteine, die nach ihrer Funktion getrennt werden können. Diese Struktur fördert Wartbarkeit und Wiederverwendbarkeit.

## 2.4 Backend: FastAPI
Das Backend basiert auf **FastAPI**, einem modernen Framework, das auf der Programmiersprache Python aufbaut. FastAPI bietet eine hohe Performance durch die Verwendung des ASGI-Standards und unterstützt nativ Echtzeitkommunikation über WebSockets. Weitere Vorteile von FastAPI sind:
- **Automatische API-Dokumentation**: OpenAPI-Spezifikationen werden direkt generiert, was die Integration erleichtert.
- **Hohe Geschwindigkeit und Effizienz**: FastAPI gehört zu den performanteren Python-Frameworks.
- **Modularität**: Die flexible Struktur ermöglicht die Erweiterung durch zusätzliche Services.

Das Backend ist in **Services** und **Modelle** gegliedert. Mithilfe des **ORM SQLAlchemy** werden Datenbankobjekte effizient verwaltet und in Python-Objekte überführt.

## 2.5 Datenbank: PostgreSQL
Die Daten werden in einer **PostgreSQL-Datenbank** gespeichert. Diese Technologie wurde aufgrund ihrer hohen Zuverlässigkeit, Skalierbarkeit und Unterstützung für strukturierte Daten ausgewählt. PostgreSQL ermöglicht effiziente Datenverarbeitung, einschließlich komplexer Abfragen und Transaktionen.

## 2.6 Gesamtarchitektur: Model-View-Controller (MVC)
Die gesamte Architektur folgt im abstrakteren Sinn einem erweiterten **Model-View-Controller (MVC)**-Muster:
- **Model**: Backend-Modelle und die Datenbank.
- **View**: Das Frontend übernimmt die Darstellung der Daten.
- **Controller**: Das Backend steuert die Geschäftslogik und verarbeitet die Daten.

Durch diese strukturierte Aufteilung bleibt die Architektur übersichtlich und flexibel. Änderungen in einem Bereich haben nur minimale Auswirkungen auf andere Bereiche, was eine einfache Wartung und Erweiterung ermöglicht.

# 3 Bausteinsicht

## 3.1 Schnittstellen

# 4 Laufzeitsicht

# 5 Querschnittliche Konzepte

# 8. Querschnittliche Konzepte

Da Frontend und Backend getrennt entwickelt wurden, gibt es jeweils spezifische Konzepte, die in den Bereichen berücksichtigt wurden. Es gibt jedoch auch grundlegende Prinzipien, die das gesamte System betreffen. Nachfolgend werden grundlegende Konzepte erläutert, gefolgt von Konzepten des Frontends und des Backends.

## 8.1 Generelle Konzepte

- **DRY (Don’t Repeat Yourself)**: Code-Duplizierungen werden vermieden, um die Wartbarkeit zu erhöhen und Fehlerquellen zu minimieren.
- **KISS (Keep It Simple, Stupid)**: Das System wird so einfach wie möglich gehalten, um unnötige Komplexität zu vermeiden und die Verständlichkeit zu fördern.
- **Dokumentation**: Jede wichtige Funktion und jedes Modul wird durch **README-Dateien** dokumentiert, um die Wartbarkeit des Systems zu verbessern. Diese Dokumentationen sollen sicherstellen, dass zukünftige Entwickler schnell in das System einsteigen können.
- **Kommentierung des Codes**: Funktionen und wichtige Logik werden ausführlich kommentiert, um sicherzustellen, dass neue Entwickler schnell die Struktur und Funktionsweise des Codes verstehen können und der Code insgesamt leichter lesbar bleibt.

---

## 8.2 Frontend

Das Frontend von EventTom wurde mit Vue.js entwickelt, wobei verschiedene Konzepte berücksichtigt wurden, um den Code modular, wartbar und testbar zu halten.

### 8.2.1 Dateibenennung
- Dateien für **Unterseiten** enden immer auf **...View** (z. B. `EventPageView.vue`), um klar zu kennzeichnen, dass es sich um eine vollständige Seite handelt.
- **Komponenten** erhalten einen Suffix, der beschreibt, was sie tun, z. B. **...Form**, **...Card** (z. B. `TicketForm.vue` oder `EventCard.vue`).
- Unterseiten und Komponenten sind in getrennten Ordnern organisiert. Die Dateinamen beginnen mit Abkürzungen, die die Rolle des Benutzers kennzeichnen, für die die Seite oder Komponente sichtbar ist, z. B. **A** für Admin, **C** für Customer, **EM** für EventManager und **EC** für EventCreator (z. B. `AUserList` für das Dashboard eines Kunden).
- Komponenten für eine Seite befinden sich immer in einem Ordner, der nach der Seite benannt ist, was die Struktur übersichtlich hält.

### 8.2.2 Testbarkeit und Modularität
- Komponenten sind so konzipiert, dass sie jeweils nur eine Funktion erfüllen (Single Responsibility Principle). Jede Komponente ist dafür verantwortlich, eine einzelne Ansicht oder Funktion zu verwalten, ohne unnötige Logik zu enthalten.
- **Standardkomponenten** wie Buttons, Input-Felder oder Header und Footer wurden im Voraus definiert, um die Wiederverwendbarkeit zu fördern.
- **Logik** wird aus den Komponenten in **Services** ausgelagert. Dadurch wird der Code modularer, besser testbar und einfacher wartbar. Die Komponenten sind verantwortlich dafür, Objekte zu aktualisieren und darzustellen, wissen aber nicht, wie die Daten in den Services verarbeitet werden.
- **Tests** befinden sich in einem eigenen Ordner, der die Struktur des Projekts widerspiegelt. Für Tests wird das Framework **Vitest** verwendet.

### 8.2.3 Dateistruktur
- Jede Datei einer Komponente enthält immer zuerst den `<script setup>`, dann den `<template>` und schließlich den `<style scoped>`-Tag. Diese Struktur sorgt für eine einheitliche Organisation und Lesbarkeit.
- **Services** werden als statische **Klassen** definiert, da sie unabhängig vom Zustand der Anwendung oder einzelner Komponenten fungieren.

### 8.2.4 State Management
- Der **Zustand** der Anwendung bezieht sich hauptsächlich darauf, welche Rolle der aktuell eingeloggt Benutzer hat und welches **Authentication Token** er besitzt. Diese Informationen werden im **LocalStorage** gespeichert und mit **Pinia**, einer State-Management-Bibliothek für Vue.js, verwaltet.
  - **Warum ist das nicht optimal?**
    - Die Speicherung im **LocalStorage** ist **nicht sicher**, da die Daten im Browser des Benutzers gespeichert werden und somit für Angreifer zugänglich sind, wenn der Benutzer das Gerät nicht ausreichend sichert.
    - Es gibt keine **Verschlüsselung** der gespeicherten Daten, was bedeutet, dass das Token leicht abgefangen und missbraucht werden könnte, falls ein Angreifer Zugriff auf den LocalStorage erhält.
    - Für den Prototypen reicht diese Lösung aus, aber in einer produktiven Umgebung sollte eine sicherere Methode wie **HttpOnly Cookies** oder **Token-Authentifizierung** in Verbindung mit sicheren Server-Session-Management-Methoden verwendet werden.

### 8.2.5 Benutzerfreundlichkeit und Usability
- Jede Seite folgt einem ähnlichen **Layout**, um eine konsistente und einfache Benutzererfahrung zu gewährleisten.
- Den verschiedenen Benutzerrollen (Admin, Customer, EventCreator, EventManager) wird jeweils eine **eindeutige Farbgestaltung** zugewiesen. Diese visuelle Unterscheidung hilft den Benutzern, ihre aktuelle Rolle schnell zu erkennen und sich in der Anwendung besser zurechtzufinden.

## 8.3 Backend

TODO

# 6 Entwurfsentscheidungen

# 7 Qualitätsanforderungen

# 8 Risiken und technische Schulden 