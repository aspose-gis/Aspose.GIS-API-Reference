---
title: "GeoGenerator.ProducePoints"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeoGenerator. Crea una matriz de puntos que pertenecen al área especificada"
type: docs
weight: 20
url: /es/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Crea una matriz de puntos que pertenecen al área especificada.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Extent | Área especificada (ver [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Opciones de creación de puntos (ver [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Valor devuelto

Matriz de puntos (ver enumeración de [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de puntos debe ser mayor que uno. |
| NullReferenceException | El Extent debe tener un valor (no ser NULL). |

### Ver también

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


