---
title: "Geometry.FromText"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Membuat geometri dari representasi WellKnown Text-nya."
type: docs
weight: 480
url: /id/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Membuat geometri dari representasi Well-Known Text-nya.

```csharp
public static IGeometry FromText(string wkt)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| wkt | String | Representasi Well-Known Text dari sebuah geometri. |

### Nilai Kembali

Sebuah geometri yang direpresentasikan oleh argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen bernilai null. |
| NotSupportedException | Argumen mewakili geometri dengan tipe yang tidak didukung. |
| FormatException | Argumen bukan Well-Known Text yang valid. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Membuat geometri dari representasi Well-Known Text-nya.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| wkt | String | Representasi Well-Known Text dari sebuah geometri. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem Referensi Spasial yang akan diberikan ke geometri. |

### Nilai Kembali

Sebuah geometri yang direpresentasikan oleh argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen bernilai null. |
| NotSupportedException | Argumen mewakili geometri dengan tipe yang tidak didukung. |
| FormatException | Argumen bukan Well-Known Text yang valid. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


