---
title: "SqlServerDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SqlServerDriver yöntemi. Veri setini açar."
type: docs
weight: 10
url: /tr/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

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
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


