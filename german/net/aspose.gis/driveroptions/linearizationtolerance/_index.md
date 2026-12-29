---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "DriverOptions-Eigenschaft. Eine Toleranz, die zur Lineariserung von Kurvengeometrien verwendet wird."
type: docs
weight: 50
url: /de/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

Ein Toleranzwert, der zur Lineariserung von Kurvengeometrien verwendet wird.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

Die Toleranz, die an [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) übergeben wird, bevor Geometrien hinzugefügt werden.

## Bemerkungen

Dies ist eine Erstellungsoption – sie beeinflusst das Öffnen nicht. Wenn der Treiber nicht-lineare Geometrien nicht unterstützt, werden sie automatisch linearisiert. Diese Eigenschaft gibt ein Argument für die Methode [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) an, das für die Lineariserung verwendet wird.

### Siehe auch

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


