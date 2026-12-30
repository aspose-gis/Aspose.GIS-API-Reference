---
title: "PostGisDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "PostGisDriver yöntemi. Veri kümesini açar"
type: docs
weight: 30
url: /tr/net/aspose.gis.formats.postgis/postgisdriver/opendataset/
---
## PostGisDriver.OpenDataset method

Veri kümesini açar.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bağlantı | IDbConnection | Veritabanına açılmış bağlantı. |

### Dönüş Değeri

Bir [`Dataset`](../../../aspose.gis/dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Bağlantı `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [PostGisDriver](../)
* namespace [Aspose.Gis.Formats.PostGis](../../postgisdriver/)
* assembly [Aspose.GIS](../../../)


