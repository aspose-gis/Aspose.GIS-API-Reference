---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoGenerator. Crea un array di punti appartenenti all'area specificata"
type: docs
weight: 20
url: /it/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Crea un array di punti appartenenti all'area specificata.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Extent | Area specificata (vedi [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Opzioni di creazione del punto (vedi [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Valore di ritorno

Array di punti (vedi l'enumerazione di [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di punti deve essere maggiore di uno. |
| NullReferenceException | L'estensione deve avere un valore (non deve essere NULL). |

### Vedi anche

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


