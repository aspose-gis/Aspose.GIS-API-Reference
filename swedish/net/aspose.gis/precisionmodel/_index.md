---
title: "Klass PrecisionModel"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.PrecisionModel-klass. PrecisionModel specificerar ett antal signifikanta siffror i en koordinat"
type: docs
weight: 3700
url: /sv/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` specificerar ett antal signifikanta siffror i en koordinat.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Returnerar en exakt precisionmodell. Enligt exakt precisionmodell är alla siffror i ett double‑värde signifikanta. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Hämtar ett värde som indikerar om denna precisionmodell är exakt. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Hämtar ett värde som indikerar om denna precisionmodell avrundar. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Hämtar antalet signifikanta siffror i en precisionmodell om den avrundar. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Returnerar en avrundande precisionmodell. Enligt avrundande precisionmodell är endast ett begränsat antal siffror signifikanta. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Fungerar som standardhashfunktion. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Implementerar operatorn !=. |

## Anmärkningar

Det finns två typer av PrecisionModel: Exakt `PrecisionModel` (alla siffror är signifikanta); Avrundad `PrecisionModel` (vissa siffror är signifikanta). En `PrecisionModel` kan sättas på [`VectorLayer`](../vectorlayer/) via [`DriverOptions`](../driveroptions/) för att avrunda koordinater när geometrier skrivs eller läses.

### Se även

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


