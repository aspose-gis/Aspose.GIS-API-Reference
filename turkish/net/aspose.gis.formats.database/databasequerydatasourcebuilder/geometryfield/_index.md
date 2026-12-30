---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS for .NET API Referansı"
description: "DatabaseQueryDataSourceBuilder yöntemi. Geometrinin çıkarılacağı alanın adını yapılandırır"
type: docs
weight: 40
url: /tr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Geometrinin çıkarılacağı alanın adını yapılandırır.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Geometri alanının adı. |

### Dönüş Değeri

[`DatabaseQueryDataSourceBuilder`](../)

## Açıklamalar

Şu anda desteklenen ikili format, yani veritabanı tarafında yöntemler ST_AsBinary, ST_AsWKB, ST_AsEWKB'dir. Ve eğer Genişletilmiş WKB dışındaki yöntemleri kullanıyorsanız, bu zaten srs kimliğini (srid) içerir, srid bilgisiyle ek bir alan kullanmalı ve bunu [`SridField`](../sridfield/) aracılığıyla yapılandırmalısınız.

### Ayrıca Bakınız

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


