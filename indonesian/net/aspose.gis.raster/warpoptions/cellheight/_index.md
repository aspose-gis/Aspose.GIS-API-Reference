---
title: "WarpOptions.CellHeight"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti WarpOptions. Menentukan tinggi baru sel raster dalam satuan georeferensi target. Jika nilai disetel ke 0, CellHeight akan dihitung secara otomatis. Nilai default adalah 0."
type: docs
weight: 20
url: /id/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Menentukan tinggi baru sel raster (dalam satuan georeferensi target). Jika nilai disetel ke 0, `CellHeight` akan dihitung secara otomatis. Nilai default adalah "0".

```csharp
public double CellHeight { get; set; }
```

## Catatan

Jika tinggi disetel ke 0, nilai akan diambil dari tinggi sel asli atau dihitung dari [`Height`](../height/). Perhatikan bahwa `CellHeight` tidak dapat digunakan bersama [`Height`](../height/).

### Lihat Juga

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


