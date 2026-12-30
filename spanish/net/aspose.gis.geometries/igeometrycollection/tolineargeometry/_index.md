---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometryCollection. Obtiene una versión no curva aproximada o equivalente de esta geometría usando la tolerancia predeterminada"
type: docs
weight: 60
url: /es/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Valor devuelto

Una geometría que no tiene geometrías de curva. Esto es el equivalente de `ToLinearGeometry` con la `tolerance` predeterminada. El valor de la `tolerance` predeterminada depende del [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de esta geometría:  Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS)  Para SRS geográfico la tolerancia es `1e-5` grados (en unidades del SRS)  Para SRS desconocido la tolerancia es `1e-5`  Para más detalles sobre qué transformaciones se aplican, consulte la especificación de `ToLinearGeometry`.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tolerancia | Double | El `tolerance` a usar. El resultado está garantizado a estar a menos de `tolerance` de la geometría curva, a menos que la cantidad de puntos necesarios para linearizar la geometría exceda el máximo por cuadrante, actualmente igual a 10000 puntos. |

### Valor devuelto

Una geometría que no tiene geometrías curvas. Se aplican las siguientes transformaciones: CircularStrings se linealizan (se transforman en LineStrings con *tolerance* especificada) CompoundCurves se unen en `LineString`s CurvePolygons se transforman en Polygons MultiCurves se transforman en MultiCurves MultiSurfaces se transforman en MultiPolygons  Como resultado, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) de la geometría de salida es `false`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` es menor o igual a `0`. |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


