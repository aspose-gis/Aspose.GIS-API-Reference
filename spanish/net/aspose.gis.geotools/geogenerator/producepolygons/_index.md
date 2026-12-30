---
title: "GeoGenerator.ProducePolygons"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeoGenerator. Crea un nuevo enumerador IPolygon con un número dado de elementos aleatorios, todos ellos dentro de un Extent dado"
type: docs
weight: 30
url: /es/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Crea un nuevo enumerador IPolygon con un número dado de elementos aleatorios, todos dentro de una extensión dada.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Extent | Área especificada (ver [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Opciones de creación de polígonos (ver [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Valor devuelto

Matriz de polígonos (ver enumeración de [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de polígonos debe ser mayor que uno. |
| NullReferenceException | Extent debe tener un valor (no ser NULL) |
| ArgumentException | El mínimo y el máximo de longitudes deben ser diferentes y mayores que 0 |
| ArgumentException | La longitud máxima debe ser mayor que la mínima |

### Ver también

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


