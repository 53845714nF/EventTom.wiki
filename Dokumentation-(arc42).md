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

# 6 Entwurfsentscheidungen

# 7 Qualitätsanforderungen

# 8 Risiken und technische Schulden 