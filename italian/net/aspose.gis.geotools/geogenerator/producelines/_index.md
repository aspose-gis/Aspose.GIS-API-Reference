---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoGenerator. Crea un nuovo enumeratore ILineString con un numero specificato di elementi casuali, tutti all'interno di una determinata estensione."
type: docs
weight: 10
url: /it/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Crea un nuovo enumeratore ILineString con un numero specificato di elementi casuali, tutti all'interno di una data estensione.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Extent | Area specificata (vedi [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Opzioni di creazione della linea (vedi [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Valore di ritorno

Array di linee (vedi l'enumerazione di [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di linee deve essere maggiore di uno. |
| NullReferenceException | L'estensione deve avere un valore (non deve essere NULL) |

### Vedi anche

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


