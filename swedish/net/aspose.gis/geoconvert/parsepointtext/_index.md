---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoConvert-metoden. Konverterar strängen som innehåller koordinater till ett IPoint-objekt"
type: docs
weight: 20
url: /sv/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Konverterar strängen som innehåller koordinater till ett IPoint-objekt.

```csharp
public static IPoint ParsePointText(string text)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | En sträng som innehåller koordinater att konvertera. Strängen bör innehålla både latitud- och longitudkoordinater. Koordinaterna ska separeras med blanksteg, komma eller semikolon. |

### Returvärde

IPoint-objekt med koordinater som motsvarar indatasträngen.

### Undantag

| undantag | villkor |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Anmärkningar

Exempel: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Se även

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


