---
title: "Feature.CopyValues"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Kopieert waarden van attributen van een andere feature"
type: docs
weight: 20
url: /nl/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Kopieert waarden van attributen van een ander kenmerk.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| inputFeature | Feature | De feature waaruit waarden gekopieerd moeten worden. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het argument is `null`. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| InvalidOperationException | Invoelwaarde is null en het attribuut in deze feature mag niet null zijn. |
| [GisException](../../gisexception/) | Een attribuut heeft dezelfde naam maar verschillende gegevenstypen in de features. |

## Opmerkingen

Deze methode kopieert alleen attributen met overeenkomende namen.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


