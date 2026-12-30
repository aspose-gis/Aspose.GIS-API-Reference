---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeometryCollection yöntemi. Varsayılan toleransı kullanarak bu geometrinin yaklaşık ya da eşdeğer eğri olmayan sürümünü alır"
type: docs
weight: 220
url: /tr/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Dönüş Değeri

Eğri geometrileri olmayan bir geometri. Bu, varsayılan `tolerance` ile [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) eşdeğeridir. Varsayılan `tolerance` değeri bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğri geometriden `tolerance` kadar daha az bir mesafede olacağı garantilenir. |

### Dönüş Değeri

Eğri geometrileri olmayan bir geometri. Aşağıdaki dönüşümler uygulanır: CircularStrings belirtilen *tolerance* ile (LineString'lere dönüştürülerek) lineerleştirilir; CompoundCurves `LineString`'lere birleştirilir; CurvePolygons Poligonlara dönüştürülür; MultiCurves MultiCurves'lere dönüştürülür; MultiSurfaces MultiPolygons'lara dönüştürülür. Sonuç olarak, çıktı geometrisinin [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) `false` olur.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


