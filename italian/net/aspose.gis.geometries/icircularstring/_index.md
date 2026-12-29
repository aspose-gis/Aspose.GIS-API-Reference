---
title: "Interfaccia ICircularString"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Interfaccia Aspose.Gis.Geometries.ICircularString. Una curva multiverte con interpolazione circolare tra i punti."
type: docs
weight: 2740
url: /it/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Una curva multi-vertice con interpolazione circolare tra i punti.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Ottiene una copia modificabile di questa geometria. |

## Osservazioni

Il `CircularString` è composto da uno o più segmenti di arco circolare collegati estremità a estremità. I primi tre punti definiscono il primo segmento. Il primo punto è il punto di inizio dell'arco. Il secondo punto è qualsiasi punto intermedio sull'arco diverso dal punto di inizio o di fine. Il terzo punto è il punto finale dell'arco. Gli archi successivi sono definiti solo dai loro punti intermedi e finali, poiché il punto di inizio è implicitamente definito come il punto finale del segmento precedente.

### Vedi anche

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


