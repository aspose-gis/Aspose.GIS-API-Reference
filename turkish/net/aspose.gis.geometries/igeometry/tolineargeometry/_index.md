---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometrinin varsayılan tolerans kullanılarak yaklaşık veya eşdeğer eğrisiz sürümünü alır"
type: docs
weight: 350
url: /tr/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IGeometry ToLinearGeometry()
```

### Dönüş Değeri

Eğri geometrileri olmayan bir geometri. Bu, varsayılan `tolerance` ile `ToLinearGeometry`'nin eşdeğeridir. Varsayılan `tolerance`, bu geometrinin [`SpatialReferenceSystem`](../spatialreferencesystem/) tarafından tanımlanır: Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde) Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde) Bilinmeyen SRS için Tolerans `1e-5` Uygulanan dönüşümler hakkında daha fazla ayrıntı için `ToLinearGeometry` spesifikasyonuna bakın.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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

Eğri geometrileri olmayan bir geometri. Aşağıdaki dönüşümler uygulanır: CircularStrings doğrusal hale getirilir (belirtilen *tolerance* ile LineString'lere dönüştürülür) CompoundCurves `LineString`'lere birleştirilir CurvePolygons Poligonlara dönüştürülür MultiCurves MultiLineString'lere dönüştürülür MultiSurfaces MultiPolygons'lara dönüştürülür Sonuç olarak, çıktı geometrisinin [`HasCurveGeometry`](../hascurvegeometry/) `false` değerindedir.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


