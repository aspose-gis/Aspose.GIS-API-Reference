---
title: "ISurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "ISurface yöntemi. Bu geometrinin varsayılan tolerans kullanılarak yaklaşık veya eşdeğer eğrisiz sürümünü alır"
type: docs
weight: 30
url: /tr/net/aspose.gis.geometries/isurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IPolygon ToLinearGeometry()
```

### Dönüş Değeri

Bu [`IPolygon`](../../ipolygon/) `ISurface` nesnesine yaklaşık veya eşdeğer bir nesnedir. Bu, varsayılan `tolerance` ile `ToLinearGeometry` eşdeğeridir. Varsayılan `tolerance` değeri bu geometrinin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümler hakkında daha fazla ayrıntı için `ToLinearGeometry` spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IPolygon](../../ipolygon/)
* interface [ISurface](../)
* namespace [Aspose.Gis.Geometries](../../isurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bu `ISurface`'e yaklaşık veya eşdeğer bir [`IPolygon`](../../ipolygon/):  Eğer bu nesne kendisi bir [`IPolygon`](../../ipolygon/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne bir [`IPolygon`](../../ipolygon/) değilse, doğrusal hale getirilir ve bir [`IPolygon`](../../ipolygon/) oluşturulur.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IPolygon](../../ipolygon/)
* interface [ISurface](../)
* namespace [Aspose.Gis.Geometries](../../isurface/)
* assembly [Aspose.GIS](../../../)


