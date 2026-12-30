---
title: "Curve.ToLinearGeometry"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Curve método. Obtiene una versión aproximada o equivalente sin curva de esta geometría usando la tolerancia predeterminada"
type: docs
weight: 70
url: /es/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada.

```csharp
public ILineString ToLinearGeometry()
```

### Valor devuelto

Una [`ILineString`](../../ilinestring/) que aproxima o es equivalente a esta curva. Esto es el equivalente de [`ToLinearGeometry`](../../icurve/tolineargeometry/) con la `tolerance` predeterminada. El valor de la `tolerance` predeterminada depende del [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de esta geometría:  Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS)  Para SRS geográfico la tolerancia es `1e-5` grados (en unidades del SRS)  Para SRS desconocido la tolerancia es `1e-5`  Para más detalles sobre qué transformaciones se aplican, consulte la especificación de [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tolerancia | Double | El `tolerance` a usar. El resultado está garantizado a estar a menos de `tolerance` de la geometría curva, a menos que la cantidad de puntos necesarios para linearizar la geometría exceda el máximo por cuadrante, actualmente igual a 10000 puntos. |

### Valor devuelto

Una [`ILineString`](../../ilinestring/) que aproxima o es equivalente a esta curva:  Si este objeto es [`ILineString`](../../ilinestring/) en sí mismo, el resultado es equivalente a este objeto. Si este objeto es [`ICircularString`](../../icircularstring/) el resultado es la cadena circular linealizada con la *tolerance* especificada. Si este objeto es [`ICompoundCurve`](../../icompoundcurve/) - todas las curvas de él se linealizan y luego se unen en una [`ILineString`](../../ilinestring/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` es menor o igual a `0`. |
| InvalidOperationException | Esta geometría es inválida de tal manera que la operación no puede completarse. |

### Ver también

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


