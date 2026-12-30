---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeographicDatum yapıcı. Yeni bir örnek oluşturur"
type: docs
weight: 10
url: /tr/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Yeni bir örnek oluşturur.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Bu datumun adı. |
| elipsoit | Ellipsoid | Bu datumun elipsoidi. Boş olamaz. |
| toWgs84Parameters | BursaWolfParameters | Bu datumdaki koordinatları WGS84 datumundaki koordinatlara dönüştürmek için bursa wolf formülüne verilebilecek parametreler. Bu datum WGS84'e yakınsa ve dönüşüm gerekmezse, tüm değerleri 0 olarak ayarlanmış bursa wolf parametrelerini gönderin. Null ise, ToWgs84 [`IsNull`](../../bursawolfparameters/isnull/) parametrelerine ayarlanacaktır. |
| tanımlayıcı | Tanımlayıcı | Bu datumun tanımlayıcısı. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | elipsoit null. |

### Ayrıca Bakınız

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


