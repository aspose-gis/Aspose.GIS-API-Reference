---
title: "Antarmuka IDatabaseEditableDataSource"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Antarmuka Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource. Objek yang mengimplementasikan antarmuka ini memiliki kemampuan untuk menerima lapisan dengan kemampuan melacak perubahan dan menyimpannya ke basis data."
type: docs
weight: 1720
url: /id/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Objek yang mengimplementasikan antarmuka ini memiliki kemampuan untuk menerima lapisan dengan kemampuan melacak perubahan dan menyimpannya ke basis data.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Metode

| Nama | Deskripsi |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Memungkinkan Anda menyimpan perubahan yang terkumpul ke basis data. |

## Catatan

Untuk mendapatkan lapisan yang dapat dilacak, Anda perlu memanggil [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) saat mengonfigurasi sumber data dan kemudian mengambil lapisan melalui [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Lihat Juga

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


