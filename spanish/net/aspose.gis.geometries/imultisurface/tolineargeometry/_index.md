---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IMultiSurface. Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la tolerancia predeterminada"
type: docs
weight: 20
url: /es/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Valor devuelto

Un [`IMultiPolygon`](../../imultipolygon/) que aproxima o equivale a este [`IMultiSurface`](../). Esto es el equivalente de `ToLinearGeometry` con la `tolerance` predeterminada. El valor de la `tolerance` predeterminada depende del [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de esta geometría:  Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS)  Para SRS geográfico la tolerancia es `1e-5` grados (en unidades del SRS)  Para SRS desconocido la tolerancia es `1e-5`  Para más detalles sobre qué transformaciones se aplican, consulte la especificación de `ToLinearGeometry`.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tolerancia | Double | El `tolerance` a usar. El resultado está garantizado a estar a menos de `tolerance` de la geometría curva, a menos que la cantidad de puntos necesarios para linearizar la geometría exceda el máximo por cuadrante, actualmente igual a 10000 puntos. |

### Valor devuelto

Un [`IMultiPolygon`](../../imultipolygon/) que aproxima o es equivalente a este [`IMultiSurface`](../): Si este objeto es [`IMultiPolygon`](../../imultipolygon/) mismo, el resultado es equivalente a este objeto. Si este objeto no es [`IMultiPolygon`](../../imultipolygon/) - todas las superficies se linealizan y se crea un nuevo `IMultiPolygon`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` es menor o igual a `0`. |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


