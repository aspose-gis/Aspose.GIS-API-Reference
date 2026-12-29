---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeoConvert-Methode. Konvertiert die Zeichenkette, die Koordinaten enthält, in ein IPoint-Objekt. Der Rückgabewert gibt an, ob die Konvertierung erfolgreich war oder fehlgeschlagen ist."
type: docs
weight: 30
url: /de/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Konvertiert die Zeichenkette, die Koordinaten enthält, in ein IPoint-Objekt. Der Rückgabewert gibt an, ob die Konvertierung erfolgreich war oder fehlgeschlagen ist.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Eine Zeichenkette, die zu konvertierende Koordinaten enthält. Die Zeichenkette sollte sowohl den Breitengrad als auch den Längengrad enthalten. Koordinaten sollten durch Leerzeichen, Komma oder Semikolon getrennt werden. |
| point | IPoint& | Wenn diese Methode zurückkehrt, enthält sie das IPoint-Objekt mit den geparsten Koordinaten, falls die Konvertierung erfolgreich war, oder null, falls die Konvertierung fehlgeschlagen ist. |

### Rückgabewert

Wahr, wenn der Text erfolgreich geparst wurde, sonst Falsch.

## Bemerkungen

Beispiele: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Siehe auch

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


