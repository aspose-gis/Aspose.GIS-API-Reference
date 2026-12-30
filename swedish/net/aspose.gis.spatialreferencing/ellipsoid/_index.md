---
title: "Klass Ellipsoid"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid-klass. Ellipsoid representerar en ellipsoid som approximerar jorden"
type: docs
weight: 4520
url: /sv/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Ellipsoid representerar en ellipsoid som approximera jorden.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Skapar ny ellipsoid. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy-ellipsoid. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980-ellipsoid. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72-ellipsoid. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84-ellipsoid. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Invers plattning av ellipsoid. 0 om detta är en sfär. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Detekterar om denna ellipsoid är en sfär. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Detekterar om ellipsoiden är giltig: dess semimajoraxel är större än 0 och invers plattning är positiv eller lika med 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Semimajoraxel för ellipsoid. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Semiminoraxel för ellipsoid. Är lika med semimajoraxel om detta är en sfär. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Bestämmer om två ellipsoider är ekvivalenta. Om ellipsoid A är ekvivalent med ellipsoid B, har de samma semimajoraxel och invers plattning. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Bestämmer om två ellipsoider är ekvivalenta. Om ellipsoid A är ekvivalent med ellipsoid B, har de samma semimajoraxel och invers plattning. |

### Se även

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


