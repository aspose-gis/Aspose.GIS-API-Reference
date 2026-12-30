---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoConvert yöntemi. Koordinatları içeren dizeyi IPoint nesnesine dönüştürür"
type: docs
weight: 20
url: /tr/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Koordinatları içeren dizeyi IPoint nesnesine dönüştürür.

```csharp
public static IPoint ParsePointText(string text)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Dönüştürülecek koordinatları içeren bir dize. Dize hem enlem hem de boylam koordinatlarını içermelidir. Koordinatlar boşluk, virgül veya noktalı virgül ile ayrılmalıdır. |

### Dönüş Değeri

Girdi dizesine eşdeğer koordinatlara sahip IPoint nesnesi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Açıklamalar

Örnekler: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Ayrıca Bakınız

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


