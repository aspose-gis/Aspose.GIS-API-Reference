---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "IDatabaseDataSource metode. Metode untuk membaca data geospasial"
type: docs
weight: 10
url: /id/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Metode untuk membaca data geospasial.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| koneksi | DbConnection | Objek Connection. |
| sqlParametrs | IDictionary`2 | Kumpulan parameter SQL |

### Nilai Kembali

Mengembalikan satu instance InMemoryLayer yang dibungkus dalam ReadVectorWrapper untuk melakukan transformasi geometri tambahan sesuai permintaan.

## Catatan

Koneksi harus dikonfigurasi dan dalam status terbuka.

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Metode untuk membaca data geospasial dalam sebuah transaksi..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| koneksi | DbConnection | Objek Connection. |
| transaksi | DbTransaction | Transaksi saat ini. |
| sqlParametrs | IDictionary`2 | Kumpulan parameter SQL |

### Nilai Kembali

Mengembalikan satu instance InMemoryLayer yang dibungkus dalam ReadVectorWrapper untuk melakukan transformasi geometri tambahan sesuai permintaan.

## Catatan

Koneksi harus dikonfigurasi dan dalam status terbuka.

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


