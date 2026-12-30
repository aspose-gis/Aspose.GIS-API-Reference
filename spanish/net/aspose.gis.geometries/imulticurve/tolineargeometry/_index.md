---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IMultiCurve. Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la tolerancia predeterminada"
type: docs
weight: 20
url: /es/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Valor devuelto

Una [`IMultiLineString`](../../imultilinestring/) que aproxima o es equivalente a este [`IMultiCurve`](../). Esto es el equivalente de `ToLinearGeometry` con la `tolerance` predeterminada. El valor predeterminado de `tolerance` depende de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de esta geometría:  Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS)  Para SRS geográfico la tolerancia es `1e-5` grados (en unidades del SRS)  Para SRS desconocido la tolerancia es `1e-5`  Para más detalles sobre qué transformaciones se aplican, consulte la especificación de `ToLinearGeometry`.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tolerancia | Double | El `tolerance` a usar. El resultado está garantizado a estar a menos de `tolerance` de la geometría curva, a menos que la cantidad de puntos necesarios para linearizar la geometría exceda el máximo por cuadrante, actualmente igual a 10000 puntos. |

### Valor devuelto

Un [`IMultiLineString`](../../imultilinestring/) que aproxima o es equivalente a este [`IMultiCurve`](../):  Si este objeto es [`IMultiLineString`](../../imultilinestring/) mismo, el resultado es equivalente a este objeto. Si este objeto no es [`IMultiLineString`](../../imultilinestring/) - todas las curvas se linealizan y se crea un nuevo `IMultiLineString`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` es menor o igual a `0`. |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


