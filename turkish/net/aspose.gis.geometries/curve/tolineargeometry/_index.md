---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Curve yöntemi. Varsayılan toleransı kullanarak bu geometrinin yaklaşık veya eşdeğer doğrusal olmayan sürümünü alır"
type: docs
weight: 70
url: /tr/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public ILineString ToLinearGeometry()
```

### Dönüş Değeri

Bu eğriye yaklaşık veya eşdeğer bir [`ILineString`](../../ilinestring/) . Bu, varsayılan `tolerance` ile [`ToLinearGeometry`](../../icurve/tolineargeometry/) eşdeğeridir. Varsayılan `tolerance` değeri bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için [`ToLinearGeometry`](../../icurve/tolineargeometry/) spesifikasyonuna bakın.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bu eğriye yaklaşık veya eşdeğer bir [`ILineString`](../../ilinestring/):  Eğer bu nesne kendisi bir [`ILineString`](../../ilinestring/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne bir [`ICircularString`](../../icircularstring/) ise sonuç, belirtilen *tolerance* ile doğrusal hale getirilmiş dairesel dizedir. Eğer bu nesne bir [`ICompoundCurve`](../../icompoundcurve/) ise - içindeki tüm eğriler doğrusal hale getirilir ve ardından [`ILineString`](../../ilinestring/) olarak birleştirilir.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


