---
title: "Geometry.AsBinary"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometriyi WellKnown Binary temsiline dönüştürür."
type: docs
weight: 110
url: /tr/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Bu geometrinin Well-Known Binary temsiline dönüştürür.

```csharp
public byte[] AsBinary()
```

### Dönüş Değeri

Bu geometrinin Well-Known Binary temsili.

## Açıklamalar

Bu yöntemin çıktısı Iso WKB varyantında.

### Ayrıca Bakınız

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Bu geometrinin Well-Known Binary temsiline dönüştürür.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| varyant | WkbVariant | Kullanılacak Well-Known Binary varyantı. |

### Dönüş Değeri

Bu geometrinin Well-Known Binary temsili.

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Geometry istenen WKB varyantında temsil edilemez. Şu anda bu, geometrinin [`HasCurveGeometry`](../hascurvegeometry/) özelliği `true` olduğunda ve WKB varyantı SimpleFeatureAccessOutdated olduğunda gerçekleşir. |
| ArgumentOutOfRangeException | *varyant* geçerli bir [`WkbVariant`](../../wkbvariant/) değildir. |

### Ayrıca Bakınız

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


