---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS for .NET API Referansı"
description: "DatabaseQueryDataSourceBuilder yöntemi. Oluşan katmanı değişiklikleri izlemek için yapılandırın ve yapılan değişiklikleri senkronize edecek bir veri kaynağı oluşturun"
type: docs
weight: 20
url: /tr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Ortaya çıkan katmanı değişiklikleri izlemek için yapılandırın ve yapılan değişiklikleri senkronize etmek üzere bir veri kaynağı oluşturun.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tableName | String | Değişikliklerin yapılacağı tablonun adı. |
| identityAttribute | String | Bir özelliğin benzersiz şekilde tanımlanmasını sağlayacak özellik niteliği. |
| overwriteSameKey | Boolean | Bu bayrak true olarak ayarlanırsa, katmanda zaten bulunan aynı benzersiz tanımlayıcıya sahip yeni eklenen özellikler mevcut olanla üzerine yazılacak ve farklar bulunursa veri güncellenmiş olarak okunacaktır. |
| dbFunc | String | Mevcut veritabanının coğrafi veri temsiline ikili veriyi dönüştürmek için SQL sorgusunda sağlanacak fonksiyon. |

### Dönüş Değeri

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Ayrıca Bakınız

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


