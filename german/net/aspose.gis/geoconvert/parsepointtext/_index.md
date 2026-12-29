---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeoConvert-Methode. Konvertiert die Zeichenkette, die Koordinaten enthält, in ein IPoint-Objekt"
type: docs
weight: 20
url: /de/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Konvertiert die Zeichenkette, die Koordinaten enthält, in ein IPoint-Objekt.

```csharp
public static IPoint ParsePointText(string text)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Eine Zeichenkette, die zu konvertierende Koordinaten enthält. Die Zeichenkette sollte sowohl den Breitengrad als auch den Längengrad enthalten. Koordinaten sollten durch Leerzeichen, Komma oder Semikolon getrennt werden. |

### Rückgabewert

IPoint-Objekt mit Koordinaten, die dem Eingabestring entsprechen.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Bemerkungen

Beispiele: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Siehe auch

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


