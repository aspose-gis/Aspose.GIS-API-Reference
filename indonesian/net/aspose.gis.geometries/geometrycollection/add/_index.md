---
title: "GeometryCollection.Add"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeometryCollection. Menambahkan geometri yang ditentukan ke dalam koleksi"
type: docs
weight: 110
url: /id/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Menambahkan geometri yang ditentukan ke dalam koleksi.

```csharp
public void Add(IGeometry geometry)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| geometri | IGeometry | Geometri yang akan ditambahkan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tersebut bernilai `null`. |
| ArgumentException | Koleksi tidak menerima geometri dengan tipe ini. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometri ini dan [`SpatialReferenceSystem`](../spatialreferencesystem/) dari argumen keduanya tidak `null` dan tidak sama satu sama lain.` |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


