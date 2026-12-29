---
title: "Klasse ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters Klasse. Parameter zum Erstellen eines projizierten SRS. Einige Parameter haben Standardwerte. Einige Parameter haben sinnvolle Standardwerte, sodass Sie ihnen nicht explizit Werte zuweisen müssen. Wenn Sie `null` für diese Parameter zuweisen, wird ein Standardwert verwendet. ProjectionMethodName und Base haben keine Standardwerte; Sie müssen für diese Eigenschaften einen nicht‑null Wert zuweisen."
type: docs
weight: 4680
url: /de/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parameter zum Erstellen eines projizierten SRS. Einige Parameter haben Standardwerte. Einige Parameter haben sinnvolle Standardwerte, sodass Sie ihnen nicht ausschließlich Werte zuweisen müssen. Wenn Sie `null` für diese Parameter zuweisen, wird ein Standardwert verwendet. [`ProjectionMethodName`](./projectionmethodname/) und [`Base`](./base/) haben keine Standardwerte – Sie müssen für diese Eigenschaften einen nicht `null` Wert zuweisen.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Erstellt eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Reihenfolge der Achsen. Standard ist XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Basis‑geografisches SRS (SRS, auf das die Projektion angewendet wird). Sie MÜSSEN diese Eigenschaft auf einen nicht `null` Wert setzen, um ein gültiges SRS zu erstellen; diese Eigenschaft hat keinen Standardwert. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Einheiten, die in diesem SRS verwendet werden. Standard ist [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Name des projizierten SRS. Standard ist "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Bezeichner der Projektionsmethode. Es gibt keinen Standardwert; Sie können diesen Parameter auf einen nicht `null` Wert setzen, wenn Sie der Projektion einen Bezeichner zuweisen möchten. Wenn Sie dies tun, liegt es an Ihnen, sicherzustellen, dass der Bezeichner zum konsistenten Namen der Projektionsmethode passt (der Name der Projektionsmethode ändert sich nicht, wenn Sie diese Eigenschaft setzen). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Name der Projektionsmethode. Es gibt keinen Standardwert und Sie MÜSSEN diesen Parameter auf einen nicht `null` Wert setzen, da ein projiziertes SRS ohne Projektionsnamen nutzlos ist. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Achse, die die X‑ (horizontale) Dimension beschreibt. Standard ist die Achse mit Ost‑Richtung. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Achse, die die Y‑ (vertikale) Dimension beschreibt. Standard ist die Achse mit Nord‑Richtung. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Fügt diesem SRS einen Projektionsparameter hinzu. Wenn bereits ein Parameter mit diesem Namen hinzugefügt wurde, wird er aktualisiert. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Liefert den Projektionsparameter mit dem angegebenen Namen. |

### Siehe auch

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


