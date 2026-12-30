---
title: "Arayüz IFromDefinitionDataSource"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource arayüzü. Veritabanından coğrafi verileri LINQ aracılığıyla okuma ve güncelleme yeteneği sağlar"
type: docs
weight: 1770
url: /tr/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Veritabanından coğrafi verileri LINQ aracılığıyla okuma ve güncelleme yeteneği sağlar.

```csharp
public interface IFromDefinitionDataSource
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Bir IQueryable uygulayan ve veritabanına LINQ sorguları yapılmasını sağlayan bir nesne döndüren özellik. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Boş bir katman oluşturulmasına izin verir. Bu, yalnızca veritabanına yeni bir kayıt eklerken faydalı olabilir. Ancak daha sonra katman, yeni eklenen kayıtları düzenlemek için kullanılabilir. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Son çıkarılan katmanda birikmiş değişikliği kaydetmeye izin verir. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Zorunlu yapılandırma, mevcut bağlantı. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Zorunlu bir ayar değildir, bir işlem içinde bir dizi işlemi gerçekleştirmenin gerekli olduğu durumlarda. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


