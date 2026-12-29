---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystemTransformation methode. Transformeert geometrie van het bron ruimtelijk referentiesysteem naar het doel ruimtelijk referentiesysteem"
type: docs
weight: 40
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Transformeert geometrie van het bron ruimtelijk referentiesysteem naar het doel ruimtelijk referentiesysteem.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| geometrie | IGeometry | Geometrie om te transformeren. |

### Retourwaarde

Nieuwe geometrie in het doel ruimtelijk referentiesysteem.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Geometrie is `null`. |
| ArgumentException | Geometrieën [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) is niet `null` en is niet gelijk aan [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Transformatie mislukt. |

### Zie ook

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


