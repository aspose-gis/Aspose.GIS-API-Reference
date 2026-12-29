---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo NumericFormat. Converte un numero in un testo a punto fisso senza notazione scientifica"
type: docs
weight: 20
url: /it/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Converte un numero in un testo a virgola fissa senza notazione scientifica.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| significantDigits | Int32 | Numero di cifre significative. La precisione massima disponibile è "308" |

### Valore di ritorno

Il specificatore di precisione di arrotondamento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di cifre significative è inferiore a 0 o superiore a 308. |

## Osservazioni

Il codice genera internamente stringhe numeriche per WKT tramite: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) decisione.

### Vedi anche

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


