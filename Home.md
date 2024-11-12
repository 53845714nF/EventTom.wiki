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

Noch unvollständig, wird über Zeit ergänzt, wenn die Architektur festgelegt wird.

```Mermaid
graph LR
    subgraph DS[Data Store]
        DS1[PostgreSQL]
    end

    subgraph DAL[Data Access Layer]
        DAL1[Repository Pattern]
        DAL12[Data Mappers]
        DAL13[ORM]
    end
    
    subgraph BL[Business Layer]
        BL1[Business Rules]
        BL2[Validation]
        BL3[API Gateway]
        BL4[Authentication & Authorization]
        BL5[Session Management]
    end

    subgraph PL[Presentation Layer]
        PL1[View]
        PL2[Model]
        PL3[ViewModel]
    end
```

## Fragen für nächstes mal
- Softwarearchitektur- und CC-Projekt kombinierbar?
- MVVM im Frontend durch Komponenten?
- Soll UI Response sein für andere Geräte?
- Architektur vom Backend? Reicht nur "Controller" und "Repositories"
- Allgemein: MV* für Frontend und Backend getrennt oder bilden Frontend und Backend zusammen MV*?
- Welche Arten von Tests schreiben? (Unit- und Integrationtests von Cloud Computing vorgegeben)