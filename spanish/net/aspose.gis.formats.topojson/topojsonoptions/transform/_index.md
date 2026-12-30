---
title: "TopoJsonOptions.Transform"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad TopoJsonOptions. Especifica el objeto de transformación a usar para cuantizar coordenadas y codificar en delta los arcos en el TopoJSON de salida."
type: docs
weight: 60
url: /es/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Especifica el objeto de transformación a usar para cuantizar coordenadas y codificar por delta los arcos en el TopoJSON de salida.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Observaciones

Esta es una opción de escritura - no afecta la lectura. Esta opción es mutuamente excluyente con [`QuantizationNumber`](../quantizationnumber/) - solo una de estas dos opciones puede no ser `null`. Si no es `null`, las coordenadas de salida de TopoJSON se cuantizan y los arcos se codifican en delta con el objeto de transformación especificado. Consulte la especificación de TopoJSON para obtener más detalles sobre el objeto de transformación. El valor predeterminado es `null`.

### Ver también

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


