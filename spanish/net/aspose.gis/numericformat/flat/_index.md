---
title: "NumericFormat.Flat"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método NumericFormat. Convierte un número a texto de punto fijo sin notación científica"
type: docs
weight: 20
url: /es/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Convierte un número a texto de punto fijo sin notación científica.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| significantDigits | Int32 | Número de dígitos significativos. La precisión máxima disponible es \"308\" |

### Valor devuelto

El especificador de precisión de redondeo.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de dígitos significativos es menor que 0 o mayor que 308. |

## Observaciones

Internamente el código genera cadenas numéricas para WKT mediante: coordinate.ToString(\"0.##..\", CultureInfo.InvariantCulture) decisión.

### Ver también

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


