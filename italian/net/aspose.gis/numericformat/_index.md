---
title: "Classe NumericFormat"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.NumericFormat class. NumericFormat sono usati per formattare i tipi numerici comuni in testo"
type: docs
weight: 3440
url: /it/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` è usato per formattare i tipi numerici comuni in testo.

```csharp
public abstract class NumericFormat
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Converte e tenta di garantire che un valore numerico convertito in una stringa venga nuovamente analizzato nello stesso valore numerico. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Converte un numero in un testo a virgola fissa senza notazione scientifica. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Converte un numero nella forma più compatta, a virgola fissa o scientifica, a seconda del tipo di numero e della presenza di uno specificatore di precisione. Consigliato da utilizzare. |

## Osservazioni

Esistono tre tipi di `NumericFormat`: General - notazione a virgola fissa o scientifica. Un certo numero di cifre è significativo. RoundTrip - notazione a virgola fissa o scientifica. Il massimo delle cifre è significativo. Flat - notazione a virgola fissa. Un certo numero di cifre è significativo.  Un `NumericFormat` può essere impostato su [`IGeometry`](../../aspose.gis.geometries/igeometry/) tramite [`AsText`](../../aspose.gis.geometries/igeometry/astext/) per specificare il formato numerico quando si traduce la geometria nella sua rappresentazione Well-Known Text (WKT).

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


