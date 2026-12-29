---
title: "Geometry.GetBuffer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Calcule une zone tampon autour de cette géométrie"
type: docs
weight: 210
url: /fr/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Calcule une zone tampon autour de cette géométrie.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| distance | Double | La largeur de la zone tampon. |
| quadrantSegments | Int32 | Nombre de segments utilisés pour approximer une courbure de 90 degrés. Plus ce nombre est grand, meilleure est l'approximation des courbes. La valeur par défaut est 30. |

### Valeur de retour

Une géométrie qui représente tous les points situés à une distance spécifiée de cette géométrie. Le type de résultat est soit [`Null`](../null/), [`IPolygon`](../../ipolygon/) ou [`IMultiPolygon`](../../imultipolygon/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide de telle manière que l'opération ne peut pas être terminée. |
| ArgumentOutOfRangeException | Les segments de quadrant sont inférieurs ou égaux à 0. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


