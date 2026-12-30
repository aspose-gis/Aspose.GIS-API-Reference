---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "DatabaseDriver yöntemi. Veri kümesini açar."
type: docs
weight: 10
url: /tr/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Veri kümesini açar.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bağlantı | IDbConnection | Veritabanına açılmış bağlantı. |

### Dönüş Değeri

Bir [`Dataset`](../../dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Bağlantı `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


