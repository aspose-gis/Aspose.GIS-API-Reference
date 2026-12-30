---
title: "FileGdbOptions.XYTolerance"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad FileGdbOptions. Tolerancia de ajuste X e Y"
type: docs
weight: 100
url: /es/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Tolerancia de ajuste X e Y.

```csharp
public double? XYTolerance { get; set; }
```

## Observaciones

Esta es una opción de creación y no afecta la lectura ni la edición. Este parámetro controla una tolerancia de ajuste utilizada para funciones avanzadas de ArcGIS. No afecta el comportamiento de Aspose.GIS, pero puede ser utilizada por ArcGIS. La unidad del parámetro es la unidad del sistema de referencia espacial. Si se establece en `null`, se utiliza el valor predeterminado. El valor predeterminado depende del sistema de referencia espacial y equivale a 0.000000008983153 grados para sistemas geográficos o 0.001 metros para sistemas proyectados (los valores se transforman a unidades del sistema de referencia espacial). Si el sistema de referencia espacial es desconocido, el valor predeterminado es 0.001.

### Ver también

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


