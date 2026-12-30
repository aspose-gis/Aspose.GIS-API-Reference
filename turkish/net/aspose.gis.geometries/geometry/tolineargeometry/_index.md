---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometriyi varsayılan tolerans kullanarak yaklaşık veya eşdeğer eğrisiz bir sürümünü alır."
type: docs
weight: 400
url: /tr/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometry ToLinearGeometry()
```

### Dönüş Değeri

Çevrim geometrileri olmayan bir geometri. Bu, varsayılan `tolerance` ile [`ToLinearGeometry`](../../igeometry/tolineargeometry/) eşdeğeridir. Varsayılan `tolerance`, bu geometrinin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) tarafından tanımlanır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için [`ToLinearGeometry`](../../igeometry/tolineargeometry/) spesifikasyonuna bakın.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriden `tolerance` değerinden daha az bir mesafede olacağı garanti edilir, ancak geometriyi doğrusal hale getirmek için gereken nokta sayısı şu anda 10000 nokta olan çeyrek başına maksimum değeri aşarsa bu garanti geçerli değildir. |

### Dönüş Değeri

Çevrim geometrileri olmayan bir geometri. Aşağıdaki dönüşümler uygulanır: CircularStrings belirtilen *tolerance* ile doğrusal hale getirilir (LineStrings'lere dönüştürülür) CompoundCurves `LineString`s'lere birleştirilir CurvePolygons Poligonlara dönüştürülür MultiCurves MultiLineStrings'lere dönüştürülür MultiSurfaces MultiPolygons'lara dönüştürülür  Sonuç olarak, çıktı geometrisinin [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) değeri `false` olur.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


