---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "MultiCurve yöntemi. Belirtilen toleransı kullanarak bu geometrinin yaklaşık veya eşdeğer eğri olmayan sürümünü alır"
type: docs
weight: 70
url: /tr/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bu [`IMultiLineString`](../../imultilinestring/) nesnesi, bu [`IMultiCurve`](../../imulticurve/) nesnesine yaklaşık veya eşdeğer bir nesnedir:  Eğer bu nesne kendisi bir [`IMultiLineString`](../../imultilinestring/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne bir [`IMultiLineString`](../../imultilinestring/) değilse - tüm eğriler doğrusal hale getirilir ve yeni bir `IMultiLineString` oluşturulur

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Dönüş Değeri

Bu [`IMultiLineString`](../../imultilinestring/) nesnesi, bu [`IMultiCurve`](../../imulticurve/) nesnesine yaklaşık veya eşdeğerdir. Bu, varsayılan `tolerance` ile [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) eşdeğeridir. Varsayılan `tolerance` değeri, bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


