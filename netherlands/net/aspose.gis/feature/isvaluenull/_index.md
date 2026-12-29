---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Bepaalt of het opgegeven attribuut expliciet op een null-waarde is ingesteld"
type: docs
weight: 80
url: /nl/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Bepaalt of het opgegeven attribuut expliciet is ingesteld op `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| attributeName | String | Naam van het attribuut. |

### Retourwaarde

`true` als de attribuutwaarde `null` is; anders `false`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| ArgumentNullException | De attribuutnaam is `null`. |

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


