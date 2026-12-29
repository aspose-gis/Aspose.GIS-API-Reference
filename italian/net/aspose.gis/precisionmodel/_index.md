---
title: "Classe PrecisionModel"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.PrecisionModel. PrecisionModel specifica un numero di cifre significative in una coordinata"
type: docs
weight: 3700
url: /it/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` specifica un numero di cifre significative in una coordinata.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Restituisce un modello di precisione esatto. Secondo il modello di precisione esatto tutte le cifre in un valore double sono significative. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Ottiene un valore che indica se questo modello di precisione è esatto. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Ottiene un valore che indica se questo modello di precisione è arrotondato. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Ottiene il numero di cifre significative in un modello di precisione se è arrotondato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Restituisce un modello di precisione arrotondato. Secondo il modello di precisione arrotondato solo un numero limitato di cifre è significativo. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Indica se l'oggetto corrente è uguale a un altro oggetto dello stesso tipo. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Indica se l'oggetto corrente è uguale a un altro oggetto dello stesso tipo. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Funziona come funzione hash predefinita. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Implementa l'operatore ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Implementa l'operatore !=. |

## Osservazioni

Esistono due tipi di PrecisionModel: Exact `PrecisionModel` (tutte le cifre sono significative); Rounded `PrecisionModel` (alcune cifre sono significative). Un `PrecisionModel` può essere impostato su [`VectorLayer`](../vectorlayer/) tramite [`DriverOptions`](../driveroptions/) per arrotondare le coordinate durante la scrittura o la lettura delle geometrie.

### Vedi anche

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


