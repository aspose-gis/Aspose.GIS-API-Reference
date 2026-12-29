---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver"
type: docs
weight: 100
url: /id/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Nilai Boolean, yang menunjukkan apakah sistem referensi spasial yang ditentukan didukung oleh driver. `null` dianggap didukung oleh semua driver.

## Catatan

Jika sistem referensi spasial tidak didukung, dan Anda meneruskannya ke metode [`CreateLayer`](../createlayer/), sebuah NotSupportedException akan dilempar.

### Lihat Juga

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


