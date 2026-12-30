---
title: "GeoGenerator.ProduceLines"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeoGenerator. Crea un nuevo enumerador ILineString con un número dado de elementos aleatorios, todos ellos dentro de un Extent dado"
type: docs
weight: 10
url: /es/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Crea un nuevo enumerador ILineString con un número dado de elementos aleatorios, todos dentro de una extensión dada.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Extent | Área especificada (ver [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Opciones de creación de líneas (ver [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Valor devuelto

Matriz de líneas (ver enumeración de [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de líneas debe ser mayor que uno. |
| NullReferenceException | Extent debe tener un valor (no ser NULL) |

### Ver también

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


