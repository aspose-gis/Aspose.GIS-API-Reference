---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IMultiCurve yöntemi. Bu geometrinin varsayılan tolerans kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır"
type: docs
weight: 20
url: /tr/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Dönüş Değeri

Bu [`IMultiLineString`](../../imultilinestring/) geometrisi, bu [`IMultiCurve`](../)'a yaklaşık veya eşdeğer bir şekildir. Bu, `ToLinearGeometry`'nin varsayılan `tolerance` ile eşdeğeridir. Varsayılan `tolerance` değeri, bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için `ToLinearGeometry` spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bir [`IMultiLineString`](../../imultilinestring/) ki bu [`IMultiCurve`](../) ile yaklaşık olarak eşdeğerdir:  Eğer bu nesne [`IMultiLineString`](../../imultilinestring/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne [`IMultiLineString`](../../imultilinestring/) değilse - tüm eğriler doğrusal hale getirilir ve yeni `IMultiLineString` oluşturulur

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


