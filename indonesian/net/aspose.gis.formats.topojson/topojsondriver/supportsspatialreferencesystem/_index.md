---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode TopoJsonDriver. Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver"
type: docs
weight: 60
url: /id/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Nilai Boolean, yang menunjukkan apakah sistem referensi spasial yang ditentukan didukung oleh driver.

## Catatan

Untuk TopoJSON, satu-satunya sistem referensi spasial yang didukung adalah 'null', karena tidak ada cara untuk menyimpan informasi sistem referensi spasial dalam file TopoJSON dan spesifikasi TopoJSON tidak menentukan apa sistem referensi spasial dari geometri dalam file TopoJSON.

### Lihat Juga

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


