---
title: "Interfaz ICurve"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Interfaz Aspose.Gis.Geometries.ICurve. Una interfaz para el tipo ICurve es una secuencia de puntos"
type: docs
weight: 2760
url: /es/net/aspose.gis.geometries/icurve/
---
## ICurve interface

Una interfaz para el tipo `ICurve` es una secuencia de puntos.

```csharp
public interface ICurve : IGeometry
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | Devuelve una copia del punto final de la curva. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | Obtiene un valor que indica si una curva está cerrada. Una curva está cerrada si su punto inicial es igual al punto final. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | Devuelve una copia del punto inicial de la curva. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | Obtiene una copia editable de esta geometría. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada. |

### Ver también

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


