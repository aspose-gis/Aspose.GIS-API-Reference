---
title: "GeoGenerator.ProducePoints"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeoGenerator. Crée un tableau de points appartenant à la zone spécifiée"
type: docs
weight: 20
url: /fr/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Crée un tableau de points appartenant à la zone spécifiée.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | Extent | Zone spécifiée (voir [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Options de création de points (voir [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Valeur de retour

Tableau de points (voir l'énumération de [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de points doit être supérieur à un. |
| NullReferenceException | L'étendue doit avoir une valeur (ne doit pas être NULL). |

### Voir aussi

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


