---
title: "GeoGenerator.ProduceStars"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeoGenerator. Crea una matriz de estrellas, todas dentro de una extensión dada"
type: docs
weight: 40
url: /es/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Crea una matriz de estrellas, todas dentro de una extensión dada.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Extent | Área especificada (ver [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Opciones de creación de polígonos (ver [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Valor devuelto

Matriz de estrellas (ver enumeración de [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de estrellas debe ser mayor que uno. |
| NullReferenceException | Extent debe tener un valor (no ser NULL) |
| ArgumentException | Las longitudes mínima y máxima deben ser diferentes y mayores que 3 |
| ArgumentException | La longitud máxima debe ser mayor que la mínima |

### Ver también

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


