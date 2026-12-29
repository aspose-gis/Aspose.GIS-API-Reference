---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo PrecisionModel. Restituisce un modello di precisione di arrotondamento. Secondo il modello di precisione di arrotondamento solo un numero limitato di cifre è significativo."
type: docs
weight: 20
url: /it/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Restituisce un modello di precisione arrotondato. Secondo il modello di precisione arrotondato solo un numero limitato di cifre è significativo.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| significantDigits | Int32 | Numero di cifre significative. |

### Valore di ritorno

Modello di precisione di arrotondamento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di cifre significative è inferiore a 0 o superiore a 15. |

## Osservazioni

Quando applicato a una coordinata, il codice seguente è usato per ridurre la precisione:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Vedi anche

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


