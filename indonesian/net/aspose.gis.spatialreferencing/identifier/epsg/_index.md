---
title: "Identifier.Epsg"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Identifier. Membuat Identifier baru yang merepresentasikan identifier EPSG dengan kode epsgCode"
type: docs
weight: 20
url: /id/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Membuat Identifier baru yang mewakili identifier EPSG dengan kode *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| epsgCode | Int32 | Kode Epsg. |

### Nilai Kembali

Identifier baru dengan [`AuthorityName`](../authorityname/) "EPSG" dan [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Jika *epsgCode* kurang dari 0 - kembalikan `null`;

### Lihat Juga

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


