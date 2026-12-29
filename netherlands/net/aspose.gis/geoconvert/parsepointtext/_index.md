---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoConvert-methode. Converteert de tekenreeks die coördinaten bevat naar een IPoint‑object."
type: docs
weight: 20
url: /nl/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Converteert de tekenreeks die coördinaten bevat naar een IPoint-object.

```csharp
public static IPoint ParsePointText(string text)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tekst | String | Een tekenreeks die coördinaten bevat om te converteren. De tekenreeks moet zowel de breedtegraad als de lengtegraad bevatten. Coördinaten moeten gescheiden worden door witruimte, een komma of een puntkomma. |

### Retourwaarde

IPoint‑object met coördinaten die gelijk zijn aan de invoertekenreeks.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Opmerkingen

Voorbeelden: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Zie ook

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


