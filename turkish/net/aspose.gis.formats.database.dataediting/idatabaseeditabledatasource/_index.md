---
title: "Arayüz IDatabaseEditableDataSource"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource arayüzü. Bu arayüzü uygulayan nesne, değişiklikleri izleme yeteneğine sahip bir katmanı kabul etme ve bunları veritabanına kaydetme yeteneğine sahiptir."
type: docs
weight: 1720
url: /tr/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Bu arayüzü uygulayan nesne, değişiklikleri izleme ve bunları veritabanına kaydetme yeteneğine sahip bir katmanı kabul etme yeteneğine sahiptir.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Biriktirilmiş değişiklikleri veritabanına kaydetmenizi sağlar. |

## Açıklamalar

İzlenebilir bir katman elde etmek için, veri kaynağını yapılandırırken [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) metodunu çağırmanız ve ardından katmanı [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/) ile almanız gerekir.

### Ayrıca Bakınız

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


