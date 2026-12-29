---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà DriverOptions. Una tolleranza da usare per linearizzare le geometrie curve."
type: docs
weight: 50
url: /it/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

Una tolleranza da utilizzare per linearizzare le geometrie curve.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

La tolleranza da passare a [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) prima di aggiungere le geometrie.

## Osservazioni

Questa è un'opzione di creazione - non influisce sull'apertura. Se il driver non supporta geometrie non lineari, queste vengono automaticamente linearizzate. Questa proprietà specifica un argomento per il metodo [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) che viene utilizzato per la linearizzazione.

### Vedi anche

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


