---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoConvert-metoden. Konverterar strängen som innehåller koordinater till ett IPoint-objekt. Ett returvärde indikerar om konverteringen lyckades eller misslyckades."
type: docs
weight: 30
url: /sv/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Konverterar strängen som innehåller koordinater till ett IPoint-objekt. Ett returvärde indikerar om konverteringen lyckades eller misslyckades.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | En sträng som innehåller koordinater att konvertera. Strängen bör innehålla både latitud- och longitudkoordinater. Koordinaterna ska separeras med blanksteg, komma eller semikolon. |
| punkt | IPoint& | När denna metod returnerar innehåller den IPoint-objektet med de analyserade koordinaterna om konverteringen lyckades, eller null om konverteringen misslyckades. |

### Returvärde

Sant om texten analyserades framgångsrikt, annars Falskt.

## Anmärkningar

Exempel: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Se även

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


