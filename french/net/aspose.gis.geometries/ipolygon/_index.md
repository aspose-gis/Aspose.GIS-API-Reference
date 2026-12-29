---
title: "Interface IPolygon"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Geometries.IPolygon. Un IPolygon dont les limites sont définies par des anneaux linéaires"
type: docs
weight: 2880
url: /fr/net/aspose.gis.geometries/ipolygon/
---
## IPolygon interface

Un `IPolygon` dont les limites sont définies par des anneaux linéaires.

```csharp
public interface IPolygon : ICurvePolygon, IEquatable<IPolygon>
```

## Propriétés

| Nom | Description |
| --- | --- |
| [ExteriorRing](../../aspose.gis.geometries/ipolygon/exteriorring/) { get; } | Obtient l'anneau extérieur. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetInteriorRing](../../aspose.gis.geometries/ipolygon/getinteriorring/)(int) | Obtient l'anneau intérieur par son indice. |
| [ToEditable](../../aspose.gis.geometries/ipolygon/toeditable/)() | Obtient une copie modifiable de cette géométrie. |

### Voir aussi

* interface [ICurvePolygon](../icurvepolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


