---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad FileGdbOptions. Indica si las coordenadas deben estar dentro del rango válido"
type: docs
weight: 30
url: /es/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Si las coordenadas deben estar dentro del rango válido.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Observaciones

Esta es una opción de creación y no afecta la lectura ni la edición. Si se establece en `true` se lanzará una excepción al intentar escribir una coordenada con valores fuera del rango válido. Si se establece en `false` dicha coordenada se escribirá silenciosamente. El rango válido está definido por [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Consulte la documentación de [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) para leer cómo se determina el rango válido a partir de la cuadrícula de precisión de coordenadas. El valor predeterminado es `false`.

### Ver también

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


