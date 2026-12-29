---
title: "Geometry.ReplacePolygonsByLines"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Obtient les polygones représentés sous forme de lignes de cette géométrie"
type: docs
weight: 310
url: /fr/net/aspose.gis.geometries/geometry/replacepolygonsbylines/
---
## Geometry.ReplacePolygonsByLines method

Obtient les polygones représentés comme des lignes de cette géométrie.

```csharp
public IGeometry ReplacePolygonsByLines()
```

### Valeur de retour

Une géométrie qui ne possède aucune géométrie de polygone. Les transformations suivantes sont appliquées : les polygones sont linéarisés (transformés en LineStrings) ; les MultiPolygons sont fusionnés en MultiLineStrings

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


