---
title: "Geometry.FromBinary"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Membuat sebuah geometry dari representasi WellKnown Binary-nya"
type: docs
weight: 470
url: /id/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Membuat geometri dari representasi Well-Known Binary-nya.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| wkb | Byte[] | Representasi Well-Known Binary dari sebuah geometry. |

### Nilai Kembali

Sebuah geometri yang direpresentasikan oleh argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen bernilai null. |
| NotSupportedException | Argumen mewakili geometri dengan tipe yang tidak didukung. |
| FormatException | Argumen bukan Well-Known Binary yang valid. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Membuat geometri dari representasi Well-Known Binary-nya.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| wkb | Byte[] | Representasi Well-Known Binary dari sebuah geometry. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem Referensi Spasial yang akan diberikan ke geometri. |

### Nilai Kembali

Sebuah geometri yang direpresentasikan oleh argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen bernilai null. |
| NotSupportedException | Argumen mewakili geometri dengan tipe yang tidak didukung. |
| FormatException | Argumen bukan Well-Known Binary yang valid. |

## Catatan

Jika ada byte tambahan setelah geometry, pengecualian FormatException akan dilempar.

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


