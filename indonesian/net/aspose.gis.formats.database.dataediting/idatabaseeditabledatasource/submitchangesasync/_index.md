---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IDatabaseEditableDataSource. Memungkinkan Anda menyimpan perubahan yang terkumpul ke basis data"
type: docs
weight: 10
url: /id/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Memungkinkan Anda menyimpan perubahan yang terkumpul ke basis data.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lapisan | VectorLayer | Sebuah lapisan dengan kemampuan melacak perubahan. |
| koneksi | DbConnection | Sebuah koneksi terbuka ke basis data. |
| transaksi | DbTransaction | Transaction |

### Nilai Kembali

Task

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException |  |

## Catatan

Jika lapisan tidak memiliki kemampuan melacak perubahan, pengecualian InvalidOperationException akan dilempar. Jika koneksi tidak terbuka, pengecualian InvalidOperationException akan dilempar.

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


