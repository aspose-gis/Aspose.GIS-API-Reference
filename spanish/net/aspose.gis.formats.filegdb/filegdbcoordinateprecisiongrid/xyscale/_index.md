---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "FileGdbCoordinatePrecisionGrid propiedad. Obtiene o establece la escala de las coordenadas X y Y. Si se establece en null, se usa el valor predeterminado."
type: docs
weight: 60
url: /es/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Obtiene o establece la escala de las coordenadas X e Y. Si se establece en `null` se usa el valor predeterminado.

```csharp
public double? XYScale { get; set; }
```

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El argumento no es positivo. |

## Observaciones

El valor predeterminado es `1e9` para [`VectorLayer`](../../../aspose.gis/vectorlayer/) con un [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) geográfico y `XYScale = 1 / XYTolerance * 10` para [`VectorLayer`](../../../aspose.gis/vectorlayer/) con un [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) proyectado.

### Ver también

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


