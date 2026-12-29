---
title: "SpatialReferenceSystem.Validate"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystem. Menentukan apakah SRS ini valid"
type: docs
weight: 240
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Tentukan apakah SRS ini valid.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| errorMessage | String& | Jika metode mengembalikan `false`, maka ini adalah deskripsi ketidakvalidan. |

### Nilai Kembali

`true` jika SRS valid, `false` jika tidak.

## Catatan

SRS yang valid harus memiliki elipsoid yang valid. - SRS Geografis harus memiliki tepat satu sumbu Timur/Barat, tepat satu sumbu Utara/Selatan, dan sumbu Naik/Turun opsional (sumbu opsional hadir ketika SRS geografis merupakan gabungan dari SRS geografis 2D dan SRS vertikal). - SRS Proyeksi harus memiliki tepat satu sumbu Timur/Barat, tepat satu sumbu Utara/Selatan, dan sumbu Naik/Turun opsional (sumbu opsional hadir ketika SRS proyeksi merupakan gabungan dari SRS geografis 2D dan SRS vertikal). - SRS Geosentrik harus memiliki tepat satu sumbu Timur/Barat, tepat satu sumbu Utara/Selatan, dan tepat satu sumbu Lainnya. - SRS Vertikal harus memiliki tepat satu sumbu Naik/Turun. - SRS Lokal harus memiliki setidaknya satu sumbu. Arah sumbu tidak meter. - SRS Gabungan harus merupakan kombinasi dari SRS Geografis/Proyeksi yang valid dan SRS Vertikal yang valid.

### Lihat Juga

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


