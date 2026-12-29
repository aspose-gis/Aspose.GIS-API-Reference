---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoGenerator. Crea un nuovo enumeratore IPolygon con un numero specificato di elementi casuali, tutti all'interno di una determinata estensione."
type: docs
weight: 30
url: /it/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Crea un nuovo enumeratore IPolygon con un numero specificato di elementi casuali, tutti all'interno di una data estensione.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Extent | Area specificata (vedi [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Opzioni di creazione del poligono (vedi [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Valore di ritorno

Array di poligoni (vedi l'enumerazione di [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di poligoni deve essere maggiore di uno. |
| NullReferenceException | L'estensione deve avere un valore (non deve essere NULL) |
| ArgumentException | La lunghezza minima e massima devono essere diverse e maggiori di 0 |
| ArgumentException | La lunghezza massima deve essere maggiore della minima |

### Vedi anche

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


