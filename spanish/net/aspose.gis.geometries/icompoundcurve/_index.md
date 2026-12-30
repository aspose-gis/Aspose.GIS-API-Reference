---
title: "Interfaz ICompoundCurve"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Interfaz Aspose.Gis.Geometries.ICompoundCurve. Una curva que representa una secuencia de curvas contiguas de modo que las curvas adyacentes están unidas en sus puntos finales."
type: docs
weight: 2750
url: /es/net/aspose.gis.geometries/icompoundcurve/
---
## ICompoundCurve interface

Una curva que representa una secuencia de curvas contiguas de modo que las curvas adyacentes se unen en sus puntos finales.

```csharp
public interface ICompoundCurve : ICurve, IEnumerable<ICurve>, IEquatable<ICompoundCurve>
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Count](../../aspose.gis.geometries/icompoundcurve/count/) { get; } | Obtiene el número de curvas en el `ICompoundCurve`. |
| [Item](../../aspose.gis.geometries/icompoundcurve/item/) { get; } | Obtiene el [`ICurve`](../icurve/) en el índice especificado. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icompoundcurve/toeditable/)() | Obtiene una copia editable de esta geometría. |

### Ver también

* interface [ICurve](../icurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


