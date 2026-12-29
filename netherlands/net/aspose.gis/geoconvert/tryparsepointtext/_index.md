---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoConvert‑methode. Converteert de tekenreeks die coördinaten bevat naar een IPoint‑object. Een retourwaarde geeft aan of de conversie geslaagd is of mislukt."
type: docs
weight: 30
url: /nl/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Converteert de tekenreeks die coördinaten bevat naar een IPoint-object. Een retourwaarde geeft aan of de conversie geslaagd is of mislukt.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tekst | String | Een tekenreeks die coördinaten bevat om te converteren. De tekenreeks moet zowel de breedtegraad als de lengtegraad bevatten. Coördinaten moeten gescheiden worden door witruimte, een komma of een puntkomma. |
| punt | IPoint& | Wanneer deze methode terugkeert, bevat het het IPoint‑object met geparseerde coördinaten, als de conversie geslaagd is, of null als de conversie mislukt. |

### Retourwaarde

True als de tekst succesvol is geparseerd, anders False.

## Opmerkingen

Voorbeelden: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Zie ook

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


