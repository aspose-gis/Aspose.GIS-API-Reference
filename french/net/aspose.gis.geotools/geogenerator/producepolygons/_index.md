---
title: "GeoGenerator.ProducePolygons"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeoGenerator. Crée un nouvel énumérateur IPolygon avec un nombre donné d'éléments aléatoires, tous situés dans une étendue donnée."
type: docs
weight: 30
url: /fr/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Crée un nouvel énumérateur IPolygon avec un nombre donné d'éléments aléatoires, tous situés dans une étendue donnée.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | Extent | Zone spécifiée (voir [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Options de création de polygones (voir [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Valeur de retour

Tableau de polygones (voir l'énumération de [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de polygones doit être supérieur à un. |
| NullReferenceException | Extent doit avoir une valeur (ne doit pas être NULL) |
| ArgumentException | Les longueurs minimale et maximale doivent être différentes et supérieures à 0. |
| ArgumentException | La longueur maximale doit être supérieure à la minimale |

### Voir aussi

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


