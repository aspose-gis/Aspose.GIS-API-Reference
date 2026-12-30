---
title: "Geometry.ToLinearGeometry"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la tolerancia predeterminada"
type: docs
weight: 400
url: /es/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada.

```csharp
public IGeometry ToLinearGeometry()
```

### Valor devuelto

Una geometría que no tiene geometrías con curvas. Esto es equivalente a [`ToLinearGeometry`](../../igeometry/tolineargeometry/) con la `tolerance` predeterminada. La `tolerance` predeterminada está definida por [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de esta geometría:  Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS)  Para SRS geográfico la tolerancia es `1e-5` grados (en unidades del SRS)  Para SRS desconocido la tolerancia es `1e-5`  Para más detalles sobre qué transformaciones se aplican, consulte la especificación de [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tolerancia | Double | La `tolerance` a usar. El resultado está garantizado a estar a menos de `tolerance` de la geometría curvada, a menos que la cantidad de puntos necesarios para linearizar la geometría supere el máximo por cuadrante, que actualmente es igual a 10000 puntos. |

### Valor devuelto

Una geometría que no tiene geometrías con curvas. Se aplican las siguientes transformaciones: CircularStrings se linearizan (se transforman en LineStrings con la *tolerance* especificada) CompoundCurves se unen en `LineString`s CurvePolygons se transforman en Polygons MultiCurves se transforman en MultiLineStrings MultiSurfaces se transforman en MultiPolygons  Como resultado, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) de la geometría de salida es `false`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` es menor o igual a `0`. |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


