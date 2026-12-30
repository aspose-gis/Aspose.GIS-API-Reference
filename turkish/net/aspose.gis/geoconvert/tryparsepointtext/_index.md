---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoConvert yöntemi. Koordinatları içeren dizeyi IPoint nesnesine dönüştürür. Dönen değer, dönüşümün başarılı olup olmadığını gösterir."
type: docs
weight: 30
url: /tr/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Koordinatları içeren dizeyi IPoint nesnesine dönüştürür. Döndürülen değer, dönüşümün başarılı olup olmadığını gösterir.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Dönüştürülecek koordinatları içeren bir dize. Dize hem enlem hem de boylam koordinatlarını içermelidir. Koordinatlar boşluk, virgül veya noktalı virgül ile ayrılmalıdır. |
| nokta | IPoint& | Bu yöntem döndüğünde, dönüşüm başarılıysa ayrıştırılmış koordinatlarla IPoint nesnesini, aksi takdirde dönüşüm başarısızsa null değerini içerir. |

### Dönüş Değeri

Metin başarıyla ayrıştırıldıysa True, aksi takdirde False.

## Açıklamalar

Örnekler: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Ayrıca Bakınız

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


