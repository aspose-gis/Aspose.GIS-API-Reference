---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "MultiSurface yöntemi. Bu geometrinin varsayılan tolerans kullanılarak yaklaşık veya eşdeğer eğrisiz sürümünü alır"
type: docs
weight: 60
url: /tr/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Dönüş Değeri

Bu [`IMultiPolygon`](../../imultipolygon/) [`IMultiSurface`](../../imultisurface/) nesnesine yaklaşık veya eşdeğer bir nesnedir. Bu, varsayılan `tolerance` ile [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) eşdeğeridir. Varsayılan `tolerance` değeri bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bu [`IMultiPolygon`](../../imultipolygon/) [`IMultiSurface`](../../imultisurface/) nesnesine yaklaşık veya eşdeğer bir nesnedir:  Eğer bu nesne kendisi bir [`IMultiPolygon`](../../imultipolygon/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne bir [`IMultiPolygon`](../../imultipolygon/) değilse - tüm yüzeyler doğrusal hale getirilir ve yeni bir `IMultiPolygon` oluşturulur

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


