---
title: "Struktur Measurement"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Measurement struktur. Ett tal som indikerar en renderingsmätning"
type: docs
weight: 4190
url: /sv/net/aspose.gis.rendering/measurement/
---
## Measurement structure

Ett tal som indikerar en renderingsmätning.

```csharp
public struct Measurement
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | Skapar ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | En mätning med noll längd. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | En måttenhet. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | Ett tal som indikerar längden på mätningen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i tum. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i kartors rumsliga referensenheter. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i meter på jorden. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i millimeter. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i pixlar. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | Returnerar en ny instans av `Measurement` som representerar längd i punkter. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | Returnerar den här instansen konverterad till sträng. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | Dela mätning med faktor. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | Returnerar en ny instans av `Measurement` som representerar längd i pixlar. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | Multiplicerar mätning med faktor. |

### Se även

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


