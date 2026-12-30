---
title: "IGeometry.AsText"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometriyi WellKnown Text temsiline dönüştürür"
type: docs
weight: 120
url: /tr/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

Bu geometrinin Well-Known Text temsiline dönüştürür.

```csharp
public string AsText()
```

### Dönüş Değeri

Bu geometrinin Well-Known Text temsili.

## Açıklamalar

Bu yöntemin çıktısı Iso WKT varyantında olur.

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| NotSupportedException | Geometri, istenen WKT varyantı tarafından desteklenmiyor. Aşağıdaki geometriler yalnızca Iso WKT varyantı tarafından desteklenir: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) Diğer tüm geometriler herhangi bir WKT varyantı tarafından desteklenir. |
| ArgumentOutOfRangeException | *variant* geçerli bir [`WktVariant`](../../wktvariant/) değildir. |

### Ayrıca Bakınız

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


