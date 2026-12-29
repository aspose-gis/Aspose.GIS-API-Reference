---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Extent-methode. Retourneert een nieuw extent in het opgegeven SpatialReferenceSystem dat dit extent bevat."
type: docs
weight: 150
url: /nl/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Retourneert een nieuw extent in het opgegeven [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dat dit extent bevat.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) om naartoe te transformeren. |

### Retourwaarde

Het resultaat van de transformatie van dit extent naar de opgegeven SRS.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| NotSupportedException | Transformatie naar de opgegeven SRS wordt niet ondersteund. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie mislukt. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent is `null`. |

### Zie ook

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


