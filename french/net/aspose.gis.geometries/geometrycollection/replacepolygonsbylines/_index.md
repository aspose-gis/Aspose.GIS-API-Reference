---
title: "GeometryCollection.ReplacePolygonsByLines"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeometryCollection. Obtient les polygones représentés sous forme de lignes de cette géométrie"
type: docs
weight: 190
url: /fr/net/aspose.gis.geometries/geometrycollection/replacepolygonsbylines/
---
## GeometryCollection.ReplacePolygonsByLines method

Obtient les polygones représentés comme des lignes de cette géométrie.

```csharp
public IGeometryCollection ReplacePolygonsByLines()
```

### Valeur de retour

Une géométrie qui ne possède aucune géométrie de polygone. Les transformations suivantes sont appliquées : les polygones sont linéarisés (transformés en LineStrings) ; les MultiPolygons sont fusionnés en MultiLineStrings

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Voir aussi

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


