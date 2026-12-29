---
title: "IGeometry.AsBinary"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Mentranslasikan geometri ini ke representasi WellKnown Binary-nya"
type: docs
weight: 100
url: /id/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

Menerjemahkan geometri ini ke representasi Well-Known Binary-nya.

```csharp
public byte[] AsBinary()
```

### Nilai Kembali

Representasi Well-Known Binary dari geometry ini.

## Catatan

Output dari metode ini berada dalam varian Iso WKB.

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Menerjemahkan geometri ini ke representasi Well-Known Binary-nya.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| varian | WkbVariant | Varian Well-Known Binary yang akan digunakan. |

### Nilai Kembali

Representasi Well-Known Binary dari geometry ini.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NotSupportedException | Geometry tidak dapat direpresentasikan dalam varian WKB yang diminta. Saat ini hal ini terjadi ketika [`HasCurveGeometry`](../hascurvegeometry/) dari geometry bernilai `true` dan varian WKB adalah SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *varian* tidak valid untuk [`WkbVariant`](../../wkbvariant/). |

### Lihat Juga

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


