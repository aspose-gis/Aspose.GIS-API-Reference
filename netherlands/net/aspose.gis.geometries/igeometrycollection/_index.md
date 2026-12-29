---
title: "Interface IGeometryCollection"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Geometries.IGeometryCollection interface. Een IGeometryCollection is een IGeometry die een collectie is van één of meer geometrieën."
type: docs
weight: 2790
url: /nl/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Een `IGeometryCollection` is een [`IGeometry`](../igeometry/) die een collectie is van één of meer geometrieën.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Haalt het aantal geometrieën in deze collectie op. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Haalt een [`IGeometry`](../igeometry/) op op de opgegeven index. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Vindt een punt dat gegarandeerd op een van de oppervlakken in deze collectie ligt. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Haalt polygonen op die als lijnen van deze geometrie worden weergegeven. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Haalt een bewerkbare kopie van deze geometrie op. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`. |

### Zie ook

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


