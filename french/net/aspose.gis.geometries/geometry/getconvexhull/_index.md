---
title: "Geometry.GetConvexHull"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Calcule l'enveloppe convexe de cette géométrie"
type: docs
weight: 230
url: /fr/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Calcule l'enveloppe convexe de cette géométrie.

```csharp
public IGeometry GetConvexHull()
```

### Valeur de retour

Une géométrie qui représente l'enveloppe convexe de cette géométrie. Si cette géométrie n'a aucun point, le résultat est [`Null`](../null/). Si cette géométrie n'a qu'un seul point, le résultat est ce point. Si cette géométrie n'a que deux points, le résultat est [`ILineString`](../../ilinestring/) contenant les points. Si cette géométrie a trois points ou plus, le résultat est [`ILinearRing`](../../ilinearring/) qui représente une enveloppe convexe autour de tous les points des géométries.

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


