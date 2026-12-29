---
title: "IGeometry.GetConvexHull"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Calcule l'enveloppe convexe de cette géométrie"
type: docs
weight: 220
url: /fr/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Calcule l'enveloppe convexe de cette géométrie.

```csharp
public IGeometry GetConvexHull()
```

### Valeur de retour

Une géométrie qui représente une enveloppe convexe de cette géométrie. Si cette géométrie n'a aucun point, le résultat est [`Null`](../../geometry/null/). Si cette géométrie n'a qu'un seul point, le résultat est ce point. Si cette géométrie n'a que deux points, le résultat est [`ILineString`](../../ilinestring/) avec les points. Si cette géométrie a trois points ou plus, le résultat est [`ILinearRing`](../../ilinearring/) qui représente une enveloppe convexe autour de tous les points de la géométrie.

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


