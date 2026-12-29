---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode DatabaseQueryDataSourceBuilder. Mengonfigurasi lapisan hasil untuk melacak perubahan dan membuat sumber data untuk menyinkronkan perubahan yang dibuat"
type: docs
weight: 20
url: /id/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Konfigurasikan lapisan hasil untuk melacak perubahan dan buat sumber data untuk menyinkronkan perubahan yang dibuat.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| tableName | String | Nama tabel tempat perubahan akan dilakukan. |
| identityAttribute | String | Atribut sebuah fitur yang akan diperlakukan sebagai identifikasi unik fitur tersebut. |
| overwriteSameKey | Boolean | Jika flag ini diatur ke true, maka fitur yang baru ditambahkan dengan pengidentifikasi unik yang sama dengan yang sudah ada di lapisan, yang saat ini akan ditimpa, dan data akan dibaca sebagai diperbarui jika ditemukan perbedaan. |
| dbFunc | String | Fungsi yang akan disediakan dalam kueri SQL untuk mengubah data biner menjadi representasi data geografis dari basis data saat ini. |

### Nilai Kembali

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Lihat Juga

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


