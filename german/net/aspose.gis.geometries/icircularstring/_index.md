---
title: "Schnittstelle ICircularString"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.ICircularString Schnittstelle. Eine mehrvertexige Kurve mit kreisförmiger Interpolation zwischen Punkten."
type: docs
weight: 2740
url: /de/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Eine mehrpunktige Kurve mit kreisförmiger Interpolation zwischen den Punkten.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |

## Bemerkungen

Der `CircularString` besteht aus einem oder mehreren kreisförmigen Bogenabschnitten, die End‑zu‑Ende verbunden sind. Die ersten drei Punkte definieren den ersten Abschnitt. Der erste Punkt ist der Startpunkt des Bogens. Der zweite Punkt ist ein beliebiger Zwischenpunkt auf dem Bogen, der weder Start‑ noch Endpunkt ist. Der dritte Punkt ist das Ende des Bogens. Nachfolgende Bögen werden nur durch ihre Zwischen‑ und Endpunkte definiert, da der Startpunkt implizit als Endpunkt des vorherigen Abschnitts angenommen wird.

### Siehe auch

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


