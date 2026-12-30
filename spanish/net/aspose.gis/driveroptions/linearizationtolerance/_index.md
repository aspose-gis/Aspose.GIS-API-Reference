---
title: "DriverOptions.LinearizationTolerance"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad DriverOptions. Una tolerancia para usar al linearizar geometrías de curvas"
type: docs
weight: 50
url: /es/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

Una tolerancia a usar para linearizar geometrías curvas.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

La tolerancia a pasar a [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) antes de añadir geometrías.

## Observaciones

Esta es una opción de creación - no afecta la apertura. Si el controlador no admite geometrías no lineales, se linealizan automáticamente. Esta propiedad especifica un argumento para el método [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) que se utiliza para la linealización.

### Ver también

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


