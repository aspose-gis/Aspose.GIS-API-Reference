---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Retourneert de waarden voor alle attributen in een array. Overweeg om de GetValues-methode te gebruiken om extra geheugenallocatie te voorkomen."
type: docs
weight: 60
url: /nl/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Retourneert de waarden voor alle attributen in een array. Overweeg om de [`GetValues`](../getvalues/)‑methode te gebruiken om extra geheugenallocatie te voorkomen.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| defaultValue | Object | De waarde die moet worden geretourneerd als de attribuutwaarde ontbreekt (niet ingesteld). Standaardwaarde is `null`. Overweeg om 'DBNull.Value' te gebruiken voor het scheiden van 'niet ingesteld' en '`null`' waarden. |

### Retourwaarde

Een nieuwe array waarin de attribuutwaarden gekopieerd worden.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het argument is `null`. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |

## Opmerkingen

De waardaattributen van de feature worden gekopieerd naar de waardearray die als parameter wordt doorgegeven. Voor attributen zonder ingestelde waarde wordt de opgegeven 'unsetValue'-parameter geretourneerd.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


