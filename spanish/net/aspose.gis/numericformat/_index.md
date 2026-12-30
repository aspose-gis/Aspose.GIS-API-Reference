---
title: "Clase NumericFormat"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.NumericFormat class. NumericFormat se utiliza para formatear tipos numéricos comunes en texto"
type: docs
weight: 3440
url: /es/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` se utiliza para formatear tipos numéricos comunes en texto.

```csharp
public abstract class NumericFormat
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Convierte y trata de asegurar que un valor numérico convertido a cadena se vuelva a analizar al mismo valor numérico. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Convierte un número a texto de punto fijo sin notación científica. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Convierte un número a la notación más compacta, ya sea de punto fijo o científica, según el tipo de número y si está presente un especificador de precisión. Se recomienda su uso. |

## Observaciones

Hay tres tipos de `NumericFormat`: General - notación de punto fijo o científica. Un número de dígitos es significativo. RoundTrip - notación de punto fijo o científica. El máximo de dígitos es significativo. Flat - notación de punto fijo. Un número de dígitos es significativo.  Un `NumericFormat` puede establecerse en [`IGeometry`](../../aspose.gis.geometries/igeometry/) mediante [`AsText`](../../aspose.gis.geometries/igeometry/astext/) para especificar el formato numérico al traducir la geometría a su representación Well-Known Text (WKT).

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


