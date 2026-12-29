---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode DatabaseQueryDataSourceBuilder. Memungkinkan Anda mengonfigurasi sumber data untuk menggunakan data sistem referensi spasial pihak ketiga dengan melewati data yang sudah dipasang sebelumnya dalam pustaka Aspose.GIS"
type: docs
weight: 60
url: /id/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Memungkinkan Anda mengonfigurasi sumber data untuk menggunakan data sistem referensi spasial pihak ketiga, melewati data yang telah dipasang sebelumnya dalam pustaka Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| srsQuery | String | Kueri untuk mengambil informasi tentang sistem koordinat spasial tambahan yang digunakan dalam kueri utama untuk mengambil fitur. |

### Nilai Kembali

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Catatan

Penting untuk diketahui bahwa jika tidak ada dalam daftar sistem referensi spasial yang diekstrak sebelumnya dari basis data tetapi digunakan dalam kueri utama, pustaka akan mencoba menggunakan srs bawaan. Contoh kueri: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Lihat Juga

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


