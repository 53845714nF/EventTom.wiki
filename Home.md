Welcome to the EventTom wiki!

# Architektur

## Frontend
-> https://012.vuejs.org/guide/
**→ View, ViewModel, Model**

### View

- HTML Code / Template → Zeigt, wie Frontend aufgebaut und strukturiert ist
- enthält keine Logik

### ViewModel

- Ist die Komponente selbst
- Stellt Daten vom Model als reaktive Variablen (ref) dar, verarbeitet diese und sorgt dafür, dass sie im View angezeigt werden
- Data Binding zwischen View und Viewmodel
    - MVC: Controller muss selbst Daten im View anpassen
- **Model → ViewModel:**
    - POJOs des Models werden als reaktive Variablen im ViewModel dargestellt
- **ViewModel ↔ View:**
    - Wenn sich ViewModel ändert, ändert sich auch das View durch reaktive Variablen

### Model

- POJOs (Plain Old Java Objects), welche durch REST vom Backend gesendet werden

## Backend

```Mermaid


## Fragen für nächstes mal
- Softwarearchitektur- und CC-Projekt kombinierbar?
- MVVM im Frontend durch Komponenten?
- Soll UI Response sein für andere Geräte?
- Architektur vom Backend? Reicht nur "Controller" und "Repositories"
- Allgemein: MV* für Frontend und Backend getrennt oder bilden Frontend und Backend zusammen MV*?
- Welche Arten von Tests schreiben? (Unit- und Integrationtests von Cloud Computing vorgegeben)