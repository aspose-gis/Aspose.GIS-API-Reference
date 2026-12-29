---
title: "Feature.GetValues"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Retourneert de waarden voor alle attributen in een array"
type: docs
weight: 50
url: /nl/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Retourneert de waarden voor alle attributen in een array.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarden | Object[] | De array waarin de attributenwaarden gekopieerd moeten worden. |
| defaultValue | Object | De waarde die moet worden geretourneerd als de attribuutwaarde ontbreekt (niet ingesteld). Standaardwaarde is `null`. Overweeg om 'DBNull.Value' te gebruiken voor het scheiden van 'niet ingesteld' en '`null`' waarden. |

### Retourwaarde

Een aantal attributen gekopieerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het argument is `null`. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |

## Opmerkingen

De values-attributen van het feature worden gekopieerd naar de values-array die als parameter wordt doorgegeven. Voor attributen met een niet‑ingestelde waarde wordt de opgegeven 'unsetValue'-parameter geretourneerd. De lengte van de values-array hoeft niet overeen te komen met het aantal attributen in het feature. Als de arraylengte groter is dan het aantal attributen, worden alle attribuutwaarden naar de array gekopieerd; is de lengte kleiner, dan worden alleen zoveel attribuutwaarden als de arraylengte gekopieerd, beginnend bij de attribuutwaarde met ordinaal 0.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


