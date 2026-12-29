---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode DatabaseQueryDataSourceBuilder. Mengonfigurasi nama bidang dari mana geometri akan diekstrak"
type: docs
weight: 40
url: /id/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Mengonfigurasi nama bidang dari mana geometri akan diekstrak.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama bidang geometri. |

### Nilai Kembali

[`DatabaseQueryDataSourceBuilder`](../)

## Catatan

Format biner yang saat ini didukung, yaitu di sisi basis data metode yang tersedia adalah ST_AsBinary, ST_AsWKB, ST_AsEWKB. Dan jika Anda menggunakan metode selain Extended WKB, yang sudah berisi id srs (srid), Anda harus menggunakan bidang tambahan dengan informasi srid dan mengkonfigurasikannya melalui [`SridField`](../sridfield/).

### Lihat Juga

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


