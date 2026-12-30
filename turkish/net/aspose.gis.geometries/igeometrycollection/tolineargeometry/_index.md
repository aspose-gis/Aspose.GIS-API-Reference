---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometryCollection yöntemi. Bu geometrinin varsayılan tolerans kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır."
type: docs
weight: 60
url: /tr/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Dönüş Değeri

Eğri geometrileri olmayan bir geometri. Bu, varsayılan `tolerance` ile `ToLinearGeometry` eşdeğeridir. Varsayılan `tolerance` değeri bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için `ToLinearGeometry` spesifikasyonuna bakın.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Eğri geometrileri olmayan bir geometri. Aşağıdaki dönüşümler uygulanır: CircularStrings belirtilen *tolerance* ile (LineString'lere dönüştürülerek) lineerleştirilir; CompoundCurves `LineString`'lere birleştirilir; CurvePolygons Poligonlara dönüştürülür; MultiCurves MultiCurves'lere dönüştürülür; MultiSurfaces MultiPolygons'lara dönüştürülür. Sonuç olarak, çıktı geometrisinin [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) `false` olur.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


