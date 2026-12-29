---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Extent-Methode. Gibt ein neues Extent im angegebenen SpatialReferenceSystem zurück, das dieses Extent enthält"
type: docs
weight: 150
url: /de/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Gibt ein neues Extent im angegebenen [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) zurück, das dieses Extent enthält.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) zum Transformieren. |

### Rückgabewert

Das Ergebnis der Transformation dieses Extents zum angegebenen SRS.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| NotSupportedException | Transformation zum angegebenen SRS wird nicht unterstützt. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation fehlgeschlagen. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents ist `null`. |

### Siehe auch

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


