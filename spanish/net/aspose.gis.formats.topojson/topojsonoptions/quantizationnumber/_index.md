---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad TopoJsonOptions. Especifica el número de cuantización a usar para cuantizar coordenadas y codificar en delta los arcos en el TopoJSON de salida."
type: docs
weight: 50
url: /es/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Especifica el número de cuantización a usar para cuantizar coordenadas y codificar por delta los arcos en el TopoJSON de salida.

```csharp
public int? QuantizationNumber { get; set; }
```

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El argumento es menor que dos. |

## Observaciones

Esta es una opción de escritura - no afecta la lectura. Esta opción es mutuamente excluyente con [`Transform`](../transform/) - solo una de estas dos opciones puede no ser `null`. Si no es `null`, las coordenadas de salida de TopoJSON se cuantizan y los arcos se codifican en delta con el número de cuantización especificado. El número de cuantización determina la cantidad máxima de valores expresables por dimensión en las coordenadas cuantizadas resultantes; típicamente se elige una potencia de diez. El valor predeterminado es `null`.

### Ver también

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


