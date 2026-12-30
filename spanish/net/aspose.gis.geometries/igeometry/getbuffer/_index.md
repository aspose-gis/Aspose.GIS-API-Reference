---
title: "IGeometry.GetBuffer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "IGeometry método. Calcula una región de buffer alrededor de esta geometría"
type: docs
weight: 200
url: /es/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Calcula una zona de buffer alrededor de esta geometría.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| distance | Double | El ancho de la región de buffer (en unidades de Referencia Espacial). |
| quadrantSegments | Int32 | Número de segmentos utilizados para aproximar una curvatura de 90 grados. Cuanto mayor sea este número, mejor será la aproximación de las curvas. El valor predeterminado es 30. |

### Valor devuelto

Una geometría que representa todos los puntos que están dentro de una distancia especificada de esta geometría. El tipo de resultado es [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) o [`IMultiPolygon`](../../imultipolygon/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |
| ArgumentOutOfRangeException | Los segmentos de cuadrante son menores o iguales a 0. |

### Ver también

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


