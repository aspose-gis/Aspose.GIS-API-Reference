---
title: "Geometry.AsText"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrini WellKnown Text temsiline çevirir"
type: docs
weight: 130
url: /tr/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Bu geometrinin Well-Known Text temsiline dönüştürür.

```csharp
public string AsText()
```

### Dönüş Değeri

Bu geometrinin Well-Known Text temsili.

## Açıklamalar

Bu yöntemin çıktısı Iso WKT varyantında olur. Varsayılan sayısal format [`General`](../../../aspose.gis/numericformat/general/) ("0" hassasiyetle) dir.

### Ayrıca Bakınız

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Bu geometrinin Well-Known Text temsiline dönüştürür.

```csharp
public string AsText(WktVariant variant)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| varyant | WktVariant | Kullanılacak Well-Known Text varyantı. |

### Dönüş Değeri

Bu geometrinin Well-Known Text temsili.

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Geometri, istenen WKT varyantında temsil edilemez. Şu anda bu, geometrinin [`HasCurveGeometry`](../hascurvegeometry/) `true` olduğu ve WKT varyantının SimpleFeatureAccessOutdated olduğu durumlarda meydana gelir. |
| ArgumentOutOfRangeException | *variant* geçerli bir [`WktVariant`](../../wktvariant/) değildir. |

## Açıklamalar

Varsayılan sayısal format [`General`](../../../aspose.gis/numericformat/general/) ("0" hassasiyetle) dir.

### Ayrıca Bakınız

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Bu geometrinin Well-Known Text temsiline dönüştürür.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| varyant | WktVariant | Kullanılacak Well-Known Text varyantı. |
| format | NumericFormat | Koordinat formatı, dizeye dönüştürme için. Bunu elde etmek için [`NumericFormat`](../../../aspose.gis/numericformat/) bakın. |

### Dönüş Değeri

Bu geometrinin Well-Known Text temsili.

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Geometri, istenen WKT varyantında temsil edilemez. Şu anda bu, geometrinin [`HasCurveGeometry`](../hascurvegeometry/) `true` olduğu ve WKT varyantının SimpleFeatureAccessOutdated olduğu durumlarda meydana gelir. |
| ArgumentOutOfRangeException | *variant* geçerli bir [`WktVariant`](../../wktvariant/) değildir. |

### Ayrıca Bakınız

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


