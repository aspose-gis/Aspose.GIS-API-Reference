---
title: "NumericFormat.General"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método NumericFormat. Convierte un número al más compacto entre notación de punto fijo o científica dependiendo del tipo de número y si hay un especificador de precisión presente. Se recomienda usar"
type: docs
weight: 30
url: /es/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Convierte un número a la notación más compacta, ya sea de punto fijo o científica, según el tipo de número y si está presente un especificador de precisión. Se recomienda su uso.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| precision | Int32 | La precisión define el número máximo de dígitos significativos que pueden aparecer en la cadena resultante. Si la precisión es cero, se usa el valor \"15\". La precisión máxima disponible es \"17\". |

### Valor devuelto

El especificador de formato General.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de dígitos significativos es menor que 0 o mayor que 17. |

## Observaciones

El código internamente está generando cadenas numéricas para WKT mediante: coordinate.ToString(\"G\", CultureInfo.InvariantCulture).

### Ver también

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


