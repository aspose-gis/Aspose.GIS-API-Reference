---
title: "Interfaz ICircularString"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Interfaz Aspose.Gis.Geometries.ICircularString. Una curva multivértice con interpolación circular entre puntos"
type: docs
weight: 2740
url: /es/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Una curva de múltiples vértices con interpolación circular entre puntos.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Obtiene una copia editable de esta geometría. |

## Observaciones

El `CircularString` consta de uno o más segmentos de arco circular conectados de extremo a extremo. Los primeros tres puntos definen el primer segmento. El primer punto es el punto de inicio del arco. El segundo punto es cualquier punto intermedio del arco que no sea el punto de inicio o de fin. El tercer punto es el final del arco. Los arcos subsiguientes se definen solo por sus puntos intermedios y finales, ya que el punto de inicio se define implícitamente como el punto final del segmento anterior.

### Ver también

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


