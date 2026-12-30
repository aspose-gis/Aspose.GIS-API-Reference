---
title: "IMMultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IMMultiSurface yöntemi. Bu geometry'nin varsayılan tolerans kullanılarak yaklaşık ya da eşdeğer eğrisiz sürümünü alır"
type: docs
weight: 20
url: /tr/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Dönüş Değeri

Bu [`IMultiPolygon`](../../imultipolygon/) , bu [`IMultiSurface`](../) nesnesine yaklaşık ya da eşdeğer bir nesnedir. Bu, `ToLinearGeometry`nin varsayılan `tolerance` ile eşdeğeridir. Varsayılan `tolerance` değeri bu geometry'nin [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) değerine bağlıdır:  Projeksiyonlu SRS için Tolerans 0.001 metre (SRS birimlerinde)  Coğrafi SRS için Tolerans `1e-5` derece (SRS birimlerinde)  Bilinmeyen SRS için Tolerans `1e-5`  Uygulanan dönüşümlerin daha fazla detayı için `ToLinearGeometry` spesifikasyonuna bakınız.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tolerans | Double | Kullanılacak `tolerance`. Sonuç, eğrisel geometriye olan mesafesi `tolerance` değerinden daha az olacak şekilde garantilenir, ancak geometrinin doğrusal hale getirilmesi için gereken nokta sayısı, şu anda 10000 nokta olan dörtgen başına maksimum değeri aşarsa bu garanti geçerli olmaz. |

### Dönüş Değeri

Bir [`IMultiPolygon`](../../imultipolygon/) bu [`IMultiSurface`](../) ile yaklaşık veya eşdeğerdir:  Eğer bu nesne kendisi bir [`IMultiPolygon`](../../imultipolygon/) ise sonuç bu nesneye eşdeğerdir. Eğer bu nesne bir [`IMultiPolygon`](../../imultipolygon/) değilse - tüm yüzeyler doğrusal hale getirilir ve yeni bir `IMultiPolygon` oluşturulur

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0`'a eşit veya daha küçüktür. |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |

### Ayrıca Bakınız

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


