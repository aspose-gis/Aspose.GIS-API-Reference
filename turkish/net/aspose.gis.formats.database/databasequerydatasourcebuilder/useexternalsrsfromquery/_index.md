---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS for .NET API Referansı"
description: "DatabaseQueryDataSourceBuilder yöntemi. Veri kaynağını, Aspose.GIS kütüphanesindeki önceden yüklü verileri atlayarak üçüncü taraf uzamsal referans sistemi verilerini kullanacak şekilde yapılandırmanıza olanak tanır."
type: docs
weight: 60
url: /tr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Aspose.GIS kütüphanesindeki önceden yüklü verileri atlayarak, veri kaynağını üçüncü taraf mekansal referans sistemi verilerini kullanacak şekilde yapılandırmanıza olanak tanır.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| srsQuery | String | Özellikleri almak için ana sorguda kullanılan ek uzamsal koordinat sistemleri hakkında bilgi almak için sorgu. |

### Dönüş Değeri

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Açıklamalar

Veritabanından önceden çıkarılan ancak ana sorguda kullanılan uzamsal referans sistemleri listesinde bulunmaması durumunda, kütüphanenin yerleşik srs'yi kullanmaya çalışacağını bilmek önemlidir. Sorgu örneği: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Ayrıca Bakınız

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


