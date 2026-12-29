---
title: "Schnittstelle ICurve"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.ICurve Schnittstelle. Eine Schnittstelle für den ICurve-Typ ICurve ist eine Sequenz von Punkten"
type: docs
weight: 2760
url: /de/net/aspose.gis.geometries/icurve/
---
## ICurve interface

Eine Schnittstelle für den ICurve-Typ `ICurve` ist eine Sequenz von Punkten.

```csharp
public interface ICurve : IGeometry
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | Gibt eine Kopie des Endpunkts der Kurve zurück. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | Ermittelt einen Wert, der angibt, ob eine Kurve geschlossen ist. Eine Kurve ist geschlossen, wenn ihr Startpunkt dem Endpunkt entspricht. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | Gibt eine Kopie des Startpunkts der Kurve zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`. |

### Siehe auch

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


