---
title: "PrecisionModel.Rounding"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método PrecisionModel. Devuelve un modelo de precisión de redondeo. Según el modelo de precisión de redondeo, solo un número limitado de dígitos es significativo"
type: docs
weight: 20
url: /es/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Devuelve un modelo de precisión de redondeo. Según el modelo de precisión de redondeo, solo un número limitado de dígitos son significativos.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| significantDigits | Int32 | Número de dígitos significativos. |

### Valor devuelto

Modelo de precisión de redondeo.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El número de dígitos significativos es menor que 0 o mayor que 15. |

## Observaciones

Al aplicarse a una coordenada, se utiliza el siguiente código para reducir la precisión:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Ver también

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


