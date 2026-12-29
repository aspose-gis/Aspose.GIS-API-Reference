---
title: "Feature.SetValues"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Stelt nieuwe waarden in voor alle attributen. Overweeg ook de CopyValues-methode te gebruiken om het instellen van waarden in één oproep te stroomlijnen."
type: docs
weight: 120
url: /nl/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Stelt nieuwe waarden in voor alle attributen. Overweeg ook de [`CopyValues`](../copyvalues/) methode te gebruiken om het instellen van waarden in één oproep te stroomlijnen.

```csharp
public int SetValues(object[] values)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarden | Object[] | De array met nieuwe waarden. |

### Retourwaarde

Het aantal ingestelde attribuutwaarden.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument mag niet `null` zijn. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| InvalidCastException | Het type van de waarde implementeert IConvertible niet. |
| FormatException | Conversie mislukt omdat de waarde een onjuist formaat heeft. |
| OverflowException | Conversie mislukt door een overflow. |

## Opmerkingen

Deze methode converteert elke waarde automatisch naar het type van het attribuut. De lengte van de waardenarray hoeft niet overeen te komen met het aantal attributen in het kenmerk. Als de arraylengte groter is dan het aantal attributen, worden alle waarden uit de array gekopieerd naar de attributen; is deze kleiner, dan worden alleen het aantal waarden gelijk aan de arraylengte gekopieerd naar de attributen, beginnend bij de attribuutwaarde met ordinal 0.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


