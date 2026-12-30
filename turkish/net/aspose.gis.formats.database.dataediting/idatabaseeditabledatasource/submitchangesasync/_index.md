---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IDatabaseEditableDataSource yöntemi. Birikmiş değişiklikleri veritabanına kaydetmenizi sağlar"
type: docs
weight: 10
url: /tr/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Biriktirilmiş değişiklikleri veritabanına kaydetmenizi sağlar.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | VectorLayer | Değişiklikleri izleme yeteneğine sahip bir katman. |
| bağlantı | DbConnection | Veritabanına açık bir bağlantı. |
| işlem | DbTransaction | Transaction |

### Dönüş Değeri

Task

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException |  |

## Açıklamalar

Katmanın değişiklikleri izleme yeteneği yoksa, InvalidOperationException istisnası fırlatılır. Bağlantı açık değilse, InvalidOperationException istisnası fırlatılır.

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


