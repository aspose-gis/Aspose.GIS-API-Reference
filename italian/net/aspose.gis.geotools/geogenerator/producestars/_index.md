---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoGenerator. Crea un array di stelle, tutte all'interno di un'estensione data"
type: docs
weight: 40
url: /it/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Crea un array di stelle, tutte all'interno di una data estensione.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Extent | Area specificata (vedi [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Opzioni di creazione del poligono (vedi [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Valore di ritorno

Array di stelle (vedi l'enumerazione di [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di stelle deve essere maggiore di uno. |
| NullReferenceException | L'estensione deve avere un valore (non deve essere NULL) |
| ArgumentException | Le lunghezze minima e massima devono essere diverse e maggiori di 3 |
| ArgumentException | La lunghezza massima deve essere maggiore della minima |

### Vedi anche

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


