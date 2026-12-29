---
title: "NumericFormat.General"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo NumericFormat. Converte un numero nella forma più compatta, sia essa a punto fisso o notazione scientifica, a seconda del tipo di numero e della presenza di uno specificatore di precisione. Si consiglia di utilizzare"
type: docs
weight: 30
url: /it/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Converte un numero nella forma più compatta, a virgola fissa o scientifica, a seconda del tipo di numero e della presenza di uno specificatore di precisione. Consigliato da utilizzare.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| precisione | Int32 | La precisione definisce il numero massimo di cifre significative che possono apparire nella stringa di risultato. Se la precisione è zero, viene usato il valore "15". La precisione massima disponibile è "17". |

### Valore di ritorno

Il specificatore di formato General.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | Il numero di cifre significative è inferiore a 0 o superiore a 17. |

## Osservazioni

Il codice genera internamente stringhe numeriche per WKT tramite: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Vedi anche

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


