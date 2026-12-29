---
title: "Geometry.AsText"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Mentranslasikan geometry ini ke representasi WellKnown Text-nya"
type: docs
weight: 130
url: /id/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

```csharp
public string AsText()
```

### Nilai Kembali

Representasi Well-Known Text dari geometry ini.

## Catatan

Output dari metode ini berada dalam varian Iso WKT. Format numerik default adalah [`General`](../../../aspose.gis/numericformat/general/) (dengan presisi "0").

### Lihat Juga

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

```csharp
public string AsText(WktVariant variant)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| varian | WktVariant | Varian Well-Known Text yang akan digunakan. |

### Nilai Kembali

Representasi Well-Known Text dari geometry ini.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NotSupportedException | Geometry tidak dapat direpresentasikan dalam varian WKT yang diminta. Saat ini hal ini terjadi ketika [`HasCurveGeometry`](../hascurvegeometry/) dari geometry bernilai `true` dan varian WKT adalah SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* bukan [`WktVariant`](../../wktvariant/) yang valid. |

## Catatan

Format numerik default adalah [`General`](../../../aspose.gis/numericformat/general/) (dengan presisi "0").

### Lihat Juga

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| varian | WktVariant | Varian Well-Known Text yang akan digunakan. |
| format | NumericFormat | Format koordinat untuk konversi ke string. Lihat [`NumericFormat`](../../../aspose.gis/numericformat/) untuk mendapatkannya. |

### Nilai Kembali

Representasi Well-Known Text dari geometry ini.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NotSupportedException | Geometry tidak dapat direpresentasikan dalam varian WKT yang diminta. Saat ini hal ini terjadi ketika [`HasCurveGeometry`](../hascurvegeometry/) dari geometry bernilai `true` dan varian WKT adalah SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* bukan [`WktVariant`](../../wktvariant/) yang valid. |

### Lihat Juga

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


