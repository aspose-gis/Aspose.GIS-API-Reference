---
title: "Antarmuka IFromDefinitionDataSource"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Antarmuka Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource. Menyediakan kemampuan untuk membaca data geospasial dari basis data melalui LINQ dan memperbaruinya."
type: docs
weight: 1770
url: /id/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Memberikan kemampuan untuk membaca data geospasial dari basis data melalui LINQ dan memperbaruinya.

```csharp
public interface IFromDefinitionDataSource
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Properti yang mengembalikan objek yang mengimplementasikan IQueryable yang memungkinkan kueri LINQ dilakukan terhadap basis data. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Memungkinkan pembuatan lapisan kosong. Ini dapat berguna saat hanya menambahkan catatan baru ke basis data. Namun nantinya lapisan tersebut dapat digunakan untuk menyunting catatan yang baru ditambahkan. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Memungkinkan untuk menyimpan perubahan yang terakumulasi pada lapisan yang terakhir diekstrak. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Konfigurasi wajib, koneksi saat ini. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Bukan pengaturan wajib, jika diperlukan untuk melakukan serangkaian operasi dalam sebuah transaksi. |

### Lihat Juga

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


