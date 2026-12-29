---
title: "GeoGenerator.ProduceLines"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeoGenerator. Crée un nouvel énumérateur ILineString avec un nombre donné d'éléments aléatoires, tous situés dans une étendue donnée."
type: docs
weight: 10
url: /fr/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Crée un nouvel énumérateur ILineString avec un nombre donné d'éléments aléatoires, tous situés dans une étendue donnée.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | Extent | Zone spécifiée (voir [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Options de création de lignes (voir [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Valeur de retour

Tableau de lignes (voir l'énumération de [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de lignes doit être supérieur à un. |
| NullReferenceException | Extent doit avoir une valeur (ne doit pas être NULL) |

### Voir aussi

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


